---
layout: post
title: Azure DNS Private Resolver - Regional resolvers vs centralized Azure Firewall DNS proxy
date: 2026-11-19
categories: [ "Azure", "Network", "DNS Private Resolver", "Azure Firewall" ]
githubcommentIdtoreplace: 
---

DNS is the part of a hub and spoke that is something easy until Private Endpoints break something. Add a second region and a new question shows up: do you deploy an Azure DNS Private Resolver in every regional hub, or one centralized DNS layer that all spokes of all regions point at?

By *centralized DNS proxy* I mean the Azure Firewall DNS proxy in the primary hub, forwarding to a single Private Resolver. Let’s compare both on the same lab.

**The lab**

- West Europe hub 10.10.0.0/16 and North Europe hub 10.20.0.0/16, each with peered spokes, hubs peered together.
- One private DNS zone privatelink.blob.core.windows.net, linked to the hubs only. Never link it to spokes, otherwise you end up with a full mesh of zone links to maintain.
- On-premises DNS 192.168.0.4 for contoso.corp, reachable from both hubs.
- One storage account with a private endpoint in each region. Microsoft’s guidance is to deploy regional private endpoints where your clients are, and your DNS design should follow that.

I take the choice to ues only one Azure Firewall in a primary regions to reduce costs and management here. This means that all DNS queries from the spokes will go through the centralized Azure Firewall DNS proxy, which will then forward them to the single Azure DNS Private Resolver.

The zone links are common to both options:

```bicep
param hubVnetIds array

resource zone 'Microsoft.Network/privateDnsZones@2024-06-01' existing = {
  name: 'privatelink.blob.core.windows.net'
}

resource hubLinks 'Microsoft.Network/privateDnsZones/virtualNetworkLinks@2024-06-01' = [for (id, i) in hubVnetIds: {
  name: 'link-hub-${i}'
  parent: zone
  location: 'global'
  properties: {
    virtualNetwork: { id: id }
    registrationEnabled: false
  }
}]
```

**Option A - One Private Resolver per region**

West Europe                          North Europe
hub-weu 10.10.0.0/16                 hub-neu 10.20.0.0/16
 └ resolver-weu (inbound 10.10.0.4)   └ resolver-neu (inbound 10.20.0.4)
 spokes-weu → ruleset-weu              spokes-neu → ruleset-neu

Each region is self-sufficient. Spokes keep Azure-provided DNS and get a ruleset link. The ruleset forwards the private zone to the local hub’s inbound endpoint and contoso.corp to on-premises. Rulesets can’t cross regions, so you need one per region. I wrap everything in a module so the two copies can’t drift apart:

```bicep
// dns-resolver-region.bicep
param location string
param hubVnetName string
param onPremDnsIp string
param spokeVnetIds array

resource hubVnet 'Microsoft.Network/virtualNetworks@2024-05-01' existing = { name: hubVnetName }
resource inboundSubnet 'Microsoft.Network/virtualNetworks/subnets@2024-05-01' existing = { parent: hubVnet, name: 'snet-dns-inbound' }
resource outboundSubnet 'Microsoft.Network/virtualNetworks/subnets@2024-05-01' existing = { parent: hubVnet, name: 'snet-dns-outbound' }

resource resolver 'Microsoft.Network/dnsResolvers@2022-07-01' = {
  name: 'dnsr-${location}'
  location: location
  properties: { virtualNetwork: { id: hubVnet.id } }
}

resource inbound 'Microsoft.Network/dnsResolvers/inboundEndpoints@2022-07-01' = {
  name: 'inbound'
  parent: resolver
  location: location
  properties: {
    ipConfigurations: [
      { subnet: { id: inboundSubnet.id }, privateIpAllocationMethod: 'Dynamic' }
    ]
  }
}

resource outbound 'Microsoft.Network/dnsResolvers/outboundEndpoints@2022-07-01' = {
  name: 'outbound'
  parent: resolver
  location: location
  properties: { subnet: { id: outboundSubnet.id } }
}

resource ruleset 'Microsoft.Network/dnsForwardingRulesets@2022-07-01' = {
  name: 'ruleset-${location}'
  location: location
  properties: { dnsResolverOutboundEndpoints: [ { id: outbound.id } ] }
}

resource onPremRule 'Microsoft.Network/dnsForwardingRulesets/forwardingRules@2022-07-01' = {
  name: 'contoso-corp'
  parent: ruleset
  properties: {
    domainName: 'contoso.corp.'
    targetDnsServers: [ { ipAddress: onPremDnsIp, port: 53 } ]
  }
}

resource blobRule 'Microsoft.Network/dnsForwardingRulesets/forwardingRules@2022-07-01' = {
  name: 'privatelink-blob'
  parent: ruleset
  properties: {
    domainName: 'privatelink.blob.core.windows.net.'
    targetDnsServers: [ { ipAddress: inbound.properties.ipConfigurations[0].privateIpAddress, port: 53 } ]
  }
}

resource spokeLinks 'Microsoft.Network/dnsForwardingRulesets/virtualNetworkLinks@2022-07-01' = [for (id, i) in spokeVnetIds: {
  name: 'link-spoke-${i}'
  parent: ruleset
  properties: { virtualNetwork: { id: id } }
}]
```

The inbound and outbound subnets must be dedicated and delegated to Microsoft.Network/dnsResolvers. Then call the module once per region:

```bicep
var regions = [
  { rg: 'rg-network-weu', location: 'westeurope',  hubVnetName: 'vnet-hub-weu', spokes: spokeIdsWeu }
  { rg: 'rg-network-neu', location: 'northeurope', hubVnetName: 'vnet-hub-neu', spokes: spokeIdsNeu }
]

module resolvers 'dns-resolver-region.bicep' = [for r in regions: {
  name: 'dnsr-${r.location}'
  scope: resourceGroup(r.rg)
  params: {
    location: r.location
    hubVnetName: r.hubVnetName
    onPremDnsIp: '192.168.0.4'
    spokeVnetIds: r.spokes
  }
}]
```

**Option B - Centralized Azure Firewall DNS proxy**

spokes-weu ─┐
            ├→ fw-weu DNS proxy (10.10.1.4) → resolver-weu inbound (10.10.0.4) → Azure DNS / on-prem
spokes-neu ─┘   (cross-region)

One resolver, one firewall. Every spoke in every region has the firewall’s private IP as its custom DNS server:

```bicep
param resolverInboundIp string   // 10.10.0.4
param firewallPrivateIp string   // 10.10.1.4

resource fwPolicy 'Microsoft.Network/firewallPolicies@2023-09-01' = {
  name: 'fwp-hub-weu'
  location: 'westeurope'
  properties: {
    sku: { tier: 'Standard' }
    dnsSettings: {
      enableProxy: true
      servers: [ resolverInboundIp ]
    }
  }
}

// on every spoke VNet, in both regions
resource spoke 'Microsoft.Network/virtualNetworks@2024-05-01' = {
  name: 'vnet-spoke-neu-01'
  location: 'northeurope'
  properties: {
    addressSpace: { addressPrefixes: [ '10.21.0.0/16' ] }
    dhcpOptions: { dnsServers: [ firewallPrivateIp ] }
  }
}
```

The attraction is clear: one place to look at, one place to change, and DNS queries are visible in the firewall logs. The structural problem is also clear: the DNS of North Europe now depends on a firewall and a resolver in West Europe.


| Criteria	| A - Resolver per region	| B - Central firewall DNS proxy |
|---|---|---|
| Failure domain	| Regional, the other region keeps resolving	| One hub down means DNS down in every region, unless you add secondaries |
| Latency	| Local hub for every query	| Cross-region round trip for the other region’s spokes on every cache miss |
| Spoke configuration	| Azure-provided DNS + ruleset link (or custom DNS to the local inbound IP)	| Custom DNS = firewall IP on every spoke |
| Rule management	| One ruleset per region, kept in sync by IaC	| One place |
| FQDN in firewall network rules	| Not provided by the resolver	| Yes, this is the real reason to use the DNS proxy |
| DNS query visibility	| Limited, see note below	| Firewall DNS proxy logs |
| DNS in the firewall data path	| No	| Yes, DNS inherits the firewall’s availability and sizing |
| Scale	| Per region: 500 VNet links per ruleset, 10,000 QPS per endpoint	| Tied to the firewall |

A note on logging: a lab I used as reference states that the resolver doesn’t expose query logs. Azure DNS now has a DNS security policy, priced per million queries and per 1,000 domains in a list, which may change that. Check it before you rely on the firewall for DNS visibility.

**Cost**

Both options include the resolver, so compare the extras:

- A: regions × (inbound + outbound + ruleset). Each is billed per month, prorated to hours.
- B: 1 × (inbound + outbound + ruleset), plus the firewall you already run. I haven’t found a dedicated DNS meter for the DNS proxy: it’s a firewall policy setting, so you pay the firewall’s normal costs.

The exact rates depend on your region, so use the pricing calculator. Two takeaways:

- With two regions, option A costs roughly two extra sets of resolver endpoints. That’s small next to the cost of a regional outage.
- Never deploy a firewall just to get a DNS proxy. It costs far more than a resolver endpoint.

**Failure scenarios**

| Failure | A | B |
|---|---|---|
| West Europe DNS layer unavailable | North Europe unaffected | North Europe loses DNS |
| West Europe firewall down | DNS unaffected | DNS down in both regions |
| North Europe link to West Europe cut | Unaffected | North Europe loses DNS |

You can add a secondary on both options. Set the spoke VNet DNS servers to [local, remote] and clients retry the second server if the first doesn’t answer. Because the private zone is global and linked to both hubs, the remote resolver returns the same records. It is the same mechanism Microsoft uses in its DNS failover tutorial for on-premises forwarders. For option A with a ruleset link, a rule accepts several target DNS servers, so you can list both inbound IPs. Test the fallback behavior rather than assuming it.

**Gotchas**

- Rulesets are regional. You can’t link a ruleset to a VNet in another region, so a “global” ruleset doesn’t exist.
- DNS loops. Don’t link a ruleset that has a rule pointing at the inbound endpoint to the same VNet that hosts the inbound endpoint. This is why the hub is not in spokeVnetIds. If the hub also needs on-premises rules, link it to a separate ruleset without the inbound-endpoint rule.
- The hub must be linked to the private zones. The spokes don’t need to be.
- Don’t use the inbound endpoint IP as a forwarding destination for zones that aren’t linked to the VNet hosting the resolver.
- FQDN rules force your hand. If you use FQDNs in firewall network rules, you need the DNS proxy, and spokes must use the firewall as their DNS server.
- Virtual WAN hubs can’t link private DNS zones. In that case, Microsoft’s guidance is a Private Resolver in a hub-extension VNet.
- Check the current limits page, for example resolvers per subscription and endpoints per resolver, before you design for many regions.

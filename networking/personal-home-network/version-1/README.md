# Personal Network Infrastructure

### Architecture, design and implementation

Version 1.0 \| As-built baseline \| Personal engineering project

![](assets/media/image1.png)

Figure 1. Version 1 physical topology supplied by the project owner.

I built this infrastructure to apply networking principles across actual devices and multiple vendors. My objective is to maintain a functional residential network while developing practical experience in switching, routing, security enforcement, infrastructure services and network operations.

Scope: current implementation, observed behavior, design rationale and future development. Unverified details are explicitly identified; this is not a certification of security or availability.

## 01 / Architectural overview

I use the FortiGate as the central Layer 3 and security boundary, with managed switches extending Layer 2 connectivity. This keeps routing and firewall policy enforcement in one place rather than distributing gateway functions across multiple devices. The design is intentionally compact: additional routing tiers would add complexity without a corresponding requirement.

| Component       | Role                                                 |
|-----------------|------------------------------------------------------|
| FortiGate 60D   | VLAN gateways, firewall, NAT, SD-WAN, IPTV switching |
| TP-Link SG2210P | Managed Layer 2 access / aggregation                 |
| OC200           | Centralized Omada configuration and monitoring       |
| Ruijie switch   | Shared IPTV and laptop access infrastructure         |
| Deco / OpenWrt  | Bridged wireless access                              |
| PVE Node 3      | Production services on laptop hardware               |
| PVE Node 1      | On-demand virtualization lab                         |
| TrueNAS         | Standalone network storage                           |

### Design principles

I separate networks according to their operational roles, but I do not impose enterprise-scale policy complexity on a residential environment. I prefer consistent addressing, organized interface names, reusable address objects and zone-based policies. The infrastructure is also a platform for evaluating capabilities before expanding the physical design.

### Equipment selection

The SG2210P provides eight copper PoE-capable ports and two SFP interfaces. PoE availability and support for link aggregation make it useful for future expansion, while OC200 adoption provides a centralized management workflow. The switch retains local forwarding and protocol operation; the controller is not in the ordinary data path.

## 02 / Logical network design

I use VLANs to establish independent broadcast domains and provide explicit Layer 3 boundaries. The /24 allocation is a practical convention for this scale rather than a claim of address-space optimization. VLAN IDs and subnet numbers do not follow a mandatory one-to-one mapping.

| Segment        | VLAN            | Subnet / gateway         | Zone               |
|----------------|-----------------|--------------------------|--------------------|
| HomeWiFi       | 21              | 10.13.21.0/24 • .254     | Home-area          |
| HomeLAN        | 22              | 10.13.22.0/24 • .1       | Home-area          |
| HomeServer     | 95              | 10.13.24.0/24 • .1       | Server-Zone        |
| HomeManagement | 200             | 10.255.255.0/24 • .254   | ManagementZone     |
| LaptopLAN      | 12              | Not verified             | Interface policy   |
| LaptopDownload | 14              | Not verified             | Interface policy   |
| DMZ            | Physical        | 172.16.2.0/24 • .1       | Physical interface |
| IPTV           | Hardware switch | 13.135.0.0/18 • .8.133\* | Separate L2 domain |

\* IPTV interface address is 13.135.8.133/18; its role as a client default gateway is unverified. This is public address space, not RFC 1918 space.

### Forwarding behavior

Traffic between endpoints in the same VLAN is switched locally. Traffic destined for another subnet is sent to the FortiGate gateway, which performs route lookup and applicable policy enforcement. The shared uplink carries tagged traffic for multiple VLANs; inter-VLAN transfers can consume uplink capacity in both directions. This is a potential constraint, not a measured bottleneck.

### Management plane

I use VLAN 200 for infrastructure management and access the FortiGate through its dedicated management address rather than ordinary client gateway addresses. The management interface advertises HTTPS, SSH, SNMP, HTTP and ping access in the captured configuration. The DMZ also advertises administrative services; management addressing therefore does not imply exclusive management access.

## 03 / Physical connectivity

| Device / port            | Connection or role             | Evidence                         |
|--------------------------|--------------------------------|----------------------------------|
| FortiGate WAN1 / WAN2    | PLDT / RedFiber                | Topology; WAN2 not normally used |
| FortiGate internal 1     | Home network trunk             | Topology                         |
| FortiGate internal 3 / 4 | Ruijie / PLDT IPTV port        | Topology and hardware switch     |
| FortiGate DMZ            | PVE Node 3                     | Topology                         |
| SG2210P port 2           | OC200; native VLAN 200         | Switch capture                   |
| SG2210P port 3           | HomeLAN access VLAN 22         | Switch capture                   |
| SG2210P ports 4–6        | HomeServer access VLAN 95      | Switch capture                   |
| SG2210P port 7           | HomeWiFi access VLAN 21        | Switch capture                   |
| SG2210P port 8           | Active trunk; peer unverified  | Switch capture                   |
| SG2210P port 1           | Trunk; disconnected in capture | Switch capture                   |

### Switching and wireless integration

The Home Network hardware switch on the FortiGate hosts the VLAN interfaces. The SG2210P extends those networks to access ports. The OpenWrt device bridges its wireless interface to Ethernet, allowing clients to join HomeWiFi without an additional routing or NAT boundary.

The topology assigns server endpoints to ports 4 and 5, while the switch capture shows port 5 disconnected and historical traffic on port 6. I retain both records rather than assume a current cable mapping. The active uplink peer and exact server port assignments require validation.

### Controller connectivity

The OC200 port is shown as a trunk with native VLAN 200 and an All profile. Its management traffic can use the native VLAN; the need for additional tagged VLANs has not been established. I retain the existing configuration as the baseline.

## 04 / Firewall and policy architecture

I group HomeLAN and HomeWiFi into Home-area because their intended access policies are similar. This reduces duplicate rules while preserving distinct Layer 2 domains. Server and management networks retain separate zones so their access can be controlled independently. The policy design prioritizes manageable residential connectivity rather than strict least-privilege enforcement.

| ID / policy                  | Source → destination         | NAT |
|------------------------------|------------------------------|-----|
| 6 Home_to_DMZ                | Home-area → dmz              | Off |
| 5 Access_Management          | Home-area → ManagementZone   | Off |
| 4 Home_to_Internet           | Home-area → sd-wan           | On  |
| 13 ServerAccess              | Home-area → Server-Zone      | On  |
| 12 Vlan14                    | LaptopDownload → sd-wan      | On  |
| 11 LaptopDownload-HOMESEREVR | LaptopDownload → Server-Zone | Off |
| 9 DataLAN-DMZ                | LaptopLAN → dmz              | On  |
| 7 Allow-DataLAN              | LaptopLAN → sd-wan           | On  |
| 8 DataLAN-ServerZone         | LaptopLAN → Server-Zone      | On  |
| 14 ServerAccess-Internet     | Server-Zone → sd-wan         | On  |

All listed policies show ACCEPT, always and ALL services. Source and destination are all except policy 9, whose source is LaptopLAN. This is the visible policy set, not a complete export. Intra-zone behavior and central NAT settings are not verified.

### Internal source NAT

I retain SNAT on selected internal policies as a source-address concealment choice. It is not required for routing between directly connected networks and does not replace access control. Where applied, it can reduce original client visibility in server logs and complicate correlation. I can disable it where end-to-end attribution is more useful.

## 05 / WAN and IPTV integration

### WAN architecture

The FortiGate is configured for SD-WAN with PLDT and RedFiber connections. I used the second ISP to evaluate Performance SLA and dual-WAN failover, rather than rely on it as a continuously available production link. During a test in which one ISP was powered off, connectivity remained available with no user-observed disruption. Packet loss, convergence time and session preservation were not measured.

An upstream-only outage with Ethernet link state still up has not been tested. That scenario would distinguish reachability monitoring from physical link failure detection. The exact SLA targets, thresholds and steering rules remain unverified.

### IPTV forwarding

PLDT requires connectivity to its dedicated ONU port 4 for IPTV. I use FortiGate internal ports 3 and 4 as members of a hardware switch to extend that Layer 2 segment to the Ruijie switch and IPTV endpoint. This preserves Ethernet connectivity without requiring ordinary routed forwarding between those member ports.

The Ruijie switch also accommodates laptop connectivity using VLANs 12 and 14. Logical separation allows the same physical switching infrastructure to carry IPTV and private client traffic without merging their broadcast domains. Exact tagging, native VLAN handling and the purpose of the separate download VLAN require verification.

### IPTV addressing consideration

The IPTV hardware switch has 13.135.8.133/18 configured. An IP address is not required for pure Layer 2 switching. I have not yet established whether the IPTV device uses this address as its gateway or whether the address serves another function. The public prefix should be checked against the ISP service requirements before any change.

## 06 / Infrastructure services

### Production and lab separation

I operate PVE Node 3 on laptop hardware for everyday infrastructure services. Its capacity is sufficient for the intended workloads without continuously operating the higher-powered lab desktop. PVE Node 1 is used on demand for experiments. TrueNAS operates as standalone network storage, not a confirmed shared-storage backend for Proxmox.

### DHCP

I deploy ISC DHCP Server specifically for the DMZ because the selected FortiGate DMZ interface role did not expose the DHCP server option in my configuration workflow. This is a local service within the DMZ broadcast domain, not a centralized DHCP relay architecture. Other VLAN scope details are not recorded. ISC DHCP is a legacy upstream implementation and its lifecycle is an operational consideration.

### DNS

Pi-hole provides DNS-based filtering of unwanted domains. DNS filtering cannot reliably distinguish advertisements and legitimate content served from the same domain. FortiGate-mediated forwarding is the likely implementation, but DHCP DNS options and forwarding settings need verification before the query path can be stated definitively.

### Monitoring

Zabbix monitors the FortiGate 60D and SG2210P through SNMPv3. CPU utilization is the currently identified metric; interface counters, availability triggers and notification coverage have not been verified. SNMPv3 supports authentication and privacy, but the configured security level is not recorded.

Interface monitoring through IF-MIB is a useful next step for identifying uplink saturation, errors, discards and link-state changes. These are proposed measurements, not existing verified monitoring items.

## 07 / Forwarding and security analysis

### Wireless client to internet

A wireless client sends traffic through the bridged OpenWrt AP to the SG2210P access port in VLAN 21. The switch forwards the frame over the tagged uplink to the FortiGate HomeWiFi gateway. The firewall evaluates the Home-area to SD-WAN policy and applies source NAT as configured. Return traffic is associated with the established stateful session.

### HomeLAN client to TrueNAS

A client in VLAN 22 sends a frame to its default gateway for a destination in VLAN 95. The FortiGate routes the packet toward HomeServer and evaluates the Home-area to Server-Zone policy. The captured policy has NAT enabled, so the server may see the translated source rather than the client address. The packet returns to the switch tagged for VLAN 95 and is delivered to the server access port.

### IPTV device to ISP

The IPTV path is designed as an Ethernet extension from the Ruijie switch through the FortiGate hardware switch to the dedicated PLDT ONU port. Unlike routed client traffic, this path is intended to remain within the IPTV Layer 2 domain. The exact VLAN membership and ISP gateway behavior remain to be confirmed.

### Management traffic

Management sessions target infrastructure addresses in VLAN 200. A session originating in Home-area is subject to the broad Home-area to ManagementZone policy when forwarded to another device. Access to the FortiGate itself is local-in traffic and depends on interface administrative access settings and any local-in restrictions, not merely the transit policy.

### Security boundary

The present design separates networks structurally, but broad inter-zone policies permit substantial lateral communication. I deliberately keep policies simple for home use; the current DMZ is not yet an appropriate trust boundary for intentionally exposed honeypots sharing essential services.

## 08 / Expansion and operational limits

### Planned development

| Area             | Direction / prerequisite                                                             |
|------------------|--------------------------------------------------------------------------------------|
| Switch capacity  | Add managed switching capacity as ports become constrained.                          |
| LACP             | Evaluate uplink or server aggregation; confirm endpoint support and available ports. |
| OSPF             | Evaluate when additional Layer 3 devices and routed paths justify dynamic routing.   |
| Web hosting      | Explore public reachability and conventional perimeter enforcement.                  |
| Honeypots / SIEM | Plan isolated security workloads and event correlation.                              |
| Monitoring       | Expand interface and alert coverage.                                                 |

LACP can provide link redundancy and increased aggregate capacity across flows, but does not normally multiply a single flow’s throughput. FortiGate 60D aggregation support and the final endpoint design have not been validated. BGP is not a current residential routing requirement.

### Public service hosting

CGNAT and the upstream ONU router mode constrain conventional inbound hosting. A publicly routable address and appropriate forwarding configuration would allow direct FortiGate WAN-to-DMZ enforcement. Residential service availability and bandwidth remain separate considerations from public addressing.

A Cloudflare Tunnel could provide public reachability through an outbound encrypted overlay, but individual HTTP requests would not undergo conventional inbound FortiGate policy evaluation. That changes the security enforcement model and is less aligned with my objective of practicing direct perimeter security. No public hosting or honeypot deployment is claimed in this baseline.

### Recoverability and lifecycle

There is no established configuration backup procedure. I accept this risk in the current personal environment, but a configuration loss may require manual reconstruction. The FortiGate 60D and ISC DHCP are legacy components; firmware and package support status should be checked before exposing services publicly.

## 09 / Validation and revision record

| Item             | Validation required                                                          |
|------------------|------------------------------------------------------------------------------|
| Physical mapping | Confirm SG2210P uplink peer and server ports.                                |
| Laptop VLANs     | Record subnets, gateways, tagging and VLAN 14 purpose.                       |
| IPTV             | Verify gateway, assigned prefix and hardware switch behavior.                |
| DNS              | Inspect DHCP DNS options and FortiGate forwarding.                           |
| SD-WAN           | Record SLA targets, rules and measured failover behavior.                    |
| Firewall         | Export complete policies, address objects, intra-zone and local-in settings. |
| Monitoring       | Confirm active SNMP items, security level and triggers.                      |
| Recovery         | Record firmware versions and configuration recovery procedure.               |

### Revision history

| Version | Date        | Description                                                                     |
|---------|-------------|---------------------------------------------------------------------------------|
| 1.0     | 01 Jan 2027 | Initial architecture and implementation baseline; expanded technical narrative. |

### Evidence and scope

This document is based on the owner-supplied Version 1 topology, FortiGate interface and policy screenshots, Omada port configuration screenshot, and implementation interview. Screenshots represent captured configuration states rather than live verification. No new configuration changes were performed.

The following appendix retains the configuration evidence with the firewall serial number obscured for safer sharing. Internal addressing and policy details remain visible; review before public distribution.

## Appendix A / FortiGate interfaces

![](assets/media/image2.png)

Figure A1. Interface hierarchy, addressing and zone membership.

Configuration evidence captured by the project owner. Refer to the relevant architecture section for interpretation and validation notes.

## Appendix B / Firewall policies

![](assets/media/image3.png)

Figure B1. Visible IPv4 policies in interface-pair view.

Configuration evidence captured by the project owner. Refer to the relevant architecture section for interpretation and validation notes.

## Appendix C / Omada switch ports

![](assets/media/image4.png)

Figure C1. Port mode, native VLAN and observed link status.

Configuration evidence captured by the project owner. Refer to the relevant architecture section for interpretation and validation notes.

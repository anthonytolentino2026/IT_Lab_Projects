# Home Network Infrastructure — Version 2

> Personal infrastructure project | Multi-vendor routing, remote access and network operations

## Overview

Version 2 is an evolution of my existing home infrastructure rather than a complete redesign. I introduced MikroTik at the network edge primarily to implement Back to Home (BTH) VPN and to gain practical experience with RouterOS. I retained the FortiGate 60D as the internal Layer 3 gateway and firewall, allowing me to extend the network without replacing the existing VLAN architecture.

The interesting part of this migration was not simply getting another router online. It was establishing how two different vendors exchange routing information, how their firewall implementations affect protocol operation, and how NAT changes the visibility of traffic across security boundaries. I wanted the infrastructure to remain usable as a home network while providing a real environment for investigating those behaviors.

## 1. Architecture

![Version 2 physical topology](assets/topology.png)

| Component | Responsibility |
| --- | --- |
| MikroTik | Internet edge, WAN addressing, outbound NAT, BTH VPN and OSPF default origination |
| FortiGate 60D | Inter-VLAN routing, internal firewall policies and OSPF route exchange |
| TP-Link SG2210P | VLAN-aware access switching and PoE-capable copper access ports |
| Omada OC200 | Centralized switch configuration and management |
| Ruijie switch | IPTV and separate laptop VLAN connectivity |
| OpenWrt AP | Bridged wireless access |
| Proxmox VE Node 3 | Always-on services: DHCP, Pi-hole, Zabbix and Linux VM |
| Proxmox VE Node 1 | On-demand virtualization lab |
| TrueNAS | Network storage |

In Version 1, the FortiGate combined the WAN edge and internal gateway roles. Version 2 introduces a dedicated routed transit between the edge and the internal firewall. This keeps the existing client gateways intact while allowing the edge router to handle remote access and upstream routing.

```mermaid
flowchart TD
    ISP[ISP connectivity] --> MT[MikroTik edge]
    VPN[BTH VPN clients] --> MT
    MT <-->|OSPF Area 0 / 10.1.1.20/30| FG[FortiGate 60D]
    FG --> SW[SG2210P]
    FG --> DMZ[DMZ / PVE Node 3]
    FG --> RJ[Ruijie switch]
    SW --> WIFI[HomeWiFi]
    SW --> LAN[HomeLAN]
    SW --> SRV[HomeServer]
    SW --> MGMT[Management]
    RJ --> LAP[Laptop VLANs]
    IPTV[PLDT IPTV handoff] --- FG
    RJ --- STB[IPTV receiver]
```

The IPTV handoff is a separate Layer 2 service path through FortiGate ports 3 and 4; the diagram does not imply that IPTV traffic is routed through the MikroTik.

## 2. Logical addressing and segmentation

| Network | VLAN | Prefix | Gateway / interface |
| --- | ---: | --- | --- |
| HomeWiFi | 21 | 10.13.21.0/24 | 10.13.21.254 |
| HomeLAN | 22 | 10.13.22.0/24 | 10.13.22.1 |
| LaptopLAN | 12 | 10.13.23.0/24 | 10.13.23.1 |
| HomeServer | 95 | 10.13.24.0/24 | 10.13.24.1 |
| LaptopDownload | 14 | 192.168.40.0/24 | 192.168.40.1 |
| HomeManagement | 200 | 10.255.255.0/24 | 10.255.255.254 |
| DMZ | — | 172.16.2.0/24 | 172.16.2.1 |
| Routed transit | — | 10.1.1.20/30 | FortiGate .21 / MikroTik .22 |
| BTH VPN | — | 192.168.216.0/24 | MikroTik VPN interface |
| MikroTik management | — | 10.200.200.0/24 | Management address .254 |

I retained /24 client and service networks for operational simplicity. VLAN separation gives me independent broadcast domains and explicit Layer 3 boundaries without requiring a complicated addressing scheme. The /30 transit, by contrast, is sized specifically for the two routing devices.

![FortiGate interfaces](assets/fortigate-interfaces.png)

## 3. OSPF implementation

I used OSPFv2 to exchange reachability between MikroTik and FortiGate instead of maintaining individual static routes for each internal subnet. A single backbone area is sufficient for the size of this topology.

| Parameter | MikroTik | FortiGate |
| --- | --- | --- |
| Router ID | 10.0.0.1 | 10.0.0.2 |
| Transit interface | ether3 | internal6 |
| Transit address | 10.1.1.22/30 | 10.1.1.21/30 |
| Area | 0.0.0.0 | 0.0.0.0 |
| Configured transit cost | 1 | 1 |

![MikroTik OSPF instance](assets/ospf-instance.png)
![Backbone area](assets/ospf-area.png)
![Router ID](assets/router-id.png)
![Interface templates](assets/ospf-templates.png)
![FortiGate OSPF configuration snapshot](assets/fortigate-ospf.png)

The MikroTik transit template uses point-to-point network type. The BTH interface appears as a separate broadcast template. The screenshots do not establish the final passive-interface settings or FortiGate network type; those are separate verification items. The recorded Full adjacency establishes that database synchronization was achieved.

### 3.1 Default route propagation

The MikroTik instance uses `originate-default=always`. FortiGate consequently receives an external default route, observed as OSPF E1 with administrative distance 110 and metric 2. The E1 metric includes the internal cost to the advertising router plus the external metric.

```text
O E1 *> 0.0.0.0/0 [110/2] via 10.1.1.22, internal6
```

The routing database also contained an IPTV-derived static default with distance 111. I increased its distance so that the OSPF default would be preferred. The former WAN defaults appeared inactive. This is a route-selection decision, not a firewall-policy decision.

The IPTV default was not manually introduced as part of this migration; its precise installation mechanism remains unverified. I do not treat it as a validated backup internet path.

### 3.2 Selective reachability

The internal client and server prefixes are exchanged through OSPF. Management and DMZ reachability require separate consideration: a route provides reachability, not permission to initiate traffic. The initial FortiGate OSPF screenshot omits the DMZ, while a later routing database shows the DMZ prefix participating in OSPF. These are different configuration snapshots.

I explored advertising only the Zabbix host rather than the entire DMZ. A host-specific advertisement was not established in the captured implementation; a static host route with controlled redistribution remains a possible later refinement, not a completed feature.

## 4. Troubleshooting OSPF adjacency

During implementation, FortiGate reached Init but the adjacency did not progress. Rather than treating this as a generic OSPF configuration mismatch, I examined the Hello exchange and the MikroTik input firewall.

The packet capture contained 325 OSPF Hello packets and no other OSPF packet types. The following is an extracted summary, not a simulated capture:

| Source | Destination | Hello count |
| --- | --- | ---: |
| 10.1.1.22 (MikroTik) | 224.0.0.5 | 221 |
| 10.1.1.21 (FortiGate) | 224.0.0.5 | 104 |

MikroTik Hellos contained no neighbor IDs, while FortiGate Hellos included the MikroTik router ID in some packets. The capture includes both the earlier MikroTik router ID 192.168.88.1 and the configured ID 10.0.0.1. This establishes an asymmetric Hello recognition pattern: FortiGate was receiving MikroTik Hellos, but MikroTik was not listing FortiGate as a recognized neighbor.

The relevant RouterOS default input rule was `drop all not coming from LAN`. Since ether3 was not in the LAN interface list, incoming OSPF packets could reach the physical interface without being accepted by the local routing process. OSPF uses IP protocol 89 and is processed locally, so the input chain—not the forward chain—was the relevant policy boundary.

I added ether3 to the LAN interface list. The adjacency subsequently reached Full. This resolved the immediate problem without changing the physical topology or replacing the routing protocol.

```routeros
/interface list member add list=LAN interface=ether3
/routing ospf neighbor print detail
```

This change also broadens the trust classification of the transit interface for other rules that reference LAN. A narrower protocol-specific input exception would be worth evaluating in a stricter deployment. The capture itself documents the failed Hello exchange; the later Full neighbor observation documents the recovery.

## 5. Back to Home VPN and NAT behavior

BTH provides remote connectivity even when direct inbound access is constrained by upstream NAT. The VPN terminates on MikroTik, while access to downstream networks is still subject to FortiGate policy.

I encountered an unexpected source NAT behavior during testing. When a VPN client connected to Sunshine, the server saw the MikroTik transit address instead of the original VPN client address. This reduced source visibility at both the application and downstream firewall.

I retained the existing BTH NAT rule and inserted a more specific source NAT exemption above it:

```routeros
/ip firewall nat add chain=srcnat action=accept \
    src-address=192.168.216.0/24 in-interface=back-to-home-vpn \
    out-interface=ether3 place-before=0
```

The command illustrates the observed rule; the insertion position must be checked against the actual rule order before reuse.

![VPN source NAT exemption](assets/nat-exemption.png)

In the `srcnat` chain, `accept` stops further NAT processing for matching connections; it does not grant firewall forwarding permission. Traffic entering FortiGate therefore retains its VPN source address, allowing policies and application logs to distinguish the originating VPN client. The reverse path must also have reachability to the VPN subnet; the supplied routing database does not show that prefix explicitly, so I do not claim a particular return-route mechanism from that snapshot alone.

```text
VPN client (192.168.216.x)
    -> MikroTik BTH interface
    -> ether3 (source preserved)
    -> FortiGate internal6 / OSPF-Zone
    -> permitted destination
```

## 6. Firewall policy architecture

I use zones to group interfaces with similar operational requirements and address objects to describe the networks and hosts involved in a policy. HomeWiFi and HomeLAN remain separate VLANs but share the Home-area zone, reducing duplicated internet-access rules. Management and server networks retain separate zones.

![FortiGate address objects](assets/fortigate-addresses.png)
![FortiGate policy snapshot](assets/fortigate-policies.png)

The revised policy configuration includes the following representative flows:

| Source | Destination | Purpose |
| --- | --- | --- |
| Home-area | OSPF-Zone | Upstream internet access |
| Home-area | Server-Zone | Internal server access |
| Home-area | DMZ | Internal service access |
| Home-area | ManagementZone | Device administration |
| Zabbix host | ManagementZone | Monitoring |
| Zabbix host | MikroTik management address | Monitoring across the routed transit |
| BTH VPN subnet | Sunshine host | Remote streaming |
| BTH VPN subnet | Server-Zone | Remote server access |
| Server-Zone | OSPF-Zone | Upstream connectivity |

The revised visible policies disable source NAT, preserving internal source addresses across routed boundaries. Internet-bound source NAT is performed at the MikroTik edge. Some rules still use broad service or destination matches; this is a home-network policy model, not a claim of enterprise least-privilege enforcement. A zone name alone does not constrain traffic to a particular application or guarantee intra-zone isolation.

## 7. Switching, IPTV and service infrastructure

The existing SG2210P and OC200 deployment remains in place. The controller centralizes switch provisioning, while the switch performs local forwarding. HomeWiFi uses a bridged OpenWrt AP, leaving the FortiGate responsible for the wireless subnet gateway.

The IPTV service retains its Layer 2 handoff through the FortiGate hardware switch and Ruijie switch. Laptop traffic on the same physical switching infrastructure is logically separated through VLANs 12 and 14. The precise IPTV gateway role is not yet verified.

The laptop-based Proxmox node hosts the always-on service workloads without requiring the higher-powered lab system to remain running. ISC DHCP serves the DMZ, Pi-hole provides DNS-based filtering, and Zabbix provides infrastructure monitoring. TrueNAS remains dedicated to network storage.

Zabbix uses SNMPv3 for monitoring network equipment. The revised firewall policy adds a host-specific destination for MikroTik management access. CPU monitoring was observed; complete interface-level coverage is not established by the available evidence.

## 8. WAN and remote-access observations

The edge topology accommodates two ISP connections. RouterOS DHCP clients are configured to install default routes with distance 1. The captured operational state shows a DHCP-learned default through WAN1 and no active WAN2 lease. I have not established a dedicated upstream health-check mechanism in this version.

The OSPF default is originated unconditionally. This simplifies downstream routing, but it also means loss of usable upstream connectivity need not withdraw the default from FortiGate. Physical-link recovery, upstream reachability detection and session continuity are different properties and should not be conflated.

BTH remote streaming was functional but noticeably delayed. The cloud status showed IPv4 relay reachability through USA1, with a router-to-relay RTT of 180.63 ms; EUR1 reported 250.75 ms. IPv6 relay connectivity was not established in that snapshot. These measurements are not end-to-end streaming latency and do not independently prove the path used by every client session. Relay traversal is a plausible contributor, alongside ISP path quality, upload capacity and application processing.

## 9. Verification and evidence

| Verification | Result |
| --- | --- |
| OSPF Hello analysis | Asymmetric neighbor recognition observed in capture |
| OSPF adjacency | Full after transit interface-list correction |
| Default route | OSPF E1 selected on FortiGate |
| VPN NAT exemption | Matching rule present with nonzero byte counter |
| Remote access | Functional; noticeable streaming delay |
| WAN failover and upstream SLA | Not formally validated for Version 2 |
| Selective DMZ host advertisement | Not completed |

Useful operational commands:

```text
# FortiGate
get router info ospf neighbor
get router info routing-table database
get router info ospf database brief

# RouterOS
/routing ospf neighbor print detail
/routing ospf lsa print detail
/ip route print detail where dst-address=0.0.0.0/0
/ip firewall nat print stats
/ip cloud print
```

Cloud output may include private VPN credentials and must be sanitized before sharing. The raw packet capture is not published; its OSPF summary is included above.

## 10. Future improvements

Potential extensions include upstream reachability tracking, conditional default origination, more granular management and VPN policies, selective DMZ route advertisement, configuration backups, additional switching capacity and LACP where supported by the connected devices. Portfolio hosting and honeypot/SIEM experimentation remain future lab objectives rather than deployed services.

## Conclusion

The most valuable outcome of Version 2 was seeing how routing, NAT and firewall processing interact across different platforms. An OSPF configuration can be correct while a local firewall prevents adjacency; a VPN can be functional while source translation removes the visibility needed by downstream policies. Understanding these interactions is more useful to me than simply reproducing a working configuration. The infrastructure remains a practical home network and an environment for continuing to develop multi-vendor networking skills.

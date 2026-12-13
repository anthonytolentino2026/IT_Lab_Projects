# CCNP Enterprise Lab 01 — Multi-Area OSPF

![EVE-NG lab topology](images/p01-1.png)

**Platform:** EVE-NG | **Protocol:** OSPFv2 | **Process ID:** 10 | **Status:** Completed

## Overview

In this lab, I implemented a six-router, three-area OSPF topology. My objective was to understand how routers exchange link-state information, calculate inter-area routes, and maintain backbone connectivity. I also deliberately introduced failures to investigate virtual-link redundancy.

## Table of contents

- [Topology and addressing](#topology-and-addressing)
- [Phase 1 — Area 0](#phase-1--area-0)
- [Phase 2 — Area 10](#phase-2--area-10)
- [Phase 3 — OSPF cost and path selection](#phase-3--ospf-cost-and-path-selection)
- [Phase 4 — Area 20 without backbone connectivity](#phase-4--area-20-without-backbone-connectivity)
- [Phase 5 — Virtual links](#phase-5--virtual-links)
- [Phase 6 — Failure testing and redundancy](#phase-6--failure-testing-and-redundancy)
- [Key takeaways](#key-takeaways)

## Topology and addressing

| Link | Interfaces | Subnet | Area | Target cost |
|---|---|---|---|---:|
| R1–R2 | Gi0/0 – Gi0/0 | 10.0.12.0/30 | 0 | 10 |
| R1–R3 | Gi0/1 – Gi0/0 | 10.0.13.0/30 | 0 | 10 |
| R2–R4 | Gi0/1 – Gi0/1 | 10.0.24.0/30 | 10 | 100 |
| R3–R4 | Gi0/1 – Gi0/0 | 10.0.34.0/30 | 10 | 10 |
| R4–R5 | Gi0/2 – Gi0/0 | 10.0.45.0/30 | 20 | 10 |
| R5–R6 | Gi0/1 – Gi0/0 | 10.0.56.0/30 | 20 | 10 |

| Router | Router ID | Loopback address | Area |
|---|---|---|---|
| R1 | 1.1.1.1 | 192.168.1.1/32 | 0 |
| R2 | 2.2.2.2 | 192.168.2.1/32 | 0 |
| R3 | 3.3.3.3 | 192.168.3.1/32 | 0 |
| R4 | 4.4.4.4 | 192.168.40.1/24 (advertised /32) | 10 |
| R5 | — | 192.168.5.1 (advertised /32) | 20 |
| R6 | — | 192.168.6.1 (advertised /32) | 20 |

The target costs are applied later in the lab. The original notes do not include a complete initial configuration for R5 and R6 or explicitly establish their router IDs.

## Phase 1 — Area 0

I began with R1, R2 and R3 in a single area. Routers within an area synchronize their area-scoped LSDB and independently calculate shortest paths. Dividing a larger OSPF domain into areas limits the scope of detailed topology information; there is no fixed three- or four-router limit per area.

### Initial addressing

| Router | Interface | Address |
|---|---|---|
| R1 | Gi0/0 | 10.0.12.1/30 |
| R1 | Gi0/1 | 10.0.13.1/30 |
| R2 | Gi0/0 | 10.0.12.2/30 |
| R3 | Gi0/0 | 10.0.13.2/30 |

### OSPF configuration

The following configuration blocks consolidate the commands used in the lab.

**R1**
```cisco
router ospf 10
 router-id 1.1.1.1
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.13.0 0.0.0.3 area 0
 network 192.168.1.1 0.0.0.0 area 0
```

**R2**
```cisco
router ospf 10
 router-id 2.2.2.2
 network 10.0.12.0 0.0.0.3 area 0
 network 192.168.2.1 0.0.0.0 area 0
```

**R3**
```cisco
router ospf 10
 router-id 3.3.3.3
 network 10.0.13.0 0.0.0.3 area 0
 network 192.168.3.1 0.0.0.0 area 0
```

### Verification

```cisco
show ip route ospf
show ip ospf neighbor
show ip ospf database
show ip ospf interface
```

The routing tables contain `O` routes and R1 establishes FULL adjacencies with R2 and R3. Ethernet initially uses the broadcast network type, so DR/BDR roles appear on the individual segments.

![Lab evidence — source page 4, figure 1](images/p04-1.png)

![Lab evidence — source page 4, figure 2](images/p04-2.png)

![Lab evidence — source page 4, figure 3](images/p04-3.png)

![Lab evidence — source page 5, figure 1](images/p05-1.png)

![Lab evidence — source page 5, figure 2](images/p05-2.png)

![Lab evidence — source page 5, figure 3](images/p05-3.png)

![Lab evidence — source page 6, figure 1](images/p06-1.png)

![Lab evidence — source page 6, figure 2](images/p06-2.png)

### Understanding the LSDB

| LSA type | Name | Typical Link State ID |
|---|---|---|
| 1 | Router | Originating router ID |
| 2 | Network | DR interface address |
| 3 | Summary Network | Destination network |
| 4 | ASBR Summary | ASBR router ID |
| 5 | AS External | External destination network |
| 7 | NSSA External | External destination network |

The advertising router identifies the originator, not necessarily the neighbor that delivered the LSA. Types 3, 5 and 7 may use alternative Link State IDs to distinguish overlapping prefixes.

LS age measures the age of an LSA instance, not the neighbor adjacency. Initial age is zero; LSRefreshTime is 1,800 seconds, MaxAge is 3,600 seconds and MaxAgeDiff is 900 seconds. The sequence number identifies the version, starting at `0x80000001`; it can increase following a topology change or periodic refresh. The checksum excludes LS age.

When comparing valid instances of the same LSA, OSPF compares sequence number, then checksum, then MaxAge status, and finally age when the difference exceeds MaxAgeDiff. Higher sequence numbers (signed comparison) and higher checksums take precedence; otherwise a sufficiently younger instance wins.

### Broadcast versus point-to-point

```cisco
show ip ospf database router 2.2.2.2
```

Initially R2 describes its loopback as a stub network and the Ethernet segment as a transit network. I changed the OSPF network type to point-to-point on the router-to-router interfaces (apply consistently at both ends):

```cisco
interface GigabitEthernet0/0
 ip ospf network point-to-point
```

R2's Router LSA now describes the neighboring router, the /30 stub network and its loopback. The link count increases from two to three: it counts link descriptions, not physical interfaces.

The interface output also exposes the cost, network type, neighbor count and timers. The observed Hello, Dead, Wait and Retransmit values are 10, 40, 40 and 5 seconds respectively. The Wait timer is relevant to DR election, not point-to-point operation.

![Lab evidence — source page 9, figure 1](images/p09-1.png)

![Lab evidence — source page 10, figure 1](images/p10-1.png)

![Lab evidence — source page 10, figure 2](images/p10-2.png)

![Lab evidence — source page 11, figure 1](images/p11-1.png)

## Phase 2 — Area 10

I extended the topology by attaching R4 to R2 and R3 in Area 10. R2 and R3 now operate as ABRs with separate area-scoped LSDBs.

**R4**
```cisco
router ospf 10
 router-id 4.4.4.4
 network 10.0.24.0 0.0.0.3 area 10
 network 10.0.34.0 0.0.0.3 area 10
 network 192.168.40.1 0.0.0.0 area 10
```

**R2**
```cisco
router ospf 10
 network 10.0.24.0 0.0.0.3 area 10
```

**R3**
```cisco
router ospf 10
 network 10.0.34.0 0.0.0.3 area 10
```

The adjacency logs show transitions from LOADING to FULL.

![Lab evidence — source page 12, figure 1](images/p12-1.png)

![Lab evidence — source page 13, figure 1](images/p13-1.png)

![Lab evidence — source page 13, figure 2](images/p13-2.png)

![Lab evidence — source page 13, figure 3](images/p13-3.png)

### Type 1 versus Type 3 LSAs

R4's LSDB contains Router LSAs for R2, R3 and R4, but not R1's Area 0 Router LSA. Instead, R4 receives Type 3 LSAs originated by R2 and R3 describing remote prefixes and their metrics. Multiple ABRs may advertise the same prefix independently.

Type 1 LSAs describe the originating router's links and costs within an area. Type 3 LSAs describe reachability to destinations outside the receiving area; the receiving router does not reconstruct the remote area's topology.

```cisco
show ip ospf database router
show ip ospf database summary
show ip protocols
show ip route ospf
```

The `show ip protocols` output identifies the ABR role. R4 installs `O IA` routes to Area 0 destinations.

![Lab evidence — source page 14, figure 1](images/p14-1.png)

![Lab evidence — source page 15, figure 1](images/p15-1.png)

![Lab evidence — source page 16, figure 1](images/p16-1.png)

![Lab evidence — source page 17, figure 1](images/p17-1.png)

## Phase 3 — OSPF cost and path selection

Initially the Gigabit Ethernet links have cost 1 because the default reference bandwidth is 100 Mbps and the minimum interface cost is 1.

```text
OSPF cost = reference bandwidth / interface bandwidth
```

OSPF cost is directional: each router advertises its own outgoing interface cost. The cost in the opposite direction need not match. Equal-cost paths may be installed together, with CEF normally distributing traffic using hashing rather than alternating every packet. The exact hashing and per-packet options depend on the platform; disabling CEF is not recommended as a normal load-balancing solution.

![Lab evidence — source page 18, figure 1](images/p18-1.png)

![Lab evidence — source page 18, figure 2](images/p18-2.png)

![Lab evidence — source page 19, figure 1](images/p19-1.png)

### Applying explicit costs

I used the topology's target costs to make path selection visible. For example, on R2:

```cisco
interface GigabitEthernet0/0
 ip ospf cost 10
interface GigabitEthernet0/1
 ip ospf cost 100
```

### Investigating the extra cost of 1

The Type 3 LSA originated by R2 for R4's loopback (`192.168.40.1/32`) advertises metric 101. In the reverse direction, R2 advertises metric 11 for R1's loopback. The additional 1 is the destination loopback interface cost, not an arbitrary ABR penalty.

| Destination | R2 outgoing cost | Loopback cost | Advertised metric |
|---|---:|---:|---:|
| R4 loopback | 100 | 1 | 101 |
| R1 loopback | 10 | 1 | 11 |

R2 advertises the directly attached 10.0.24.0/30 prefix with metric 100, without the extra loopback cost.

![Lab evidence — source page 21, figure 1](images/p21-1.png)

![Lab evidence — source page 21, figure 2](images/p21-2.png)

![Lab evidence — source page 22, figure 1](images/p22-1.png)

![Lab evidence — source page 22, figure 2](images/p22-2.png)

![Lab evidence — source page 23, figure 1](images/p23-1.png)

![Lab evidence — source page 23, figure 2](images/p23-2.png)

![Lab evidence — source page 23, figure 3](images/p23-3.png)

![Lab evidence — source page 23, figure 4](images/p23-4.png)

![Lab evidence — source page 24, figure 1](images/p24-1.png)

![Lab evidence — source page 24, figure 2](images/p24-2.png)

![Lab evidence — source page 24, figure 3](images/p24-3.png)

![Lab evidence — source page 24, figure 4](images/p24-4.png)

![Lab evidence — source page 24, figure 5](images/p24-5.png)

### Which path does R1 actually select?

| Path to 192.168.40.1/32 | Cost to ABR | ABR metric | Total |
|---|---:|---:|---:|
| R1 → R2 → R4 | 10 | 101 | 111 |
| R1 → R3 → R4 | 10 | 11 | 21 |

I initially calculated the path through R2, but the routing table revealed `[110/21]` via 10.0.13.2 (R3). The first number is administrative distance; the second is the OSPF metric. R3 provides the lower-cost inter-area path.

```cisco
show ip route ospf
ping 192.168.40.1 source 192.168.1.1
traceroute 192.168.40.1 source 192.168.1.1
```

The recorded ping succeeded and traceroute confirmed the path through R3.

![Lab evidence — source page 25, figure 1](images/p25-1.png)

![Lab evidence — source page 25, figure 2](images/p25-2.png)

![Lab evidence — source page 26, figure 1](images/p26-1.png)

![Lab evidence — source page 26, figure 2](images/p26-2.png)

## Phase 4 — Area 20 without backbone connectivity

I added R5 and R6 in Area 20, with R4 connecting Areas 10 and 20. I deliberately tested whether two non-backbone areas could exchange inter-area routes through R4 alone.

**Observation:** R5 and R6 learned intra-area routes but did not receive the expected `O IA` routes. R4 had LSDB information for both areas but `show ip ospf` did not identify it as an ABR in this Cisco implementation.

![Lab evidence — source page 27, figure 1](images/p27-1.png)

![Lab evidence — source page 27, figure 2](images/p27-2.png)

![Lab evidence — source page 28, figure 1](images/p28-1.png)

![Lab evidence — source page 28, figure 2](images/p28-2.png)

![Lab evidence — source page 28, figure 3](images/p28-3.png)

### Why R4 was not functioning as an ABR

| Requirement in the observed Cisco behavior | Status |
|---|---|
| Multiple actively attached areas | Satisfied |
| Same local OSPF process | Satisfied |
| Active Area 0 attachment | Missing |
| Operational backbone adjacency | Missing |

[RFC 3509, section 2.1](https://www.rfc-editor.org/rfc/rfc3509.html#section-2.1) distinguishes active area attachment from an active backbone connection. An isolated Area 0 loopback would not establish adjacency with the existing backbone. The backbone must remain logically contiguous.

## Phase 5 — Virtual links

A virtual link establishes a logical Area 0 point-to-point adjacency through a shared non-backbone transit area. It does not convert the transit area into Area 0 and does not require a new physical link or IP subnet.

R2 and R3 are eligible endpoints because they have backbone connectivity and share Area 10 with R4. R1 does not share Area 10. The transit area must not be a stub area or NSSA.

### Establishing the first virtual link

**R2**
```cisco
router ospf 10
 area 10 virtual-link 4.4.4.4
```

**R4**
```cisco
router ospf 10
 area 10 virtual-link 2.2.2.2
```

The arguments are the transit area number and the remote router ID, not an interface address. OSPF calculates intra-area reachability to the endpoint, exchanges unicast virtual-link Hellos, forms a separate Area 0 adjacency and synchronizes the backbone LSDB.

### Verification

```cisco
show ip ospf
show ip ospf database
show ip ospf virtual-links
show ip route ospf
```

R4 now identifies itself as an ABR and has a backbone LSDB. The routing table includes backbone destinations as intra-area routes. Area 20 can receive inter-area reachability through R4.

![Lab evidence — source page 31, figure 1](images/p31-1.png)

![Lab evidence — source page 31, figure 2](images/p31-2.png)

![Lab evidence — source page 32, figure 1](images/p32-1.png)

![Lab evidence — source page 33, figure 1](images/p33-1.png)

![Lab evidence — source page 33, figure 2](images/p33-2.png)

![Lab evidence — source page 34, figure 1](images/p34-1.png)

![Lab evidence — source page 35, figure 1](images/p35-1.png)

![Lab evidence — source page 35, figure 2](images/p35-2.png)

### Hello suppression and DoNotAge

The virtual-link output reports demand-circuit operation, DoNotAge support and suppressed Hellos after adjacency establishment.

| Mechanism | Purpose |
|---|---|
| Hello suppression | Avoid periodic Hello exchanges on the virtual adjacency |
| DoNotAge (DNA) | Avoid unnecessary periodic LSA refresh flooding |

The physical Area 10 adjacency continues exchanging Hellos normally. Topology changes can still trigger updated LSAs. The virtual link depends on intra-area reachability to its endpoint through the transit area; it is not an independent physical path.

## Phase 6 — Failure testing and redundancy

### Test 1 — Remove R2's physical backbone connection

```cisco
R2(config)# interface GigabitEthernet0/0
R2(config-if)# shutdown
```

R2 loses its adjacency to R1. R4 loses the route to R1's loopback, although its virtual link to R2 remains operational. The transit-area path to the virtual endpoint still exists, but that endpoint no longer provides connectivity to the rest of the backbone. This is an important distinction between virtual-link state and end-to-end backbone reachability.

In this observed state, R4 did not install the alternative inter-area route through R3. The behavior involves ABR inter-area route calculation through the backbone, not merely comparing the metrics of two paths.

![Lab evidence — source page 37, figure 1](images/p37-1.png)

![Lab evidence — source page 37, figure 2](images/p37-2.png)

### Test 2 — Remove the transit link to R2

After restoring R2's backbone interface, I shut down its Area 10 interface:

```cisco
R2(config)# interface GigabitEthernet0/1
R2(config-if)# shutdown
```

R4 loses the virtual adjacency and learns `O IA` routes through R3. Ping and traceroute from R4 to R1 succeed. However, R5 and R6 no longer have the expected inter-area reachability. R4's own connectivity is not sufficient evidence that Area 20 is functioning correctly.

![Lab evidence — source page 38, figure 1](images/p38-1.png)

![Lab evidence — source page 39, figure 1](images/p39-1.png)

![Lab evidence — source page 39, figure 2](images/p39-2.png)

![Lab evidence — source page 40, figure 1](images/p40-1.png)

![Lab evidence — source page 40, figure 2](images/p40-2.png)

![Lab evidence — source page 40, figure 3](images/p40-3.png)

### Test 3 — Establish a second virtual link

**R3**
```cisco
router ospf 10
 area 10 virtual-link 4.4.4.4
```

**R4**
```cisco
router ospf 10
 area 10 virtual-link 3.3.3.3
```

With the second virtual link established, R4 again learns backbone routes as intra-area routes, now through R3. R5 and R6 receive inter-area routes. The recorded ping and traceroute tests from both routers to R1's loopback succeed.

| Test | R4 reachability to R1 | Area 20 result |
|---|---|---|
| R2 backbone interface down | Route lost | Not independently verified in this test |
| R2 transit interface down | Restored through R3 as `O IA` | R5 lacks inter-area routes |
| Virtual link to R3 established | Restored as `O` | R5 and R6 learn inter-area routes and successfully ping R1 |

This demonstrates the value of an alternative virtual-link endpoint. It does not establish protection against every possible failure; both virtual links still depend on the transit topology.

![Lab evidence — source page 41, figure 1](images/p41-1.png)

![Lab evidence — source page 41, figure 2](images/p41-2.png)

![Lab evidence — source page 42, figure 1](images/p42-1.png)

![Lab evidence — source page 42, figure 2](images/p42-2.png)

![Lab evidence — source page 43, figure 1](images/p43-1.png)

## Key takeaways

- OSPF area boundaries limit the scope of detailed link-state topology information.
- ABRs originate Type 3 LSAs; remote routers calculate their cost to the ABR plus the advertised metric.
- Interface costs are directional, and destination loopback costs contribute to the total metric.
- OSPF prefers intra-area routes over inter-area routes to the same destination when both are eligible.
- A virtual link extends Area 0 logically, not an arbitrary non-backbone area.
- Virtual-link adjacency state alone does not guarantee connectivity to the rest of the backbone.
- Verification must include downstream routers, not just the router directly affected by a configuration change.
- Proper physical backbone connectivity is generally preferable in production.

## References and lab scope

- [RFC 3509 — Alternative Implementations of OSPF Area Border Routers](https://www.rfc-editor.org/rfc/rfc3509.html), referenced in the original notes.
- Original lab: *CCNP – Multi Area OSPF*, 43-page EVE-NG lab documentation.

This write-up preserves the recorded experiments and screenshots. Configuration snippets are consolidated from the source rather than exported running configurations. Redistribution, external LSAs and special area types are reserved for subsequent labs. No new lab execution was performed for this write-up.

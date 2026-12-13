# Multi-Area OSPF — CCNP Enterprise Lab

**Environment:** EVE-NG · Cisco IOS · OSPFv2

## Table of contents

- [1. Introduction](#section-1)
- [2. Topology and addressing](#section-2)
- [3. Establishing the Area 0 baseline](#section-3)
- [4. Extending the domain into Area 10](#section-4)
- [5. Investigating OSPF metrics and path selection](#section-5)
- [6. Connecting Area 20 without a backbone attachment](#section-6)
- [7. Extending Area 0 using virtual links](#section-7)
- [8. Failure testing and virtual-link redundancy](#section-8)
- [9. Conclusion](#section-9)

<a id="section-1"></a>

## 1. Introduction

This lab investigates how OSPF operates when a routing domain is divided into multiple areas. Rather than stopping after establishing connectivity, I examine the information exchanged between routers, how that information is represented in the link-state database (LSDB), and how it influences routing decisions.

The investigation begins with a single area, introduces two area border routers (ABRs), and then deliberately connects a third area without a backbone attachment. Finally, I use virtual links to extend the backbone and test the consequences of different link failures.

### Objectives

- Implement OSPF across Areas 0, 10 and 20.
- Compare Router, Network and Summary LSAs and their flooding scopes.
- Examine the relationship between interface cost, advertised metrics and installed routes.
- Investigate the backbone attachment requirements of an ABR.
- Establish virtual links and examine Hello suppression and DoNotAge behavior.
- Test failure scenarios and restore reachability to downstream routers.

<a id="section-2"></a>

## 2. Topology and addressing

<p align="center">
  <img src="images/lab-topology.png" alt="Figure 1. Original six-router EVE-NG topology and target interface costs." width="780">
  <br>
  <em>Figure 1. Original six-router EVE-NG topology and target interface costs.</em>
</p>

| Link | First endpoint | Second endpoint | Area | Target cost |
|---|---|---|---:|---:|
| R1–R2 | R1 Gi0/0 — 10.0.12.1/30 | R2 Gi0/0 — 10.0.12.2/30 | 0 | 10 |
| R1–R3 | R1 Gi0/1 — 10.0.13.1/30 | R3 Gi0/0 — 10.0.13.2/30 | 0 | 10 |
| R2–R4 | R2 Gi0/1 — 10.0.24.1/30 | R4 Gi0/1 — 10.0.24.2/30 | 10 | 100 |
| R3–R4 | R3 Gi0/1 — 10.0.34.1/30 | R4 Gi0/0 — 10.0.34.2/30 | 10 | 10 |
| R4–R5 | R4 Gi0/2 — 10.0.45.1/30 | R5 Gi0/0 — 10.0.45.2/30 | 20 | 10 |
| R5–R6 | R5 Gi0/1 — 10.0.56.1/30 | R6 Gi0/0 — 10.0.56.2/30 | 20 | 10 |

| Router | Router ID | Loopback prefix advertised | Area |
|---|---|---|---:|
| R1 | 1.1.1.1 | 192.168.1.1/32 | 0 |
| R2 | 2.2.2.2 | 192.168.2.1/32 | 0 |
| R3 | 3.3.3.3 | 192.168.3.1/32 | 0 |
| R4 | 4.4.4.4 | 192.168.40.1/32 | 10 |
| R5 | Not recorded | 192.168.5.1/32 | 20 |
| R6 | Not recorded | 192.168.6.1/32 | 20 |

R4's loopback is configured with a /24 mask but advertised as a host route by OSPF. The Area 20 addressing is reconstructed from the topology and routing outputs; complete initial configurations for R5 and R6 were not recorded. The costs shown are the intended values for the later metric experiment, not the initial Ethernet defaults.

<a id="section-3"></a>

## 3. Establishing the Area 0 baseline

### 3.1 Why divide an OSPF domain into areas?

In a single-area deployment, routers maintain a synchronized view of the area's topology. Each router uses that information to build its own shortest-path tree. A topology change can require updated LSAs to be flooded throughout the area and trigger routing calculations on other routers.

As the domain grows, the amount of topology information and the scope of flooding become important design considerations. Multi-area OSPF limits the distribution of detailed topology information by introducing area boundaries. Routers outside an area can learn its reachable prefixes without maintaining its complete topology.

The backbone, Area 0, provides the logical foundation for inter-area routing. Normal areas support intra-area, inter-area and external routing information. Special area types are outside the scope of this lab.

> **Technical clarification:** There is no fixed three- or four-router limit for an OSPF area, nor a predictable convergence time based solely on router count. The backbone is always Area 0 in standard OSPF.

### 3.2 Initial OSPF configuration

I initially enabled OSPF only on R1, R2 and R3's Area 0 interfaces and loopbacks. The links toward R4 were not yet included in OSPF. I used process ID 10 throughout the lab for consistency; it is locally significant.

The following snippets consolidate the recorded configuration commands. Interface addressing follows the table above.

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

### 3.3 Verifying learned routes

My first verification was the routing table. I wanted to establish that each router could learn the other routers' loopback prefixes before examining the LSDB.

```cisco
show ip route
```

<p align="center">
  <img src="images/r1-area0-routes.png" alt="R1 routing table during the Area 0 baseline." width="850">
  <br>
  <em>Figure 2. R1 routing table during the Area 0 baseline.</em>
</p>

R1 learns the R2 and R3 loopbacks through their directly connected neighbors. The `O` code identifies an intra-area OSPF route. Connected networks remain marked `C` or `L`, rather than being replaced by OSPF entries.

<p align="center">
  <img src="images/r2-area0-routes.png" alt="R2 routing table during the Area 0 baseline." width="850">
  <br>
  <em>Figure 3. R2 routing table during the Area 0 baseline.</em>
</p>

R2 learns the R1 and R3 loopbacks through R1. The `O` code identifies an intra-area OSPF route. Connected networks remain marked `C` or `L`, rather than being replaced by OSPF entries.

<p align="center">
  <img src="images/r3-area0-routes.png" alt="R3 routing table during the Area 0 baseline." width="850">
  <br>
  <em>Figure 4. R3 routing table during the Area 0 baseline.</em>
</p>

R3 learns the R1 and R2 loopbacks through R1. The `O` code identifies an intra-area OSPF route. Connected networks remain marked `C` or `L`, rather than being replaced by OSPF entries.

### 3.4 Neighbor relationships and Ethernet network type

```cisco
R1# show ip ospf neighbor
```

<p align="center">
  <img src="images/r1-neighbors-broadcast.png" alt="R1 has FULL adjacencies with R2 and R3 on separate Ethernet segments." width="850">
  <br>
  <em>Figure 5. R1 has FULL adjacencies with R2 and R3 on separate Ethernet segments.</em>
</p>

Both neighbors have reached FULL, indicating successful database synchronization. The output also identifies R3 as DR and R2 as BDR from R1's perspective. These roles belong to separate segments; they are not area-wide roles. R1 participates in each segment's election independently.

Although the physical connections contain only two routers each, the default OSPF network type on Ethernet is broadcast. This distinction becomes important when examining how the links are represented in the Router LSA.

### 3.5 Examining the LSDB

```cisco
R1# show ip ospf database
```

<p align="center">
  <img src="images/r1-area0-lsdb.png" alt="Area 0 Router LSA entries from R1’s database." width="850">
  <br>
  <em>Figure 6. Area 0 Router LSA entries from R1’s database.</em>
</p>

The Router Link States section identifies R1, R2 and R3 by router ID. Unlike the routing table, this database describes topology information used to calculate routes. I examined the fields in the output to understand how OSPF identifies and maintains individual LSAs.

| LSA type | Name | Typical Link State ID | Originator / scope |
|---:|---|---|---|
| 1 | Router | Originating router ID | Each router, within its area |
| 2 | Network | DR interface address | DR, within its area |
| 3 | Summary Network | Destination network | ABR, within receiving area |
| 4 | ASBR Summary | ASBR router ID | ABR, within receiving area |
| 5 | AS External | External destination network | ASBR, across eligible areas |
| 7 | NSSA External | External destination network | NSSA ASBR, within NSSA |

The Link State ID identifies what the LSA describes. Together with the LSA type and Advertising Router, it identifies an LSA within its flooding scope. For Types 3, 5 and 7, overlapping prefixes can require an alternative Link State ID to distinguish different masks. The Advertising Router identifies the originator, not necessarily the neighbor that forwarded the LSA.

#### LSA age, sequence number and checksum

LS age describes the age of the LSA instance, not the duration of a neighbor adjacency. Age increases while the LSA resides in the database and accounts for transmission delay during flooding.

| Parameter | Value | Purpose |
|---|---:|---|
| Initial age | 0 s | Newly originated LSA |
| LSRefreshTime | 1,800 s | Normal periodic refresh |
| MaxAge | 3,600 s | LSA expiration / flushing |
| MaxAgeDiff | 900 s | Age comparison threshold |

The sequence number represents the version of an LSA. An initial instance starts at `0x80000001`; subsequent originations may increment it to `0x80000002`, `0x80000003`, and so on. A higher sequence number does not necessarily imply a topology change: a periodic refresh can also increment it.

The checksum validates LSA integrity and excludes the LS age field. Consequently, routers can hold the same LSA instance with different ages but identical checksums.

When comparing two valid instances of the same LSA, OSPF evaluates freshness in this order:

1. Higher sequence number using signed 32-bit comparison.
2. Higher checksum if sequence numbers match.
3. MaxAge instance if only one instance is at MaxAge.
4. Lower age if the age difference exceeds MaxAgeDiff.

Otherwise, the instances are considered equally recent.

### 3.6 Investigating Router LSA link descriptions

```cisco
R1# show ip ospf database router 2.2.2.2
```

<p align="center">
  <img src="images/r2-router-lsa-broadcast.png" alt="R2 Router LSA before changing the Ethernet network type." width="850">
  <br>
  <em>Figure 7. R2 Router LSA before changing the Ethernet network type.</em>
</p>

The detailed LSA contains two link descriptions. The first represents the loopback `192.168.2.1/32` as a stub network. The second represents the Ethernet segment as a transit network, using the DR interface address `10.0.12.1` as its Link ID and R2's interface address `10.0.12.2` as Link Data.

This raised a question: why is a direct connection between two routers described as a transit network? The answer is the broadcast OSPF network type. OSPF models the broadcast segment using a network vertex described by a Type 2 LSA, rather than directly connecting the router vertices.

### 3.7 Changing the network type to point-to-point

I changed the OSPF network type on the router-to-router Ethernet connection. The setting should be applied consistently at both endpoints.

```cisco
interface GigabitEthernet0/0
 ip ospf network point-to-point
```

After the adjacency was reestablished, I inspected R2's Router LSA again.

<p align="center">
  <img src="images/r2-router-lsa-point-to-point.png" alt="R2 Router LSA after changing the network type." width="850">
  <br>
  <em>Figure 8. R2 Router LSA after changing the network type.</em>
</p>

| Link description | Broadcast | Point-to-point |
|---|---|---|
| Loopback stub prefix | Present | Present |
| Transit network | Present | Absent |
| Link to neighboring router ID | Absent | Present |
| Numbered /30 stub prefix | Absent | Present |
| Total link descriptions | 2 | 3 |

The point-to-point description identifies R1 by its router ID, while a separate stub description represents the numbered subnet. No physical interface was added. The link count increased because the representation of the topology changed.

> **Key finding:** Router LSA link count is the number of encoded link descriptions, not the number of physical interfaces, neighbors or advertised prefixes.

### 3.8 Interface state and timers

```cisco
R1# show ip ospf interface GigabitEthernet0/0
```

<p align="center">
  <img src="images/r1-point-to-point-interface.png" alt="R1 interface state, network type, cost and timer values." width="850">
  <br>
  <em>Figure 9. R1 interface state, network type, cost and timer values.</em>
</p>

The interface is up, belongs to Area 0 and reports `POINT_TO_POINT` with cost 1. Neighbor Count and Adjacent Neighbor Count are both 1, confirming that the expected neighbor is fully adjacent.

| Timer | Observed value | Interpretation |
|---|---:|---|
| Hello | 10 s | Periodic neighbor discovery and maintenance |
| Dead | 40 s | Neighbor inactivity threshold |
| Wait | 40 s | Used for DR/BDR election on applicable network types, not this point-to-point link |
| Retransmit | 5 s | Retransmission interval for unacknowledged link-state information |

OSPF uses reliable flooding mechanisms, including acknowledgments and retransmission of LSAs. It does not rely on TCP. These are the observed timer values for this interface, not universal defaults for every OSPF network type.

<a id="section-4"></a>

## 4. Extending the domain into Area 10

### 4.1 Introducing the area border routers

R2 and R3 already participate in Area 0. To extend the domain, I enabled OSPF on their links toward R4, assigning those interfaces to Area 10. R4 initially participates only in Area 10.

<p align="center">
  <img src="images/area10-topology.png" alt="Area 10 topology with R2 and R3 connecting toward the backbone." width="780">
  <br>
  <em>Figure 10. Area 10 topology with R2 and R3 connecting toward the backbone.</em>
</p>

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

The recorded adjacency messages report transitions from LOADING to FULL on both links. R2 and R3 now maintain separate area-scoped topology information for Areas 0 and 10.

### 4.2 Examining R4's database

```cisco
R4# show ip ospf database
```

<p align="center">
  <img src="images/r4-area10-lsdb.png" alt="R4 database containing Router, Network and Summary Network LSAs." width="850">
  <br>
  <em>Figure 11. R4 database containing Router, Network and Summary Network LSAs.</em>
</p>

The first section contains Router LSAs for R2, R3 and R4. The Network LSAs describe the broadcast segments present at this stage. The Summary Network Link States section contains prefixes from Area 0, including R1's loopback, advertised by R2 and R3.

What interested me was that the same remote prefix appeared more than once. R4 received independent advertisements from both ABRs. The Link State ID identifies the destination prefix, while the Advertising Router distinguishes the ABR that originated each advertisement.

```cisco
R4# show ip ospf database router
```

<p align="center">
  <img src="images/r4-area10-router-lsas.png" alt="Detailed Area 10 Router LSAs from R4’s perspective." width="850">
  <br>
  <em>Figure 12. Detailed Area 10 Router LSAs from R4’s perspective.</em>
</p>

R1's Router LSA is absent. R4 does not need to reconstruct R1's links or the full backbone topology to reach its loopback. It only needs a path to an ABR and the reachability information originated by that ABR.

### 4.3 Type 1 versus Type 3 LSAs

| Property | Type 1 Router LSA | Type 3 Summary Network LSA |
|---|---|---|
| Originator | Router in the area | ABR |
| Information | Router links, link types and costs | Destination prefix, mask and metric |
| Purpose | Build the area's topology | Advertise inter-area reachability |
| Flooding | Within originating area | Within receiving area |

The ABR does not simply forward the original Router LSA into another area. It originates a new Type 3 LSA describing reachability and its calculated cost to the destination. A Type 3 LSA need not represent an aggregated prefix; individual prefixes are advertised in this lab.

The receiving router calculates its own cost to the advertising ABR and adds the metric carried in the Type 3 LSA.

### 4.4 Confirming the ABR role

```cisco
R2# show ip protocols
```

<p align="center">
  <img src="images/r2-abr-role.png" alt="R2 reports that it is an area border router." width="584">
  <br>
  <em>Figure 13. R2 reports that it is an area border router.</em>
</p>

The output explicitly identifies R2 as an ABR and lists networks assigned to both Area 0 and Area 10. R3 performs the equivalent role on the other side of the topology.

### 4.5 Verifying inter-area routes

```cisco
R4# show ip route ospf
```

<p align="center">
  <img src="images/r4-inter-area-routes.png" alt="R4 installs O IA routes to backbone prefixes." width="850">
  <br>
  <em>Figure 14. R4 installs O IA routes to backbone prefixes.</em>
</p>

The `O IA` route code confirms that R4 has learned destinations outside Area 10. The administrative distance remains 110. The low metrics reflect the initial interface costs: the default 100 Mbps reference bandwidth gives Gigabit Ethernet a minimum cost of 1. R4 can also install equal-cost alternatives when the total calculated costs match.

<a id="section-5"></a>

## 5. Investigating OSPF metrics and path selection

### 5.1 Directional interface costs

The initial costs do not match the intended values in my topology. Before applying explicit costs, I examined what an OSPF interface cost actually represents.

The default calculation is reference bandwidth divided by interface bandwidth, with an integer minimum of 1. An explicit `ip ospf cost` overrides that calculated value. Cost belongs to the outgoing interface of a router, not to a shared physical cable.

<p align="center">
  <img src="images/symmetric-cost.png" alt="Example of symmetric interface costs: 10 in both directions." width="778">
  <br>
  <em>Figure 15. Example of symmetric interface costs: 10 in both directions.</em>
</p>

Both routers can independently advertise cost 10. However, nothing requires the reverse direction to have the same metric.

<p align="center">
  <img src="images/asymmetric-cost.png" alt="Example of asymmetric interface costs: 30 in one direction and 10 in the other." width="788">
  <br>
  <em>Figure 16. Example of asymmetric interface costs: 30 in one direction and 10 in the other.</em>
</p>

Changing R1’s outgoing cost does not automatically change R2’s outgoing cost. Consequently, forward and reverse paths can be different.

<p align="center">
  <img src="images/directional-path-example.png" alt="Illustrative two-path topology used to reason about forward and reverse traffic." width="738">
  <br>
  <em>Figure 17. Illustrative two-path topology used to reason about forward and reverse traffic.</em>
</p>

In this illustrative example, if the remaining costs to Network X are equal, R1 prefers the path with outgoing cost 10 over the path with outgoing cost 30. In the reverse direction, equal total costs may permit both paths to be installed.

### 5.2 Equal-cost multipath and forwarding

OSPF can install multiple eligible paths with the same total cost. The routing table supplies those next hops to the forwarding plane. Cisco Express Forwarding (CEF) typically uses a hash based on packet header fields to select a next hop, keeping packets of a flow on a consistent path where possible. This is not necessarily an alternating packet-by-packet distribution or an exact 50/50 traffic split.

The original notes explored disabling CEF and route caching as a way of changing switching behavior. This was not a verified experiment in this lab. Per-packet forwarding options are platform-dependent, and disabling CEF is not a recommended normal load-balancing solution.

### 5.3 Applying explicit costs

I applied the target interface costs shown in the topology. The R2 configuration is particularly important because its Area 10 interface has a higher cost than R3's alternative path.

```cisco
interface GigabitEthernet0/0
 ip ospf cost 10
interface GigabitEthernet0/1
 ip ospf cost 100
```

### 5.4 Investigating the Type 3 metric from R2

I wanted to understand what R2 actually advertises to routers on either side of the area boundary. From R1's perspective, I examined the Summary LSA for R4's loopback.

```cisco
R1# show ip ospf database summary
```

<p align="center">
  <img src="images/r1-summary-r4-loopback.png" alt="R2 advertises R4’s loopback with metric 101 into Area 0." width="794">
  <br>
  <em>Figure 18. R2 advertises R4’s loopback with metric 101 into Area 0.</em>
</p>

The Link State ID is `192.168.40.1`, the mask is /32, and the Advertising Router is `2.2.2.2`. The metric is 101. This is R2’s cost to the destination, not R1’s complete cost.

I then examined the reverse advertisement from R4’s perspective.

```cisco
R4# show ip ospf database summary
```

<p align="center">
  <img src="images/r4-summary-r1-loopback.png" alt="R2 advertises R1’s loopback with metric 11 into Area 10." width="798">
  <br>
  <em>Figure 19. R2 advertises R1’s loopback with metric 11 into Area 10.</em>
</p>

The Link State ID is now `192.168.1.1`, again advertised by R2. The metric is 11. Why do these values differ, and why is each one greater by 1 than the expected interface cost?

<p align="center">
  <img src="images/r2-area10-cost.png" alt="R2 Gi0/1 reports an OSPF cost of 100." width="850">
  <br>
  <em>Figure 20. R2 Gi0/1 reports an OSPF cost of 100.</em>
</p>

The outgoing interface toward R4 contributes 100 to R2’s path.

<p align="center">
  <img src="images/r2-area0-cost.png" alt="R2 Gi0/0 reports an OSPF cost of 10." width="850">
  <br>
  <em>Figure 21. R2 Gi0/0 reports an OSPF cost of 10.</em>
</p>

The outgoing interface toward R1 contributes 10. Neither interface explains the additional 1 by itself.

### 5.5 Comparing a transit prefix with a loopback prefix

<p align="center">
  <img src="images/r2-summary-transit-prefix.png" alt="R2 advertises 10.0.24.0/30 with metric 100." width="850">
  <br>
  <em>Figure 22. R2 advertises 10.0.24.0/30 with metric 100.</em>
</p>

The numbered point-to-point subnet is advertised with metric 100, without an additional 1. This suggests the difference is related to the destination prefix rather than a fixed penalty for crossing an area boundary. I therefore inspected the destination loopbacks.

<p align="center">
  <img src="images/r4-loopback-cost.png" alt="R4 Loopback0 is configured as /24, treated as a stub host and has cost 1." width="850">
  <br>
  <em>Figure 23. R4 Loopback0 is configured as /24, treated as a stub host and has cost 1.</em>
</p>

R4’s loopback contributes 1 to the path from R2.

<p align="center">
  <img src="images/r1-loopback-cost.png" alt="R1 Loopback0 also has cost 1." width="850">
  <br>
  <em>Figure 24. R1 Loopback0 also has cost 1.</em>
</p>

The additional metric is now explained in both directions.

| Destination | R2 outgoing interface cost | Destination loopback cost | Type 3 metric |
|---|---:|---:|---:|
| R4 loopback | 100 | 1 | 101 |
| R1 loopback | 10 | 1 | 11 |

### 5.6 Calculating the complete inter-area cost

R1 must add its own cost to reach R2 to the advertised metric of 101.

<p align="center">
  <img src="images/path-via-r2.png" alt="Calculation of R1’s candidate path to R4 through R2." width="850">
  <br>
  <em>Figure 25. Calculation of R1’s candidate path to R4 through R2.</em>
</p>

```text
R2 to R4 loopback = 100 + 1 = 101
R1 to R2          = 10
Total via R2      = 111
```

I expected to see this metric in the routing table. Instead, the actual output showed a different result.

```cisco
R1# show ip route ospf
```

<p align="center">
  <img src="images/r1-selected-route.png" alt="R1 installs the R4 loopback with metric 21 through 10.0.13.2." width="850">
  <br>
  <em>Figure 26. R1 installs the R4 loopback with metric 21 through 10.0.13.2.</em>
</p>

The installed next hop is R3, not R2. The `[110/21]` value identifies administrative distance 110 and total OSPF cost 21. My calculation through R2 was valid, but it represented only one candidate path.

<p align="center">
  <img src="images/compare-abr-paths.png" alt="Comparison of the two candidate inter-area paths." width="850">
  <br>
  <em>Figure 27. Comparison of the two candidate inter-area paths.</em>
</p>

| Candidate path | Cost to ABR | Advertised metric | Total cost |
|---|---:|---:|---:|
| R1 → R2 → R4 loopback | 10 | 101 | 111 |
| R1 → R3 → R4 loopback | 10 | 11 | **21** |

R3 advertises a lower metric because its outgoing interface toward R4 costs 10 rather than 100. R1 therefore selects R3 for this inter-area destination.

### 5.7 Verifying the forwarding path

```cisco
R1# traceroute 192.168.40.1 source 192.168.1.1
R1# ping 192.168.40.1 source 192.168.1.1
```

<p align="center">
  <img src="images/r1-to-r4-connectivity.png" alt="Traceroute through R3 and successful sourced ping to R4." width="850">
  <br>
  <em>Figure 28. Traceroute through R3 and successful sourced ping to R4.</em>
</p>

The traceroute identifies `10.0.13.2` followed by `10.0.34.2`, matching the selected R3 path. All five echo requests succeed. This connects the control-plane calculation to actual forwarding behavior.

<a id="section-6"></a>

## 6. Connecting Area 20 without a backbone attachment

### 6.1 Experimental setup

Having established inter-area routing between Areas 0 and 10, I wanted to test whether connecting two non-backbone areas directly would provide the same behavior. I added R5 and R6 to Area 20, with R4 participating in both Areas 10 and 20.

<p align="center">
  <img src="images/area20-topology.png" alt="Area 20 attached to R4 without a physical Area 0 connection." width="780">
  <br>
  <em>Figure 29. Area 20 attached to R4 without a physical Area 0 connection.</em>
</p>

The original notes do not record the full Area 20 configuration. The investigation therefore focuses on the recorded routing and protocol outputs rather than inventing missing configuration.

### 6.2 Observed routing failure

```cisco
R5# show ip route ospf
```

<p align="center">
  <img src="images/r5-before-backbone.png" alt="R5 learns R6’s loopback as an intra-area route." width="850">
  <br>
  <em>Figure 30. R5 learns R6’s loopback as an intra-area route.</em>
</p>

R5 has an intra-area route to R6 but no expected inter-area routes to Areas 0 or 10.

<p align="center">
  <img src="images/r6-before-backbone.png" alt="R6 routing table before backbone extension." width="850">
  <br>
  <em>Figure 31. R6 routing table before backbone extension.</em>
</p>

R6 likewise learns local Area 20 destinations but lacks the expected remote prefixes. This indicates that local OSPF operation is working, while inter-area propagation is not.

### 6.3 Investigating R4’s router role

```cisco
R4# show ip ospf
```

<p align="center">
  <img src="images/r4-not-abr.png" alt="R4 protocol output does not identify it as an ABR." width="850">
  <br>
  <em>Figure 32. R4 protocol output does not identify it as an ABR.</em>
</p>

I compared this output with a known working ABR.

<p align="center">
  <img src="images/r2-known-abr.png" alt="R2 protocol output explicitly identifies its ABR role." width="850">
  <br>
  <em>Figure 33. R2 protocol output explicitly identifies its ABR role.</em>
</p>

R4 maintains LSDB information for two areas, but in the observed Cisco implementation that alone does not make it an operational ABR.

### 6.4 Backbone attachment requirements

[RFC 3509, Section 2.1](https://www.rfc-editor.org/rfc/rfc3509.html#section-2.1) distinguishes an actively attached area from an active backbone connection in Cisco's alternative ABR behavior.

| Condition | Meaning | R4 before virtual links |
|---|---|---|
| Multiple actively attached areas | At least two areas with active OSPF interfaces | Satisfied |
| Same local OSPF process | Participating areas belong to one process | Satisfied |
| Active backbone attachment | Area 0 participates in the process | Missing |
| Active backbone connection | Area 0 has at least one FULL adjacency | Missing |

The distinction matters: ABR identification and operational backbone connectivity are related but separate conditions.

I considered adding a loopback to R4 and assigning it to Area 0. Although this could create a local backbone attachment, it would not establish an adjacency with the existing backbone. R4 would still lack a synchronized backbone topology. The solution must provide logical connectivity to the existing Area 0, not simply create another isolated Area 0 interface.

<a id="section-7"></a>

## 7. Extending Area 0 using virtual links

### 7.1 Internal operation

An OSPF virtual link establishes a logical point-to-point backbone adjacency through a shared non-backbone transit area. The underlying interfaces remain in their original area. No additional cable or dedicated subnet is required.

In this topology, Area 10 can provide transit reachability between R4 and an existing ABR. OSPF first calculates intra-area reachability to the remote endpoint. It then exchanges unicast virtual-link Hello packets, establishes an Area 0 adjacency, and synchronizes the backbone LSDB over that logical connection. R4 can subsequently originate the appropriate inter-area reachability information.

| Candidate endpoint | Existing Area 0 connection | Shares Area 10 with R4 | Suitable here |
|---|---|---|---|
| R1 | Yes | No | No |
| R2 | Yes | Yes | Yes |
| R3 | Yes | Yes | Yes |

The transit area must support virtual links; stub areas and NSSAs cannot serve this purpose. I selected R2 for the initial experiment.

### 7.2 Configuration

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

The area argument identifies the transit area, not the area of the resulting adjacency. The second argument identifies the remote endpoint's OSPF router ID, not its interface IP address. Both endpoints require configuration.

### 7.3 Routing table changes

```cisco
R4# show ip route ospf
```

<p align="center">
  <img src="images/r4-routes-after-first-virtual-link.png" alt="R4 learns backbone destinations as intra-area routes." width="850">
  <br>
  <em>Figure 34. R4 learns backbone destinations as intra-area routes.</em>
</p>

The route classification changes from `O IA` to `O` for backbone destinations. R4 is now logically part of Area 0, even though its physical interfaces remain in Areas 10 and 20. The routing output shows the actual next-hop interfaces used for forwarding.

### 7.4 Confirming the new ABR role

```cisco
R4# show ip ospf
```

<p align="center">
  <img src="images/r4-abr-after-virtual-link.png" alt="R4 now identifies itself as an area border router." width="850">
  <br>
  <em>Figure 35. R4 now identifies itself as an area border router.</em>
</p>

The virtual link satisfies the previously missing backbone attachment.

<p align="center">
  <img src="images/r4-three-area-state.png" alt="R4 OSPF process reports backbone and non-backbone areas." width="850">
  <br>
  <em>Figure 36. R4 OSPF process reports backbone and non-backbone areas.</em>
</p>

R4 now maintains Area 0 information in addition to Areas 10 and 20. The areas remain distinct; the transit area has not been converted into the backbone.

### 7.5 Backbone LSDB and DoNotAge

```cisco
R4# show ip ospf database
```

<p align="center">
  <img src="images/r4-backbone-lsdb.png" alt="R4’s Area 0 Router LSAs, including entries marked DNA." width="850">
  <br>
  <em>Figure 37. R4’s Area 0 Router LSAs, including entries marked DNA.</em>
</p>

R4 can now see Router LSAs from R1, R2 and R3 in Area 0, as well as its own backbone Router LSA. Several received entries carry the DoNotAge (DNA) indication. This mechanism avoids unnecessary periodic refresh flooding over a demand circuit while the topology remains unchanged.

DNA does not prevent topology updates. If a router originates a changed LSA, the update can still be flooded across the virtual link.

```cisco
R4# show ip ospf database router
```

<p align="center">
  <img src="images/r4-detailed-backbone-lsa.png" alt="Detailed backbone Router LSA showing the DoNotAge indication." width="850">
  <br>
  <em>Figure 38. Detailed backbone Router LSA showing the DoNotAge indication.</em>
</p>

The detailed output confirms that DNA is associated with the LSA age field, rather than a new route type.

### 7.6 Virtual-link state and Hello suppression

```cisco
R4# show ip ospf virtual-links
```

<p align="center">
  <img src="images/r4-virtual-link-state.png" alt="Virtual link to R2 is up, FULL and operating with Hello suppression." width="850">
  <br>
  <em>Figure 39. Virtual link to R2 is up, FULL and operating with Hello suppression.</em>
</p>

The output identifies Area 10 as the transit area and Gi0/1 as the underlying interface. The logical interface is point-to-point, and the adjacency is FULL. The observed virtual-link cost is derived from the intra-area path to the endpoint.

Two separate adjacencies are involved:

| Adjacency | Area | Periodic Hellos |
|---|---:|---|
| Physical R4–R2 adjacency | 10 | Continue normally |
| Logical virtual adjacency | 0 | Suppressed in the observed demand-circuit state |

Initially, Hello packets are needed to establish the virtual adjacency. After the observed suppression is negotiated, periodic virtual-link Hellos are no longer required in the same way. The underlying transit area's routing information determines whether the endpoint remains reachable.

| Mechanism | Function |
|---|---|
| Hello suppression | Reduces periodic neighbor-maintenance traffic across the virtual adjacency |
| DoNotAge | Reduces periodic LSA refresh flooding across the demand circuit |

Neither mechanism prevents changed LSAs from being exchanged. This raised the next question: what happens if the endpoint remains reachable through Area 10 but loses its own physical connection to Area 0?

<a id="section-8"></a>

## 8. Failure testing and virtual-link redundancy

### 8.1 Test 1 — Loss of R2's backbone-facing interface

**Objective:** Determine whether the virtual link remains operational when R2 loses its physical adjacency to R1.

```cisco
R2(config)# interface GigabitEthernet0/0
R2(config-if)# shutdown
```

<p align="center">
  <img src="images/r2-backbone-shutdown.png" alt="R2 loses its physical Area 0 adjacency to R1." width="850">
  <br>
  <em>Figure 40. R2 loses its physical Area 0 adjacency to R1.</em>
</p>

The adjacency log reports the neighbor transition from FULL to DOWN. The Area 10 link between R2 and R4 remains available.

```cisco
R4# show ip route ospf
```

<p align="center">
  <img src="images/r4-routes-backbone-failure.png" alt="R4 loses its route to R1’s loopback despite the surviving virtual link." width="850">
  <br>
  <em>Figure 41. R4 loses its route to R1’s loopback despite the surviving virtual link.</em>
</p>

The unexpected result was that R4 did not switch to the available inter-area path through R3. The virtual link to R2 remained operational because its endpoint was still reachable through Area 10. However, that logical backbone segment was disconnected from the rest of Area 0.

My initial explanation focused on the preference for intra-area routes over inter-area routes. That preference is relevant when both routes are eligible, but it does not fully explain a missing route. In this scenario, R4 still has an active backbone adjacency and its ABR inter-area calculation is constrained by backbone routing rules. The alternative summary information from a non-backbone area is not simply treated as an unrestricted backup.

> **Finding:** A FULL virtual adjacency is not proof of end-to-end backbone reachability.

### 8.2 Test 2 — Loss of R2's transit-facing interface

I restored R2's backbone-facing interface before shutting down the interface toward R4. This isolates a different failure: loss of the transit path supporting the virtual link.

```cisco
R2(config)# interface GigabitEthernet0/0
R2(config-if)# no shutdown
R2(config-if)# interface GigabitEthernet0/1
R2(config-if)# shutdown
```

<p align="center">
  <img src="images/r2-transit-shutdown.png" alt="R2 loses both its Area 10 adjacency to R4 and the associated virtual adjacency." width="850">
  <br>
  <em>Figure 42. R2 loses both its Area 10 adjacency to R4 and the associated virtual adjacency.</em>
</p>

Unlike the first test, the virtual adjacency now goes down because the underlying transit reachability to the endpoint is lost.

<p align="center">
  <img src="images/r4-inter-area-fallback.png" alt="R4 installs inter-area routes through R3 after losing the virtual adjacency." width="850">
  <br>
  <em>Figure 43. R4 installs inter-area routes through R3 after losing the virtual adjacency.</em>
</p>

The route to R1’s loopback is now `O IA` via `10.0.34.1`. R4 can use the remaining physical adjacency to R3 for its own inter-area reachability.

<p align="center">
  <img src="images/r4-fallback-ping.png" alt="R4 successfully pings R1 and traces the path through R3." width="850">
  <br>
  <em>Figure 44. R4 successfully pings R1 and traces the path through R3.</em>
</p>

At first, this appeared to resolve the failure. However, verifying only R4 would overlook the routers downstream in Area 20.

```cisco
R5# show ip route ospf
```

<p align="center">
  <img src="images/r5-routes-after-virtual-link-loss.png" alt="R5 lacks the expected inter-area routes after R4 loses its backbone adjacency." width="850">
  <br>
  <em>Figure 45. R5 lacks the expected inter-area routes after R4 loses its backbone adjacency.</em>
</p>

R5 still has its intra-area route to R6, but it no longer has the expected reachability to R1. R4's own connectivity through R3 does not provide the operational backbone attachment needed to exchange inter-area routing information for Area 20.

This is the central failure discovered in the lab: local recovery on R4 is not equivalent to recovery of the downstream area.

### 8.3 Test 3 — Establishing an alternative virtual link through R3

R3 shares Area 10 with R4 and has its own physical backbone connection. I configured a second virtual-link endpoint to restore R4's logical backbone connectivity through R3.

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

The recorded configuration logs show the virtual adjacency reaching FULL. During configuration, a mismatched-area message appeared before the matching endpoint configuration was complete; the subsequent FULL state confirms successful establishment.

### 8.4 Verifying R4's route classification

```cisco
R4# show ip route ospf
```

<p align="center">
  <img src="images/r4-routes-via-second-virtual-link.png" alt="R4 again learns backbone destinations as intra-area routes through R3." width="850">
  <br>
  <em>Figure 46. R4 again learns backbone destinations as intra-area routes through R3.</em>
</p>

The route to R1’s loopback returns to `O`, with next hop `10.0.34.1` through Gi0/0. This demonstrates restored logical backbone connectivity, rather than merely the inter-area fallback observed in Test 2.

### 8.5 Verifying downstream recovery on R5

<p align="center">
  <img src="images/r5-restored-inter-area-routes.png" alt="R5 routing table after establishing the alternative virtual link." width="850">
  <br>
  <em>Figure 47. R5 routing table after establishing the alternative virtual link.</em>
</p>

R5 now learns remote prefixes as `O IA` routes. I verified that those routes also provide working data-plane connectivity.

```cisco
R5# ping 192.168.1.1
R5# traceroute 192.168.1.1
```

<p align="center">
  <img src="images/r5-restored-connectivity.png" alt="R5 successfully reaches R1 through R4 and R3." width="850">
  <br>
  <em>Figure 48. R5 successfully reaches R1 through R4 and R3.</em>
</p>

The traceroute passes through `10.0.45.1`, `10.0.34.1` and `10.0.13.1`. All five ping requests succeed.

### 8.6 Verifying downstream recovery on R6

<p align="center">
  <img src="images/r6-restored-inter-area-routes.png" alt="R6 routing table after restoring backbone connectivity through R3." width="850">
  <br>
  <em>Figure 49. R6 routing table after restoring backbone connectivity through R3.</em>
</p>

R6 also receives inter-area routes through the Area 20 flooding and routing calculation process. R5 is the forwarding next hop; R4 is the ABR originating the relevant Type 3 LSAs.

```cisco
R6# ping 192.168.1.1
R6# traceroute 192.168.1.1
```

<p align="center">
  <img src="images/r6-restored-connectivity.png" alt="R6 successfully reaches R1 through R5, R4 and R3." width="850">
  <br>
  <em>Figure 50. R6 successfully reaches R1 through R5, R4 and R3.</em>
</p>

The traceroute includes `10.0.56.1`, `10.0.45.1`, `10.0.34.1` and `10.0.13.1`. The successful ping confirms end-to-end reachability from the farthest router in Area 20.

### 8.7 Failure analysis summary

| Scenario | R4 backbone state | R4 route to R1 | Area 20 outcome |
|---|---|---|---|
| R2 backbone interface down | Virtual link remains up, backbone partitioned | Lost | Not separately verified in this test |
| R2 transit interface down | Virtual link down | O IA via R3 | R5 lacks remote routes |
| Alternative virtual link established | Logical backbone restored through R3 | O via R3 | R5 and R6 have O IA routes and successful pings |

The recorded experiments establish the benefit of the alternative endpoint. They do not demonstrate every possible failover scenario or prove that both virtual links were simultaneously tested under all failures.

<a id="section-9"></a>

## 9. Conclusion

The lab began with a single-area baseline and progressed to a three-area OSPF domain. Examining Router LSAs revealed that OSPF's topology representation depends on the configured network type. Examining Summary LSAs demonstrated that inter-area metrics include both the cost to the advertising ABR and the metric advertised by that ABR, including destination loopback costs where applicable.

The Area 20 experiment demonstrated that attaching a router to multiple non-backbone areas does not by itself establish operational backbone connectivity. Virtual links resolved this by extending Area 0 logically through Area 10, allowing R4 to operate as an ABR for Area 20.

The failure experiments further demonstrated that virtual-link state, local router reachability and downstream area reachability must be verified separately. Establishing the alternative virtual link through R3 restored the missing inter-area routes and successful end-to-end connectivity from R5 and R6.

In production, a properly designed, contiguous physical backbone is generally preferable. Virtual links introduce dependencies on transit-area reachability and should be evaluated as part of the overall failure-domain design.

## References and scope

- [RFC 2328 — OSPF Version 2](https://www.rfc-editor.org/rfc/rfc2328.html): protocol reference for LSAs, route calculation and virtual links.
- [RFC 3509 — Alternative Implementations of OSPF Area Border Routers](https://www.rfc-editor.org/rfc/rfc3509.html): ABR behavior referenced in the original lab notes.
- [RFC 1793 — Extending OSPF to Support Demand Circuits](https://www.rfc-editor.org/rfc/rfc1793.html): background reference for demand-circuit behavior.

This document is based on the original 43-page EVE-NG lab record. Screenshots are original evidence; configuration blocks are consolidated rather than exported running configurations. The final paragraph of the original PDF contains an outdated statement that virtual links had not yet been implemented; the recorded configuration and verification on pages 31–43 establish the experiments described here. No additional lab execution was performed. Redistribution, external LSAs and special area types are reserved for subsequent labs.

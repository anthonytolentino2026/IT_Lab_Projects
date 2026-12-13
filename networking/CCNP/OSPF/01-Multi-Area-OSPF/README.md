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

The topology for this lab consists of six routers spread across three OSPF areas. I built it in EVE-NG, mainly to see how the information inside an OSPF database changes as we introduce area boundaries. Establishing connectivity is the easy part; understanding why a particular route appears (or disappears) is what makes this lab interesting.

Rather than configure all six routers immediately, I started with the backbone and added one area at a time. This gives us something to compare against when we eventually encounter a problem with Area 20.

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

<div align="center">

| Link  | First endpoint          | Second endpoint         | Area | Target cost |
| :---: | :---------------------: | :---------------------: | :--: | :---------: |
| R1–R2 | R1 Gi0/0 — 10.0.12.1/30 | R2 Gi0/0 — 10.0.12.2/30 | 0    | 10          |
| R1–R3 | R1 Gi0/1 — 10.0.13.1/30 | R3 Gi0/0 — 10.0.13.2/30 | 0    | 10          |
| R2–R4 | R2 Gi0/1 — 10.0.24.1/30 | R4 Gi0/1 — 10.0.24.2/30 | 10   | 100         |
| R3–R4 | R3 Gi0/1 — 10.0.34.1/30 | R4 Gi0/0 — 10.0.34.2/30 | 10   | 10          |
| R4–R5 | R4 Gi0/2 — 10.0.45.1/30 | R5 Gi0/0 — 10.0.45.2/30 | 20   | 10          |
| R5–R6 | R5 Gi0/1 — 10.0.56.1/30 | R6 Gi0/0 — 10.0.56.2/30 | 20   | 10          |

</div>

<div align="center">

| Router | Router ID    | Loopback prefix advertised | Area |
| :----: | :----------: | :------------------------: | :--: |
| R1     | 1.1.1.1      | 192.168.1.1/32             | 0    |
| R2     | 2.2.2.2      | 192.168.2.1/32             | 0    |
| R3     | 3.3.3.3      | 192.168.3.1/32             | 0    |
| R4     | 4.4.4.4      | 192.168.40.1/32            | 10   |
| R5     | Not recorded | 192.168.5.1/32             | 20   |
| R6     | Not recorded | 192.168.6.1/32             | 20   |

</div>

The interface costs in the diagram are for the metric experiment later on. For now, leave them at their defaults. Notice also that R4 has a /24 configured on its loopback; OSPF advertises it as a /32. The Area 20 interface addresses are taken from the topology and verification outputs, since I did not include the complete configuration of those routers in the original lab.

<a id="section-3"></a>

## 3. Establishing the Area 0 baseline

### 3.1 Why divide an OSPF domain into areas?

What actually separates a single-area OSPF network from a multi-area one? It is not the area number. We could run an isolated OSPF network in Area 10 just as easily as in Area 0. What matters is the information the routers share. Once their adjacencies are established and their databases synchronized, the routers in that area have the same view of its topology. Each still calculates its own shortest-path tree, starting from itself.

Now imagine putting ten routers in that same area. If one of their links fails, the change has to be flooded throughout the area. The other routers must update their LSDBs and, where necessary, recalculate their paths. As the topology grows, there is more information to maintain and process. This does not mean ten routers will necessarily converge slowly, or that an area should contain only three or four routers; the topology, timers and hardware all matter.

Dividing the network into areas gives us a way to contain that detailed topology information. For example, a change to a link in Area 0 does not require a router in Area 10 to learn the new layout of Area 0. It may only need an updated metric for a remote network. We will be able to see this difference in R4’s LSDB shortly.

The backbone is Area 0. Think of it as the common area through which the other areas exchange inter-area reachability. For now, Areas 10 and 20 will be normal areas, so they can accept intra-area, inter-area and external routes. We can leave the special area types for another lab.

### 3.2 Initial OSPF configuration

For the first part, I am only interested in R1, R2 and R3. The two /30 networks connect R1 to each of the other routers, and I added a loopback to each router so that we have actual remote prefixes to look for in the routing tables. All three routers use OSPF process 10; the process number is local to each router.

The OSPF configuration is straightforward. The network statements select the local interfaces that will participate in Area 0, including the loopbacks.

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

First, I checked the routing tables of all three routers. At this point we should only be seeing intra-area OSPF routes.

```cisco
show ip route
```

<p align="center">
  <img src="images/r1-area0-routes.png" alt="R1 routing table during the Area 0 baseline." width="780">
  <br>
  <em>Figure 2. R1 routing table during the Area 0 baseline.</em>
</p>

R1 has learned both remote loopbacks, 192.168.2.1 and 192.168.3.1. They appear as `O` because the destinations are in the same area as R1.

<p align="center">
  <img src="images/r2-area0-routes.png" alt="R2 routing table during the Area 0 baseline." width="780">
  <br>
  <em>Figure 3. R2 routing table during the Area 0 baseline.</em>
</p>

On R2, both remote loopbacks are reachable through R1. That includes R3’s loopback, even though R2 and R3 have no direct connection.

<p align="center">
  <img src="images/r3-area0-routes.png" alt="R3 routing table during the Area 0 baseline." width="780">
  <br>
  <em>Figure 4. R3 routing table during the Area 0 baseline.</em>
</p>

The same applies in reverse on R3. With the routes present on all three routers, I moved on to the neighbor table on R1.

### 3.4 Neighbor relationships and Ethernet network type

```cisco
R1# show ip ospf neighbor
```

<p align="center">
  <img src="images/r1-neighbors-broadcast.png" alt="R1 has FULL adjacencies with R2 and R3 on separate Ethernet segments." width="780">
  <br>
  <em>Figure 5. R1 has FULL adjacencies with R2 and R3 on separate Ethernet segments.</em>
</p>

Both router IDs appear in the neighbor table and both neighbors are FULL. One detail worth noticing is the DR and BDR designation beside the neighbors. R3 is DR on its segment and R2 is BDR on the other segment. These are separate elections, not a single election for the entire area.

We only have two routers on each link, so why are we seeing DR and BDR at all? The interfaces are Ethernet, which OSPF treats as broadcast by default. This will also affect the way each router describes its links in the LSDB.

### 3.5 Examining the LSDB

```cisco
R1# show ip ospf database
```

<p align="center">
  <img src="images/r1-area0-lsdb.png" alt="Area 0 Router LSA entries from R1’s database." width="780">
  <br>
  <em>Figure 6. Area 0 Router LSA entries from R1’s database.</em>
</p>

Here is the summarized LSDB from R1. There are three entries under Router Link States, one for each router in Area 0. Before adding another area, it is worth understanding the columns in this output because we will be using them throughout the lab.

<div align="center">

| LSA type | Name            | Typical Link State ID        | Originator / scope           |
| :------: | :-------------: | :--------------------------: | :--------------------------: |
| 1        | Router          | Originating router ID        | Each router, within its area |
| 2        | Network         | DR interface address         | DR, within its area          |
| 3        | Summary Network | Destination network          | ABR, within receiving area   |
| 4        | ASBR Summary    | ASBR router ID               | ABR, within receiving area   |
| 5        | AS External     | External destination network | ASBR, across eligible areas  |
| 7        | NSSA External   | External destination network | NSSA ASBR, within NSSA       |

</div>

**Link State ID.** In this output it looks like another copy of the router ID. That is true for a Router LSA, but not for every LSA type. A Network LSA uses the DR’s interface address, whereas a Summary Network LSA normally uses the destination network address. The table above is a useful reference when reading the database.

**Advertising Router.** This is the router ID of whoever originally created the LSA. Suppose R2 receives an LSA from R1 and floods it to another neighbor. The advertising router does not become R2 just because R2 transmitted it. The original router ID stays in the LSA. Together with the LSA type and Link State ID, it identifies the advertisement within its flooding scope.

There is a reason for the word *normally* in the table. Consider two advertised prefixes that have the same network address but different masks. Using the same Link State ID for both could cause a conflict if they came from the same originator. OSPF can use an alternative ID with host bits set to distinguish them; the mask inside each LSA tells us the actual network being advertised.

#### LSA age, sequence number and checksum

**Age.** This is how long an LSA instance has been aging, not how long the routers have been neighbors. It starts at zero when the LSA is originated, increases while stored in the LSDB, and is adjusted by the interface transmission delay during flooding.

<div align="center">

| Parameter     | Value   | Purpose                   |
| :-----------: | :-----: | :-----------------------: |
| Initial age   | 0 s     | Newly originated LSA      |
| LSRefreshTime | 1,800 s | Normal periodic refresh   |
| MaxAge        | 3,600 s | LSA expiration / flushing |
| MaxAgeDiff    | 900 s   | Age comparison threshold  |

</div>

**Sequence number.** Think of this as the version of an LSA. For example, a router could originate the following instances over time:

- `0x80000001` — initial instance.
- `0x80000002` — new instance after the link change.
- `0x80000003` — periodic refresh.
- `0x80000004` — another refresh or topology change.

The third instance in this example does not require a topology change. OSPF also refreshes LSAs periodically, so an increment in the sequence number alone is not evidence of a failure. The comparison is signed 32-bit, which is why the initial hexadecimal value is `0x80000001`.

**Checksum.** This is used to check the integrity of the LSA. The age field is deliberately excluded. Otherwise, every time the age changed, the checksum would change too, even though the topology information remained identical.

Suppose R1 already has an LSA and receives another copy of it. To decide which instance is more recent, it compares these fields in order:

1. Prefer the higher sequence number.
2. If equal, prefer the higher checksum.
3. If still equal and only one is at MaxAge, prefer the MaxAge instance so the old information can be flushed.
4. If neither rule distinguishes them and the age difference exceeds 900 seconds, prefer the younger instance.

If none of those comparisons distinguishes the instances, OSPF treats them as equally recent. In particular, a lower age does not automatically mean that the LSA is newer.

**Link Count.** This one is easy to misinterpret. It counts the link descriptions inside a Type 1 LSA. A router can have two descriptions for a single interface, and the same router can have different link counts in different areas. We can see this by looking at R2 in more detail.

### 3.6 Investigating Router LSA link descriptions

```cisco
R1# show ip ospf database router 2.2.2.2
```

<p align="center">
  <img src="images/r2-router-lsa-broadcast.png" alt="R2 Router LSA before changing the Ethernet network type." width="780">
  <br>
  <em>Figure 7. R2 Router LSA before changing the Ethernet network type.</em>
</p>

R2 has two descriptions in this output. The first is its loopback, `192.168.2.1/32`, listed as a stub network. The other is a transit network with Link ID `10.0.12.1` and Link Data `10.0.12.2`. Notice that the former is R1’s interface address and the latter is R2’s own address.

The loopback has no OSPF neighbor attached to it, so representing it as a stub makes sense. The Ethernet segment, on the other hand, is represented as a transit network because we are still using the broadcast network type. The DR originates a Type 2 LSA for that network, and the routers reference it from their Router LSAs. This is not the same as describing a direct link to another router ID.

### 3.7 Changing the network type to point-to-point

Since there are only two routers on this Ethernet segment, I changed the OSPF network type to point-to-point. Apply the setting at both ends of the link.

```cisco
interface GigabitEthernet0/0
 ip ospf network point-to-point
```

Once the adjacency returned to FULL, I looked at the same Router LSA again. Compare the descriptions with the previous output.

<p align="center">
  <img src="images/r2-router-lsa-point-to-point.png" alt="R2 Router LSA after changing the network type." width="780">
  <br>
  <em>Figure 8. R2 Router LSA after changing the network type.</em>
</p>

<div align="center">

| Link description              | Broadcast | Point-to-point |
| :---------------------------: | :-------: | :------------: |
| Loopback stub prefix          | Present   | Present        |
| Transit network               | Present   | Absent         |
| Link to neighboring router ID | Absent    | Present        |
| Numbered /30 stub prefix      | Absent    | Present        |
| Total link descriptions       | 2         | 3              |

</div>

We now have three descriptions instead of two. The loopback is still there, but the transit network description has been replaced by two entries: a point-to-point link identifying R1 by its router ID, and a stub network representing 10.0.12.0/30. R2 still has the same physical interface and the same neighbor. It is the way OSPF describes that interface that has changed.

This also explains why R2 can have three link descriptions in Area 0 but only two in Area 10 once its numbered point-to-point link to R4 is configured there: the loopback belongs to Area 0, not Area 10.

### 3.8 Interface state and timers

```cisco
R1# show ip ospf interface GigabitEthernet0/0
```

<p align="center">
  <img src="images/r1-point-to-point-interface.png" alt="R1 interface state, network type, cost and timer values." width="780">
  <br>
  <em>Figure 9. R1 interface state, network type, cost and timer values.</em>
</p>

The interface output confirms the change to `POINT_TO_POINT`. It is still in Area 0, its cost is 1, and there is one neighbor with one full adjacency. The timers are also visible here.

<div align="center">

| Timer      | Observed value | Interpretation                                                                     |
| :--------: | :------------: | :--------------------------------------------------------------------------------: |
| Hello      | 10 s           | Periodic neighbor discovery and maintenance                                        |
| Dead       | 40 s           | Neighbor inactivity threshold                                                      |
| Wait       | 40 s           | Used for DR/BDR election on applicable network types, not this point-to-point link |
| Retransmit | 5 s            | Retransmission interval for unacknowledged link-state information                  |

</div>

The Wait timer might look unnecessary here, and it is: point-to-point OSPF does not elect a DR or BDR. The retransmit interval is different. If a flooded LSA has not been acknowledged, OSPF can retransmit it after that interval. This is how OSPF provides reliable flooding without using TCP.

With that in mind, we can now add Area 10 and compare the databases across an area boundary.

<a id="section-4"></a>

## 4. Extending the domain into Area 10

### 4.1 Introducing the area border routers

R4 has two links, one to R2 and another to R3. I assigned both to Area 10, along with R4’s loopback. R2 and R3 keep their existing Area 0 configuration; we only need to add the interfaces facing R4.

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

Both adjacencies reached FULL. R2 and R3 now belong to two areas, whereas R4 belongs only to Area 10. This is where the LSDB starts to look different.

### 4.2 Examining R4's database

```cisco
R4# show ip ospf database
```

<p align="center">
  <img src="images/r4-area10-lsdb.png" alt="R4 database containing Router, Network and Summary Network LSAs." width="780">
  <br>
  <em>Figure 11. R4 database containing Router, Network and Summary Network LSAs.</em>
</p>

The first thing I noticed was how many entries appeared under Summary Net Link States. Some of the destination networks appear more than once, with different advertising routers. R4 also has Router LSAs for R2, R3 and itself, along with Network LSAs for the broadcast segments.

Look at R1’s loopback in particular. It belongs to R1, yet the advertising routers are R2 and R3. Neither entry was originated by R1. To understand why, we need to look at the Router LSAs separately.

```cisco
R4# show ip ospf database router
```

<p align="center">
  <img src="images/r4-area10-router-lsas.png" alt="Detailed Area 10 Router LSAs from R4’s perspective." width="780">
  <br>
  <em>Figure 12. Detailed Area 10 Router LSAs from R4’s perspective.</em>
</p>

There is no Router LSA for R1 in this Area 10 database. R2 and R3 are not passing R1’s Type 1 LSA into Area 10. Instead, they calculate reachability within Area 0 and originate their own Type 3 LSAs for those destinations. R4 can therefore reach R1 without knowing the details of R1’s interfaces or its neighbors.

### 4.3 Type 1 versus Type 3 LSAs

<div align="center">

| Property    | Type 1 Router LSA                  | Type 3 Summary Network LSA          |
| :---------: | :--------------------------------: | :---------------------------------: |
| Originator  | Router in the area                 | ABR                                 |
| Information | Router links, link types and costs | Destination prefix, mask and metric |
| Purpose     | Build the area's topology          | Advertise inter-area reachability   |
| Flooding    | Within originating area            | Within receiving area               |

</div>

The important distinction is that a Type 1 LSA describes links in an area, while a Type 3 LSA describes a destination and the metric to reach it from the ABR. The word summary does not necessarily mean the networks have been aggregated; we are still advertising individual prefixes in this lab.

R4 will calculate its own path to R2 or R3 and add the metric advertised by that router. We will work through the actual numbers in the next part.

### 4.4 Confirming the ABR role

```cisco
R2# show ip protocols
```

<p align="center">
  <img src="images/r2-abr-role.png" alt="R2 reports that it is an area border router." width="584">
  <br>
  <em>Figure 13. R2 reports that it is an area border router.</em>
</p>

Notice the ABR designation in R2’s output. It is attached to both Area 0 and Area 10, and it maintains separate topology information for each. R3 has the same role. Keep this output in mind when we eventually connect Area 20 to R4.

### 4.5 Verifying inter-area routes

```cisco
R4# show ip route ospf
```

<p align="center">
  <img src="images/r4-inter-area-routes.png" alt="R4 installs O IA routes to backbone prefixes." width="780">
  <br>
  <em>Figure 14. R4 installs O IA routes to backbone prefixes.</em>
</p>

The remote networks now appear as `O IA` on R4. The metrics are still quite small, mostly because the Gigabit Ethernet interfaces have a cost of 1 with the default 100 Mbps reference bandwidth. Where the total costs are equal, R4 can install both next hops.

<a id="section-5"></a>

## 5. Investigating OSPF metrics and path selection

### 5.1 Directional interface costs

Before changing the costs to match the topology, there is something about OSPF metrics that I want to make clear. A cost belongs to an interface in a particular direction, not to the cable connecting two routers.

By default, IOS calculates the cost using reference bandwidth divided by interface bandwidth, with a minimum integer cost of 1. We can override that value using `ip ospf cost`.

<p align="center">
  <img src="images/symmetric-cost.png" alt="Example of symmetric interface costs: 10 in both directions." width="778">
  <br>
  <em>Figure 15. Example of symmetric interface costs: 10 in both directions.</em>
</p>

In this example, both ends of the link have cost 10. That is because each router has its own cost of 10 configured, not because one router has inherited the other router’s value.

<p align="center">
  <img src="images/asymmetric-cost.png" alt="Example of asymmetric interface costs: 30 in one direction and 10 in the other." width="780">
  <br>
  <em>Figure 16. Example of asymmetric interface costs: 30 in one direction and 10 in the other.</em>
</p>

If we change the cost on R1, R2’s outgoing cost remains the same. This means that the path taken by traffic in one direction does not necessarily have to be the preferred path in the opposite direction.

<p align="center">
  <img src="images/directional-path-example.png" alt="Illustrative two-path topology used to reason about forward and reverse traffic." width="738">
  <br>
  <em>Figure 17. Illustrative two-path topology used to reason about forward and reverse traffic.</em>
</p>

Consider the path to Network X. Assuming the other portions of the paths have equal costs, R1 would choose the outgoing link with cost 10 rather than 30. In the reverse direction, the two paths could have equal total costs. That gives us an opportunity to talk about load sharing.

### 5.2 Equal-cost multipath and forwarding

If the router has two equal-cost routes, does that mean the first packet goes through R2, the second through R3, and so on?

Not by default. OSPF is responsible for calculating and installing the equal-cost routes. It is not responsible for choosing an exit interface for every individual packet. That part is handled by the forwarding mechanism, normally CEF on Cisco IOS.

CEF can use a hash of packet header fields, such as the source and destination IP addresses, to select a next hop. Packets belonging to the same flow generally take the same path. This helps preserve packet order, but it also means that two equal-cost routes do not necessarily carry exactly half the traffic each.

Per-packet load sharing is another possibility. In my original notes I considered these older switching commands:

```cisco
no ip cef
no ip route-cache
```

There is an important distinction here: disabling CEF or route caching is not itself a reliable way to configure per-packet load sharing. Those commands affect the switching mechanism and are platform-dependent. I did not test them in this lab, and I would not disable CEF in production just to distribute traffic across equal-cost routes.

For our experiment, we only need to observe which routes OSPF installs.

### 5.3 Applying explicit costs

I then applied the costs from the original topology. R2 is the interesting router here because its link toward R4 has a cost of 100, while the alternative through R3 has a cost of 10.

```cisco
interface GigabitEthernet0/0
 ip ospf cost 10
interface GigabitEthernet0/1
 ip ospf cost 100
```

### 5.4 Investigating the Type 3 metric from R2

With the new costs in place, I wanted to see what metric R2 actually advertises into each area. Starting on R1, we can look at the Type 3 LSA for R4’s loopback.

```cisco
R1# show ip ospf database summary
```

<p align="center">
  <img src="images/r1-summary-r4-loopback.png" alt="R2 advertises R4’s loopback with metric 101 into Area 0." width="780">
  <br>
  <em>Figure 18. R2 advertises R4’s loopback with metric 101 into Area 0.</em>
</p>

The advertising router is 2.2.2.2 and the destination is 192.168.40.1/32. What caught my attention was the metric: 101. I configured 100 on R2’s interface toward R4, so where did the extra 1 come from?

To see whether the same thing happens in the opposite direction, I checked R4’s database for the advertisement of R1’s loopback.

```cisco
R4# show ip ospf database summary
```

<p align="center">
  <img src="images/r4-summary-r1-loopback.png" alt="R2 advertises R1’s loopback with metric 11 into Area 10." width="780">
  <br>
  <em>Figure 19. R2 advertises R1’s loopback with metric 11 into Area 10.</em>
</p>

There it is again. R2 advertises a metric of 11 for 192.168.1.1, even though its interface toward R1 was configured with cost 10. Before assuming that OSPF adds something to inter-area routes, let us verify the actual interface costs on R2.

<p align="center">
  <img src="images/r2-area10-cost.png" alt="R2 Gi0/1 reports an OSPF cost of 100." width="780">
  <br>
  <em>Figure 20. R2 Gi0/1 reports an OSPF cost of 100.</em>
</p>

Gi0/1 is indeed configured with cost 100, as expected.

<p align="center">
  <img src="images/r2-area0-cost.png" alt="R2 Gi0/0 reports an OSPF cost of 10." width="780">
  <br>
  <em>Figure 21. R2 Gi0/0 reports an OSPF cost of 10.</em>
</p>

Gi0/0 is also correct at 10. The extra cost must be coming from somewhere beyond those interfaces.

### 5.5 Comparing a transit prefix with a loopback prefix

One way to narrow this down is to compare the advertisement of R4’s loopback with the advertisement of the actual link between R2 and R4.

<p align="center">
  <img src="images/r2-summary-transit-prefix.png" alt="R2 advertises 10.0.24.0/30 with metric 100." width="780">
  <br>
  <em>Figure 22. R2 advertises 10.0.24.0/30 with metric 100.</em>
</p>

The metric for 10.0.24.0/30 is exactly 100. If the extra 1 were an inter-area penalty, we would see 101 here as well. So the area boundary itself is not the reason.

Think about the destination in each case. To reach the /30 subnet, R2 only needs to account for its own interface. To reach 192.168.40.1, it needs to calculate a path to R4 and then to the stub network described by R4’s loopback. That suggests checking the loopback interface itself.

<p align="center">
  <img src="images/r4-loopback-cost.png" alt="R4 Loopback0 is configured as /24, treated as a stub host and has cost 1." width="780">
  <br>
  <em>Figure 23. R4 Loopback0 is configured as /24, treated as a stub host and has cost 1.</em>
</p>

There is our missing 1. R4’s loopback has OSPF cost 1, even though it is not a physical connection to another router. Its configured mask is /24, but OSPF treats it as a stub host and advertises a /32.

<p align="center">
  <img src="images/r1-loopback-cost.png" alt="R1 Loopback0 also has cost 1." width="780">
  <br>
  <em>Figure 24. R1 Loopback0 also has cost 1.</em>
</p>

R1’s loopback has the same cost. We can now account for both Type 3 metrics without introducing any extra cost for crossing an area boundary.

<div align="center">

| Destination | R2 outgoing interface cost | Destination loopback cost | Type 3 metric |
| :---------: | :------------------------: | :-----------------------: | :-----------: |
| R4 loopback | 100                        | 1                         | 101           |
| R1 loopback | 10                         | 1                         | 11            |

</div>

### 5.6 Calculating the complete inter-area cost

Now let us look at this from R1’s perspective. R2 advertises 101, but R1 still needs to get to R2 first. Its own interface toward R2 costs 10, so the total for that particular path should be 111.

<p align="center">
  <img src="images/path-via-r2.png" alt="Calculation of R1’s candidate path to R4 through R2." width="780">
  <br>
  <em>Figure 25. Calculation of R1’s candidate path to R4 through R2.</em>
</p>

```text
R2 to R4 loopback = 100 + 1 = 101
R1 to R2          = 10
Total via R2      = 111
```

I checked the routing table expecting to see that value. Instead, I found this:

```cisco
R1# show ip route ospf
```

<p align="center">
  <img src="images/r1-selected-route.png" alt="R1 installs the R4 loopback with metric 21 through 10.0.13.2." width="780">
  <br>
  <em>Figure 26. R1 installs the R4 loopback with metric 21 through 10.0.13.2.</em>
</p>

The metric is 21! Notice also that the exit interface is Gi0/1, not Gi0/0. The next hop is 10.0.13.2, which belongs to R3. The calculation of 111 was not wrong; I had only calculated one of the two available paths. The other ABR also advertises R4’s loopback, and R1 has to consider both advertisements.

<p align="center">
  <img src="images/compare-abr-paths.png" alt="Comparison of the two candidate inter-area paths." width="780">
  <br>
  <em>Figure 27. Comparison of the two candidate inter-area paths.</em>
</p>

<div align="center">

| Candidate path        | Cost to ABR | Advertised metric | Total cost |
| :-------------------: | :---------: | :---------------: | :--------: |
| R1 → R2 → R4 loopback | 10          | 101               | 111        |
| R1 → R3 → R4 loopback | 10          | 11                | 21         |

</div>

Both ABRs are equally far from R1, but they are not equally far from R4’s loopback. R3’s advertised metric is 11 instead of 101. Adding R1’s cost of 10 gives 21, which is exactly the second number in `[110/21]`. The first number is the administrative distance.

### 5.7 Verifying the forwarding path

```cisco
R1# traceroute 192.168.40.1 source 192.168.1.1
R1# ping 192.168.40.1 source 192.168.1.1
```

<p align="center">
  <img src="images/r1-to-r4-connectivity.png" alt="Traceroute through R3 and successful sourced ping to R4." width="780">
  <br>
  <em>Figure 28. Traceroute through R3 and successful sourced ping to R4.</em>
</p>

The traceroute goes through 10.0.13.2 and then 10.0.34.2, just as the routing table suggests. The sourced ping also succeeds, confirming that traffic can reach R4’s loopback and return to R1’s loopback. With Areas 0 and 10 working, we can move on to Area 20.

<a id="section-6"></a>

## 6. Connecting Area 20 without a backbone attachment

### 6.1 Experimental setup

I wondered what would happen if we connected two non-backbone areas directly. R4 already has routes to Area 0, so could we simply attach another area to it and let it advertise those routes to the new routers?

<p align="center">
  <img src="images/area20-topology.png" alt="Area 20 attached to R4 without a physical Area 0 connection." width="780">
  <br>
  <em>Figure 29. Area 20 attached to R4 without a physical Area 0 connection.</em>
</p>

I added R5 and R6 to Area 20 and included R4’s interface toward R5 in that area. The interface addressing and OSPF commands follow the same pattern as before; the complete configuration was not included in my lab notes. The interesting part is what happened afterward.

### 6.2 Observed routing failure

I checked the routing tables of R5 and R6, expecting to see inter-area routes.

```cisco
R5# show ip route ospf
```

<p align="center">
  <img src="images/r5-before-backbone.png" alt="R5 learns R6’s loopback as an intra-area route." width="780">
  <br>
  <em>Figure 30. R5 learns R6’s loopback as an intra-area route.</em>
</p>

R5 has an intra-area route to R6’s loopback, but where are the `O IA` routes? None of the expected remote networks appears here. The adjacency within Area 20 is working, so this is not simply a case of OSPF being down.

<p align="center">
  <img src="images/r6-before-backbone.png" alt="R6 routing table before backbone extension." width="780">
  <br>
  <em>Figure 31. R6 routing table before backbone extension.</em>
</p>

R6 has the same problem. Both routers know about their own area, but the information from Areas 0 and 10 has not reached them.

### 6.3 Investigating R4’s router role

Since R4 is the only router connecting Area 20 to the rest of the topology, I checked its OSPF process.

```cisco
R4# show ip ospf
```

<p align="center">
  <img src="images/r4-not-abr.png" alt="R4 protocol output does not identify it as an ABR." width="780">
  <br>
  <em>Figure 32. R4 protocol output does not identify it as an ABR.</em>
</p>

For comparison, here is the same information on R2.

<p align="center">
  <img src="images/r2-known-abr.png" alt="R2 protocol output explicitly identifies its ABR role." width="780">
  <br>
  <em>Figure 33. R2 protocol output explicitly identifies its ABR role.</em>
</p>

There is a line on R2 that is missing on R4: `It is an area border router`. That was the important discovery. R4 has interfaces in two areas and maintains LSDB information for both, but IOS does not identify it as an ABR in this configuration. Apparently, belonging to two areas is not enough.

### 6.4 Backbone attachment requirements

R2 has something that R4 does not: an attachment to Area 0. RFC 3509, section 2.1, describes the Cisco interpretation of an ABR and distinguishes an actively attached area from an active backbone connection.

<div align="center">

| Condition                        | Meaning                                        | R4 before virtual links |
| :------------------------------: | :--------------------------------------------: | :---------------------: |
| Multiple actively attached areas | At least two areas with active OSPF interfaces | Satisfied               |
| Same local OSPF process          | Participating areas belong to one process      | Satisfied               |
| Active backbone attachment       | Area 0 participates in the process             | Missing                 |
| Active backbone connection       | Area 0 has at least one FULL adjacency         | Missing                 |

</div>

An interface in Area 0 that is not down can satisfy the attachment condition, but a working backbone connection also requires a FULL adjacency. These are separate conditions; identifying a router as an ABR does not by itself guarantee that it can exchange information with the existing backbone.

I considered creating another loopback on R4 and assigning it to Area 0. That might satisfy the local area attachment requirement, but what would it actually connect to? R4 would still have no backbone neighbor with which to synchronize its Area 0 LSDB. We would have created an isolated portion of the backbone rather than connected R4 to the existing one.

<a id="section-7"></a>

## 7. Extending Area 0 using virtual links

### 7.1 Internal operation

This is where a virtual link becomes useful. We already have physical connectivity through Area 10. Instead of adding another cable, we can use that existing path to establish a logical point-to-point adjacency in Area 0.

Take R2 and R4 as an example. Their physical interfaces remain in Area 10, but they can establish a second OSPF adjacency that belongs to the backbone. Here is how the process works:

1. R2 and R4 calculate their intra-area paths to one another using the Area 10 LSDB.
2. Once the remote endpoint is reachable, OSPF exchanges unicast virtual-link Hello packets along that path.
3. The routers form a separate adjacency in Area 0 and exchange backbone database information.
4. R4 can now calculate backbone routes from its own Area 0 LSDB and advertise inter-area reachability into Area 20.

The important part is that Area 10 remains Area 10. We are carrying backbone OSPF traffic through it, not changing its area number or merging its LSDB with Area 0.

<div align="center">

| Candidate endpoint | Existing Area 0 connection | Shares Area 10 with R4 | Suitable here |
| :----------------: | :------------------------: | :--------------------: | :-----------: |
| R1                 | Yes                        | No                     | No            |
| R2                 | Yes                        | Yes                    | Yes           |
| R3                 | Yes                        | Yes                    | Yes           |

</div>

R2 is the endpoint I chose for the first test. R3 would also work because it shares Area 10 with R4 and has a connection to Area 0. R1 has backbone connectivity but does not share the transit area with R4. The transit area must support virtual links; it cannot be a stub area or NSSA.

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

In both commands, `area 10` identifies the transit area. The other argument is the remote router ID, not the IP address of its physical interface. We do not need another IP subnet or a loopback to carry the virtual link.

### 7.3 Routing table changes

Before this change, R4 reached R1 using an `O IA` route. I checked the routing table again to see whether establishing a virtual adjacency would change that classification.

```cisco
R4# show ip route ospf
```

<p align="center">
  <img src="images/r4-routes-after-first-virtual-link.png" alt="R4 learns backbone destinations as intra-area routes." width="780">
  <br>
  <em>Figure 34. R4 learns backbone destinations as intra-area routes.</em>
</p>

The backbone routes now appear as `O`. That is quite a change considering we have not moved a single physical interface into Area 0. R4 is now calculating those destinations using backbone topology information rather than relying solely on the Type 3 advertisements in Area 10.

### 7.4 Confirming the new ABR role

The routing table is one indication that the virtual link works, but I was more interested in whether R4 had become an ABR.

```cisco
R4# show ip ospf
```

<p align="center">
  <img src="images/r4-abr-after-virtual-link.png" alt="R4 now identifies itself as an area border router." width="780">
  <br>
  <em>Figure 35. R4 now identifies itself as an area border router.</em>
</p>

There it is: R4 is now identified as an area border router. Looking at the physical topology alone, that might seem strange because R4 still sits between Areas 10 and 20. The virtual adjacency supplies the backbone attachment that was missing earlier.

<p align="center">
  <img src="images/r4-three-area-state.png" alt="R4 OSPF process reports backbone and non-backbone areas." width="780">
  <br>
  <em>Figure 36. R4 OSPF process reports backbone and non-backbone areas.</em>
</p>

The area listing confirms this. R4 now has `Area BACKBONE(0)` in addition to Areas 10 and 20. We can check the LSDB to see what information it has actually learned through that connection.

### 7.5 Backbone LSDB and DoNotAge

Earlier, we could not find R1’s Router LSA on R4. Now that R4 participates in the backbone, we should be able to find it in the Area 0 portion of the database.

```cisco
R4# show ip ospf database
```

<p align="center">
  <img src="images/r4-backbone-lsdb.png" alt="R4’s Area 0 Router LSAs, including entries marked DNA." width="780">
  <br>
  <em>Figure 37. R4’s Area 0 Router LSAs, including entries marked DNA.</em>
</p>

R1’s Router LSA is now present, along with those of R2, R3 and R4 itself. There is also a new detail in the output: `(DNA)`, which stands for DoNotAge. When an LSA is marked this way, it does not age normally while stored in the database. This avoids unnecessary periodic refresh traffic across a demand circuit when the topology has not changed.

Does that mean R4 will ignore a change on R3? No. If R3 originates a new instance of an LSA because its topology changes, that information can still be flooded to R4. DoNotAge suppresses unnecessary refreshes, not actual topology updates.

```cisco
R4# show ip ospf database router
```

<p align="center">
  <img src="images/r4-detailed-backbone-lsa.png" alt="Detailed backbone Router LSA showing the DoNotAge indication." width="780">
  <br>
  <em>Figure 38. Detailed backbone Router LSA showing the DoNotAge indication.</em>
</p>

The detailed LSA shows the same indication in the age field. Recall the 1,800-second refresh interval from our earlier LSDB discussion. DNA is useful precisely because a periodic refresh of unchanged information would otherwise generate additional control-plane traffic.

### 7.6 Virtual-link state and Hello suppression

I also checked the virtual-link output. It looks rather similar to the OSPF interface output we examined earlier, but there are a few details specific to the logical connection.

```cisco
R4# show ip ospf virtual-links
```

<p align="center">
  <img src="images/r4-virtual-link-state.png" alt="Virtual link to R2 is up, FULL and operating with Hello suppression." width="780">
  <br>
  <em>Figure 39. Virtual link to R2 is up, FULL and operating with Hello suppression.</em>
</p>

The virtual link uses Gi0/1 on R4 to reach R2 through Area 10, and its cost is 10. Notice the line indicating that Hellos are suppressed. It does not mean R4 has stopped sending Hellos on its physical Ethernet interface.

There are two separate adjacencies using that path:

<div align="center">

| Adjacency                 | Area | Periodic Hellos                                 |
| :-----------------------: | :--: | :---------------------------------------------: |
| Physical R4–R2 adjacency  | 10   | Continue normally                               |
| Logical virtual adjacency | 0    | Suppressed in the observed demand-circuit state |

</div>

The virtual adjacency initially uses Hello packets to establish the neighbor relationship. Once it reaches FULL and suppression is negotiated, those periodic virtual-link Hellos are no longer needed in the same way. The physical Area 10 adjacency still exchanges Hellos. If the transit-area SPF calculation can no longer find the remote endpoint, the virtual link loses the reachability on which it depends.

<div align="center">

| Mechanism         | Function                                                                   |
| :---------------: | :------------------------------------------------------------------------: |
| Hello suppression | Reduces periodic neighbor-maintenance traffic across the virtual adjacency |
| DoNotAge          | Reduces periodic LSA refresh flooding across the demand circuit            |

</div>

Both mechanisms reduce unnecessary OSPF traffic, but neither prevents the exchange of changed LSAs. This made me wonder what would happen if we disconnected R2 from Area 0 without disconnecting it from Area 10.

<a id="section-8"></a>

## 8. Failure testing and virtual-link redundancy

### 8.1 Test 1 — Loss of R2's backbone-facing interface

R2 has two physical interfaces in our topology. Gi0/0 connects it to R1 in Area 0, and Gi0/1 connects it to R4 in Area 10. I shut down Gi0/0 first, leaving the transit connection intact.

```cisco
R2(config)# interface GigabitEthernet0/0
R2(config-if)# shutdown
```

<p align="center">
  <img src="images/r2-backbone-shutdown.png" alt="R2 loses its physical Area 0 adjacency to R1." width="780">
  <br>
  <em>Figure 40. R2 loses its physical Area 0 adjacency to R1.</em>
</p>

R2 loses its adjacency with R1. The physical connection to R4 is still up, however, so we need to check what happened on R4 rather than assume that the virtual link also went down.

```cisco
R4# show ip route ospf
```

<p align="center">
  <img src="images/r4-routes-backbone-failure.png" alt="R4 loses its route to R1’s loopback despite the surviving virtual link." width="780">
  <br>
  <em>Figure 41. R4 loses its route to R1’s loopback despite the surviving virtual link.</em>
</p>

R1’s loopback, 192.168.1.1, is gone from R4’s routing table. What surprised me was that the virtual link itself remained up. That makes sense if we remember what the virtual link actually connects: R4 to R2, not R4 directly to R1. R2 is still reachable through Area 10.

But R4 has another physical connection to R3, and R3 still has a connection to R1. Why did R4 not use the same inter-area route it had before we configured the virtual link?

The difference is R4’s role in the OSPF domain. It now has an active backbone adjacency through R2, even though that part of the backbone has become disconnected from R1. An ABR with active backbone connectivity uses the backbone for its ordinary inter-area calculation. It cannot simply use the Area 10 summaries as though it were still an internal router in Area 10.

My first explanation was that intra-area routes take precedence over inter-area routes. That preference is real, but it is not enough to explain this particular result: the intra-area route to R1 is no longer present at all. The surviving backbone adjacency and the rules for calculating inter-area routes are the important distinction here.

To see what happens when the virtual adjacency itself disappears, I tried shutting down the other interface instead.

### 8.2 Test 2 — Loss of R2's transit-facing interface

I restored R2’s Gi0/0 and then shut down Gi0/1. This time we are removing the connection through Area 10 that R4 uses to reach the virtual-link endpoint.

```cisco
R2(config)# interface GigabitEthernet0/0
R2(config-if)# no shutdown
R2(config-if)# interface GigabitEthernet0/1
R2(config-if)# shutdown
```

<p align="center">
  <img src="images/r2-transit-shutdown.png" alt="R2 loses both its Area 10 adjacency to R4 and the associated virtual adjacency." width="780">
  <br>
  <em>Figure 42. R2 loses both its Area 10 adjacency to R4 and the associated virtual adjacency.</em>
</p>

The virtual adjacency goes down this time. R4 no longer has the underlying intra-area path to R2 that it needs to maintain that logical backbone connection.

<p align="center">
  <img src="images/r4-inter-area-fallback.png" alt="R4 installs inter-area routes through R3 after losing the virtual adjacency." width="780">
  <br>
  <em>Figure 43. R4 installs inter-area routes through R3 after losing the virtual adjacency.</em>
</p>

The route to 192.168.1.1 comes back, but it is now `O IA` through 10.0.34.1. R4 is using R3’s inter-area advertisement rather than the backbone topology it previously learned through R2.

<p align="center">
  <img src="images/r4-fallback-ping.png" alt="R4 successfully pings R1 and traces the path through R3." width="780">
  <br>
  <em>Figure 44. R4 successfully pings R1 and traces the path through R3.</em>
</p>

The ping succeeds and the traceroute follows R3. From R4’s perspective, it looks as though the network has recovered.

But we have forgotten about R5 and R6. The whole reason we configured a virtual link was to make R4 an operational ABR for Area 20. Can those routers still reach R1?

```cisco
R5# show ip route ospf
```

<p align="center">
  <img src="images/r5-routes-after-virtual-link-loss.png" alt="R5 lacks the expected inter-area routes after R4 loses its backbone adjacency." width="780">
  <br>
  <em>Figure 45. R5 lacks the expected inter-area routes after R4 loses its backbone adjacency.</em>
</p>

Unfortunately, R5 has lost the remote routes again. It still knows about R6, but R4’s recovered inter-area path is only useful for its own reachability. It has not restored the backbone attachment required to advertise those networks into Area 20.

This is the difference between restoring connectivity on R4 and restoring connectivity for the entire area behind it. We need another logical backbone connection, not merely another next hop in R4’s routing table.

### 8.3 Test 3 — Establishing an alternative virtual link through R3

Since R3 shares Area 10 with R4 and still has a physical connection to Area 0, I configured a virtual link between those two routers as well.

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

The new virtual adjacency reached FULL. The configuration log also contains a mismatched-area message while the endpoint configuration was incomplete; the subsequent FULL state is what matters for this verification.

### 8.4 Verifying R4's route classification

First, I checked whether R4’s route to R1 had changed back from inter-area to intra-area.

```cisco
R4# show ip route ospf
```

<p align="center">
  <img src="images/r4-routes-via-second-virtual-link.png" alt="R4 again learns backbone destinations as intra-area routes through R3." width="780">
  <br>
  <em>Figure 46. R4 again learns backbone destinations as intra-area routes through R3.</em>
</p>

It has. The route is `O` again, but this time the exit interface is Gi0/0 toward R3. We have restored the logical backbone connection through a different endpoint.

### 8.5 Verifying downstream recovery on R5

Now for the more important check: R5’s routing table.

<p align="center">
  <img src="images/r5-restored-inter-area-routes.png" alt="R5 routing table after establishing the alternative virtual link." width="780">
  <br>
  <em>Figure 47. R5 routing table after establishing the alternative virtual link.</em>
</p>

The `O IA` entries have returned, including R1’s loopback. Notice that R4 sees the destination as intra-area while R5 sees it as inter-area. R5 is still in Area 20; it has not joined the backbone just because R4 has a virtual link. R4 can once again originate the summary information that R5 needs.

```cisco
R5# ping 192.168.1.1
R5# traceroute 192.168.1.1
```

<p align="center">
  <img src="images/r5-restored-connectivity.png" alt="R5 successfully reaches R1 through R4 and R3." width="780">
  <br>
  <em>Figure 48. R5 successfully reaches R1 through R4 and R3.</em>
</p>

All five echo requests succeed. The traceroute goes through R4 (10.0.45.1), R3 (10.0.34.1) and finally R1 (10.0.13.1).

### 8.6 Verifying downstream recovery on R6

R6 is the last router in the topology, so I checked it as well.

<p align="center">
  <img src="images/r6-restored-inter-area-routes.png" alt="R6 routing table after restoring backbone connectivity through R3." width="780">
  <br>
  <em>Figure 49. R6 routing table after restoring backbone connectivity through R3.</em>
</p>

R6 also has the inter-area routes. Its next hop is R5, but that does not make R5 the originator of the Type 3 LSAs. R4 originates them into Area 20, R5 floods them, and R6 calculates its own path to R4 through R5. This is the same distinction between the advertising router and the neighbor that delivers an LSA that we discussed at the beginning.

```cisco
R6# ping 192.168.1.1
R6# traceroute 192.168.1.1
```

<p align="center">
  <img src="images/r6-restored-connectivity.png" alt="R6 successfully reaches R1 through R5, R4 and R3." width="780">
  <br>
  <em>Figure 50. R6 successfully reaches R1 through R5, R4 and R3.</em>
</p>

The ping succeeds and the traceroute follows R5, R4, R3 and R1. We finally have the connectivity we were trying to establish across all three areas.

### 8.7 Failure analysis summary

<div align="center">

| Scenario                             | R4 backbone state                             | R4 route to R1 | Area 20 outcome                                 |
| :----------------------------------: | :-------------------------------------------: | :------------: | :---------------------------------------------: |
| R2 backbone interface down           | Virtual link remains up, backbone partitioned | Lost           | Not separately verified in this test            |
| R2 transit interface down            | Virtual link down                             | O IA via R3    | R5 lacks remote routes                          |
| Alternative virtual link established | Logical backbone restored through R3          | O via R3       | R5 and R6 have O IA routes and successful pings |

</div>

The second virtual link addresses the failure we encountered with R2. Both virtual links still depend on the transit area, so this experiment should not be interpreted as proof of protection against every possible failure.

<a id="section-9"></a>

## 9. Conclusion

What I found most interesting in this lab was that R4 could reach the backbone without actually being part of it. Before we configured the virtual link, R4 had inter-area routes to R1, but it could not provide the same reachability to R5 and R6. Simply connecting two non-backbone areas did not make it an operational ABR.

The virtual link changed that without changing our physical topology. R4 gained an Area 0 adjacency, learned the backbone Router LSAs, and began calculating backbone destinations as intra-area routes. It could then advertise the remote networks into Area 20.

The shutdown tests also showed why checking only the virtual-link state or only R4’s routing table is not enough. A virtual link can remain up even when its endpoint loses connectivity to the rest of the backbone. Conversely, R4 can recover its own inter-area route while the routers behind it remain disconnected. The second virtual link restored the missing backbone connection, and the tests on R5 and R6 confirmed the result.

For this lab, virtual links were a useful way to extend Area 0 through Area 10. In a production network I would prefer to maintain a contiguous physical backbone where possible, rather than make backbone connectivity depend on a non-backbone transit area. The key lesson is that the backbone must be logically contiguous, and we need to verify that connectivity from the perspective of the downstream areas as well.

## References and scope

- [RFC 2328 — OSPF Version 2](https://www.rfc-editor.org/rfc/rfc2328.html): protocol reference for LSAs, route calculation and virtual links.
- [RFC 3509 — Alternative Implementations of OSPF Area Border Routers](https://www.rfc-editor.org/rfc/rfc3509.html): ABR behavior referenced in the original lab notes.
- [RFC 1793 — Extending OSPF to Support Demand Circuits](https://www.rfc-editor.org/rfc/rfc1793.html): background reference for demand-circuit behavior.

The configurations and screenshots come from my original EVE-NG lab. The complete Area 20 configuration was not recorded, and the final sentence in the original notes saying that the virtual links had not been implemented is superseded by the configuration and verification shown in the preceding pages. No additional lab tests were performed for this write-up.

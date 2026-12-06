# Topology and addressing

<div align="center">
  <img src="/networking/GNS3 Projects/project02/topology/EVE-NG-Topology.png"
       alt="OSPF Topology"
       width="950">
</div>

For now I am keeping everything in Area 0. All five Ethernet links use the OSPF point-to-point network type. The costs are manually configured in both directions so I can calculate the expected paths and compare them with the routing table.

## Transit addressing

| Subnet       | Endpoint A           | Endpoint B           | Cost each direction |
|--------------|----------------------|----------------------|--------------------:|
| 10.0.0.0/30  | R1 Gi0/0 — 10.0.0.1  | R2 Gi0/0 — 10.0.0.2  |                  10 |
| 10.0.0.4/30  | R2 Gi0/1 — 10.0.0.5  | R3 Gi0/0 — 10.0.0.6  |                  10 |
| 10.0.0.8/30  | R2 Gi0/2 — 10.0.0.9  | R4 Gi0/1 — 10.0.0.10 |                  20 |
| 10.0.0.12/30 | R1 Gi0/1 — 10.0.0.13 | R4 Gi0/2 — 10.0.0.14 |                  30 |
| 10.0.0.16/30 | R3 Gi0/1 — 10.0.0.17 | R4 Gi0/0 — 10.0.0.18 |                  10 |

## Router identity and test prefixes

| Router | Router ID | Lo0             | Lo1             |
|--------|-----------|-----------------|-----------------|
| R1     | 1.1.1.1   | 192.168.10.1/24 | 192.168.20.1/24 |
| R2     | 2.2.2.2   | 192.168.30.1/24 | 192.168.40.1/24 |
| R3     | 3.3.3.3   | 192.168.70.1/24 | 192.168.80.1/24 |
| R4     | 4.4.4.4   | 192.168.50.1/24 | 192.168.60.1/24 |

All loopbacks are configured /24 but advertised as /32 at cost 1, as confirmed by remote routing tables. Router IDs are protocol identifiers, not necessarily reachable addresses.

## Why these costs?

The direct R1–R4 link costs 30, the same as going through R2 (10 + 20) or through R2 and R3 (10 + 10 + 10). That gives me an ECMP test without changing the physical topology. Removing R2 leaves R1 connected to R3 through R4. See [route selection](03-Control-and-Forwarding-Plane.md) for the actual next hops.

# Route selection and forwarding

## Reading the database

The final `show ip ospf database` output contains four Router LSAs on every router. R1 and R3 each have six link descriptions; R2 and R4 have eight. I initially had to distinguish a link description from an actual interface: a numbered FULL point-to-point interface contributes a router link and a subnet stub, while a loopback contributes one stub.

## Predicting ECMP

For R1 to 192.168.50.1, the possible shortest paths are:

| Path | Cost including loopback |
|---|---:|
| R1–R4 | 30 + 1 = 31 |
| R1–R2–R4 | 10 + 20 + 1 = 31 |
| R1–R2–R3–R4 | 10 + 10 + 10 + 1 = 31 |

The last two share the same first hop. R1 therefore installs two next hops, not three. The reverse direction has three distinct first hops. Here is the actual excerpt from [R4](../verification/R4_Verification.txt):

```text
O        192.168.10.1 [110/31] via 10.0.0.17, 00:37:44, GigabitEthernet0/0
                      [110/31] via 10.0.0.13, 08:13:06, GigabitEthernet0/2
                      [110/31] via 10.0.0.9, 00:37:44, GigabitEthernet0/1
```

## CEF check

In an earlier test I used `show ip cef exact-route` on R2 with the same destination (192.168.50.1) and two different sources. The recorded results were:

| Source | Next hop | Interface |
|---|---|---|
| 192.168.30.1 | 10.0.0.6 | Gi0/1 |
| 192.168.40.1 | 10.0.0.10 | Gi0/2 |

This helped separate the routing table from the forwarding decision. Both flows use the same destination prefix but can hash to different next hops. I did not measure traffic distribution. These are earlier lab observations, not part of the final CLI snapshot.

## Does the asterisk mean that OSPF prefers that next hop?

This was something I questioned when looking at R2's equal-cost routes. One next hop had an asterisk in the detailed route output, so I initially thought it might be preferred because of the local interface cost. But the total OSPF metric was 21 for both paths.

```cisco
show ip cef exact-route 192.168.30.1 192.168.50.1
show ip cef exact-route 192.168.40.1 192.168.50.1
```

The second query selected R4 even though the marker was on the path through R3. That was enough to rule out my initial interpretation. The marker isn't a reliable way to predict the CEF next hop. I also tested process switching on R1 with CEF and interface route caching disabled and observed the marker alternate after individual pings. I didn't establish whether the marker denotes the next or last process-switched path. CEF was enabled again for the final configuration.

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

The second query selected R4 even though the marker was on the path through R3. That was enough to rule out my initial interpretation. The marker isn't a reliable way to predict the CEF next hop.

### Testing process switching and per-packet load balancing

I also tested the behavior of the asterisk on R1 using the destination 192.168.70.1, which had two equal-cost next hops.

| Next hop | Interface | OSPF metric |
|---|---|---:|
| 10.0.0.2 (R2) | Gi0/0 | 21 |
| 10.0.0.14 (R4) | Gi0/1 | 21 |

The purpose of this experiment was to observe how legacy process switching distributes packets across equal-cost paths.

The original lab procedure specified the following commands:

```cisco
configure terminal
no ip cef

interface GigabitEthernet0/0
 no ip route-cache
exit

interface GigabitEthernet0/1
 no ip route-cache
end
```

The commands have different purposes:

- `no ip cef` disables Cisco Express Forwarding globally.
- `no ip route-cache` disables legacy fast switching on the specified interface.

Disabling both forwarding mechanisms allows the router to fall back to process switching on supported IOS platforms.

Traditional process switching uses per-packet Round Robin load balancing, unlike the default hash-based load balancing used by CEF.

Neither command disables OSPF or removes the equal-cost next hops from the routing table. Only the forwarding mechanism changes.

### Generating individual packets

The following commands were used in the lab procedure to observe the asterisk after individual ICMP Echo Requests:

```cisco
show ip route 192.168.70.1

ping 192.168.70.1 source 192.168.10.1 repeat 1

show ip route 192.168.70.1

ping 192.168.70.1 source 192.168.10.1 repeat 1

show ip route 192.168.70.1
```

Sending one packet at a time makes it easier to observe the rotation of the asterisk. Sending an even number of packets could cause the pointer to return to its original position.

The expected per-packet Round Robin behavior is:

| Packet | Expected next hop |
|---|---|
| 1 | R2 |
| 2 | R4 |
| 3 | R2 |
| 4 | R4 |

This is an illustrative sequence assuming R2 is selected first and no other traffic affects the rotation.

### Observation

I observed the marker alternate after individual pings. I didn't establish whether the marker denotes the next or last process-switched path.

The original configuration execution log and packet captures were not retained in this section, so the commands above represent the original lab procedure rather than a verified execution transcript.

### Restoring CEF

```cisco
configure terminal
ip cef
end
```

Any modified interface-level route-cache settings should also be restored according to the original configuration.

CEF was enabled again for the final configuration.

### What this experiment demonstrates

OSPF ECMP determines which equal-cost paths are eligible for installation in the routing table.

CEF uses the routing information to populate its Forwarding Information Base (FIB). Its default hash-based load-balancing mechanism uses packet header information, such as the source and destination IP addresses, to select an available next hop.

Traditional process switching, on the other hand, can distribute successive packets across equal-cost next hops using Round Robin.

The distinction is that ECMP provides multiple equal-cost paths, while the forwarding mechanism determines how packets are distributed across those paths.

Disabling CEF and fast switching was performed for an isolated EVE-NG lab experiment. This is not recommended in production because process switching can significantly increase CPU utilization.

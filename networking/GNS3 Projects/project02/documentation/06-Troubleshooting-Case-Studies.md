# Troubleshooting notes

## 1. R1 and R2 are no longer neighbors (actual lab)

The interfaces were up/up, but R2 was missing from R1's neighbor table. R1 could still reach R3 through R4, with metric 41 instead of 21. So I checked the OSPF interface parameters on both sides.

| Parameter | R1 Gi0/0 | R2 Gi0/0 |
|---|---:|---:|
| Hello | 10 | 5 |
| Dead | 40 | 20 |
| Wait | 40 | 20 |
| Retransmit | 5 | 5 |

R2 had `ip ospf hello-interval 5`. Changing the Hello interval on this IOS instance also changed the Dead interval. The Hellos no longer matched.

```cisco
R2(config)#interface GigabitEthernet0/0
R2(config-if)#no ip ospf hello-interval 5
```

After removing the override, the timers returned to 10/40. R1 showed R2 and R4 as FULL again. The route to 192.168.70.1 was back to metric 21 via 10.0.0.2 and CEF showed the same next hop. I didn't record a final ping for this test.

[Wireshark capture](../packet-captures/R1-R2-Hello-timer-mismatch.pcapng)

## 2. One loopback is missing (simulation)

All five adjacencies were FULL. R1 could reach 192.168.80.1 but not 192.168.70.1. Both belong to R3, so I wouldn't start by resetting the adjacency. R3 is still reachable through OSPF.

The supplied Router LSA for R3 had five descriptions instead of six. The missing description was 192.168.70.1. Lo0 was up/up with the correct IP, but the network statement for that interface was missing.

```cisco
show ip ospf database router 3.3.3.3
show ip ospf interface brief
show ip protocols
```

The proposed fix on R3 was:

```cisco
router ospf 10
 network 192.168.70.0 0.0.0.255 area 0
```

I would expect the Router LSA to go back to six descriptions and R1 to learn the /32 at metric 21. The network statement selects the interface; it doesn't tell OSPF to advertise a /24.

## 3. Why is R1 only using R4? (simulation)

R2's Gi0/1 cost toward R3 was changed from 10 to 50. The reverse cost was still 10. The supplied traceroute from R1 used R4, but the routing output also showed only one next hop.

What didn't make sense to me was that R2 itself could reach R3 through R4 with a metric of 31. If R1 adds its cost of 10 to reach R2, that gives 41. Isn't that the same cost as going directly through R4?

```text
R1 -> R2 -> R3       10 + 50 + 1      = 61
R1 -> R2 -> R4 -> R3 10 + 20 + 10 + 1 = 41
R1 -> R4 -> R3       30 + 10 + 1      = 41
```

There should be two next hops: 10.0.0.2 and 10.0.0.14. The original simulated routing output was incorrect. A traceroute using R4 alone is possible because of CEF, but that doesn't explain the missing RIB entry.

Since the original cost was documented, I would restore it rather than change other interfaces to force a particular path.

```cisco
interface GigabitEthernet0/1
 ip ospf cost 10
```

This is on R2. R1 should return to metric 21 via R2. The reverse path from R3 to R1 already had metric 21; there is no reason to change it.

## 4. Two separate problems (simulation)

R1 could ping R2's directly connected address but R2 wasn't in the OSPF neighbor table. R1 also had no route to 192.168.70.1, while 192.168.80.1 was still reachable.

| R1 destination | Normal metric | Fault metric |
|---|---:|---:|
| 192.168.30.1 | 11 | 51 |
| 192.168.50.1 | 31 | 31 |
| 192.168.70.1 | 21 | Missing |
| 192.168.80.1 | 21 | 41 |

I checked R4 as well. It was also missing 192.168.70.1, but still had 192.168.80.1 at metric 11. That tells me the missing prefix isn't just an issue with R1 losing its adjacency to R2.

The supplied R2 configuration had `passive-interface GigabitEthernet0/0`. The interface could still carry IP traffic but wouldn't form an OSPF adjacency. On R3, Lo0 was up/up but wasn't listed as an OSPF interface. The network statement was:

```cisco
network 192.168.70.0 0.0.0.0 area 0
```

It matches .0 exactly, but the actual IP is .1. These are two independent faults.

Proposed changes:

```cisco
! R2
router ospf 10
 no passive-interface GigabitEthernet0/0
! R3
router ospf 10
 no network 192.168.70.0 0.0.0.0 area 0
 network 192.168.70.0 0.0.0.255 area 0
```

### Why didn't R4's link count change?

This was another part I needed to understand. R4 had lost a route to R3's loopback, so why did its Router LSA still have eight descriptions?

| Originating router | Normal | With faults |
|---|---:|---:|
| R1 | 6 | 5 |
| R2 | 8 | 7 |
| R3 | 6 | 5 |
| R4 | 8 | 8 |

R4 has three numbered point-to-point interfaces with FULL neighbors. Each contributes two descriptions, and the two loopbacks contribute one each. That's eight. None of those local links changed. R4 receives R3's updated LSA and loses the route after SPF, but its own Router LSA doesn't need to change.

R1 and R2 each lose one router-link description while retaining their subnet stub. R3 loses one loopback stub. The count alone doesn't tell me which kind of link was removed, so I need to look at the actual Router LSA body.

The last three cases were simulated using supplied outputs. The proposed fixes and expected results were not executed as separate EVE-NG tests.

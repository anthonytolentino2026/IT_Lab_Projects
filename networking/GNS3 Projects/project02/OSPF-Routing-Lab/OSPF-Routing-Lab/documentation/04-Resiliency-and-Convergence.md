# Failure tests

These results are from my earlier lab notes. The final healthy-state outputs are saved separately.

## Shutting R1 Gi0/0

I shut down the R1 side of the R1–R2 link. The interesting part was that R2's interface stayed up/up in EVE-NG. The two routers reported different reasons for losing the adjacency:

| Router | Log time | Reason |
|---|---|---|
| R1 | 07:59:22.289 | Interface down or detached |
| R2 | 08:00:00.997 | Dead timer expired |

R1's Router LSA went from six to four descriptions; R2's went from eight to seven because its subnet stub remained. R1's route to 192.168.70.1 changed from metric 21 via 10.0.0.2 to metric 41 via 10.0.0.14. A post-convergence ping succeeded 5/5. After `no shutdown`, the original route returned.

### Why am I learning the subnet of the interface I just shut down?

After shutting Gi0/0, R1 no longer had 10.0.0.0/30 as a connected route. But it appeared again as an OSPF route:

```text
O 10.0.0.0/30 [110/60] via 10.0.0.14, Gi0/1
```

R2 was still advertising the subnet because its own interface was up. R1 could reach R2 through R4 at a cost of 50, then add the subnet cost of 10. That explains the metric of 60. It doesn't mean that R1's disabled interface address is reachable. I didn't test those individual host addresses.

## Stopping R2

I stopped the entire R2 node. R1, R3 and R4 retained up/up interfaces toward R2, then lost their adjacencies as the dead timers expired. Their Router LSA counts changed to 5, 5 and 7 respectively.

R2's old LSA was still present (sequence 0x80000008, checksum 0x21B3). IOS marked it `Adv Router is not-reachable in topology Base with MTID 0`. At this point the question is: why is the LSA still there if R2 is already unreachable? R2 cannot originate a new LSA to tell the other routers that it has gone down. But R1, R3 and R4 can update their own LSAs. When SPF examines R2’s old links, the corresponding reverse links are missing. There is no valid path to R2, so its prefixes are removed without waiting for its LSA to expire.

| R1 destination | Before | After R2 stopped | Ping after convergence |
|---|---|---|---|
| 192.168.30.1 | 11 via 10.0.0.2 | No route | 0/5 |
| 192.168.70.1 | 21 via 10.0.0.2 | 41 via 10.0.0.14 | 5/5 |

Traceroute to R3 used 10.0.0.14 then 10.0.0.17. The [failure captures](../packet-captures/) show updates on the surviving links.

## Restarting R2

R2 was offline for over an hour. By the time I restarted it, its old LSA was absent from the surviving databases. The new instance eventually reached sequence 0x80000003, lower than the old instance but accepted because that old instance was gone. I did not capture the actual expiration event or observe LSA fight-back.

R1 returned to metric 11 for R2 and 21 for R3, both via 10.0.0.2. Both sourced pings succeeded 5/5. See the [recovery frames](05-Protocol-Packet-Analysis.md).

I only tested reachability after reconvergence. The log timestamps are not a measurement of outage duration, and the router clocks were not independently synchronized.

# Configuration

The saved configuration copies (with stock banners omitted) are available for [R1](../configurations/R1_Config.txt), [R2](../configurations/R2_Config.txt), [R3](../configurations/R3_Config.txt) and [R4](../configurations/R4_Config.txt). Here is the relevant part of R1's configuration.

``` cisco
hostname R1
ip cef
interface Loopback0
 ip address 192.168.10.1 255.255.255.0
interface Loopback1
 ip address 192.168.20.1 255.255.255.0
interface GigabitEthernet0/0
 ip address 10.0.0.1 255.255.255.252
 ip ospf network point-to-point
 ip ospf cost 10
interface GigabitEthernet0/1
 ip address 10.0.0.13 255.255.255.252
 ip ospf network point-to-point
 ip ospf cost 30
router ospf 10
 router-id 1.1.1.1
 log-adjacency-changes detail
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.0.12 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
```

I used process 10 on all four routers and set the Router IDs explicitly. The network statements match interface addresses; they do not set the advertised prefix length. All loopbacks are configured /24 but appear as /32 in the remote routing tables.

To rebuild the lab, use the addressing table and enable the used physical interfaces with `no shutdown`. Check directly connected reachability before enabling OSPF. The original pre-OSPF console transcripts were not saved in this repository.

R1 has detailed adjacency logging enabled. I used that output during the failure tests. Unused interfaces are shut down and IPv4 CEF is enabled on all routers.

The final checks are in [07 — Final checks](07-Final-Acceptance-Report.md). Configuration copies omit the stock IOSv banners; the original uploads are unchanged. Check Cisco licensing terms before publishing them.

## What I check before moving on

```text
show ip interface brief
show ip ospf interface brief
show ip ospf neighbor
show ip ospf database
show ip route ospf
```

I expect two neighbors on R1, three on R2, two on R3 and three on R4. That is five adjacencies, not ten separate links. Once they are FULL, I still need to check the database and the actual prefixes. A FULL neighbor doesn't tell me whether a particular loopback was enabled for OSPF.

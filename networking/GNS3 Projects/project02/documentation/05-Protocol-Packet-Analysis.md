# Wireshark notes — R2 restart

I captured the R1–R2 link while R2 restarted and the R1–R4 link to see how the new LSAs spread across an already established adjacency.

- [Capture A: R1–R2](../packet-captures/Stage07_A_R1-R2_Recovery.pcapng)
- [Capture B: R1–R4](../packet-captures/Stage07_B_R1-R4_Recovery.pcapng)

Open either capture with the display filter `ospf`. The frame references below come from the earlier lab analysis.

## Hello packets

In A18, R2 sends a Hello with an empty neighbor list. A19 is a unicast Hello from R1 listing R2. In A49, R2 lists R1. I can see bidirectional discovery from the neighbor fields rather than just relying on the CLI state. Both sides use Hello 10 and Dead 40, and DR/BDR are zero. A49 isn't necessarily the first Hello to establish bidirectional communication.

## Database exchange on R1–R2

| Frame (A) | What to inspect |
|---|---|
| 18 | R2 Hello, empty neighbor list |
| 19 | R1 Hello listing R2 |
| 31 | R1 DBD containing three LSA headers |
| 33 | R2 DBD containing its own LSA header |
| 34 | R1 requests R2's LSA |
| 36 | R2 sends its LSA in an LSU |
| 37–38 | R2 requests LSAs; R1 responds |
| 50 | R2 advertises its updated topology |

R2 has the higher Router ID, so it becomes master for the DBD exchange. The DBD sequence is separate from the sequence number of an LSA. What I wanted to follow here was the difference between the summary and the actual LSA. R1 already has the three surviving routers’ LSAs. R2 has its own. The DBD headers tell each router what information it needs; the LSR identifies the requested LSA, and the LSU carries the complete information.

## Comparing two versions of R2's Router LSA

| Field | A36 | A50 |
|---|---|---|
| Sequence | 0x80000002 | 0x80000003 |
| Length | 84 | 120 |
| Link descriptions | 5 | 8 |

In frame 36 the five descriptions are subnet and loopback stubs. Frame 50 adds three point-to-point router links. The extra 36 bytes correspond to three 12-byte link descriptions. The first LSA has five stub descriptions, including the three transit subnets. Why are those subnets there even though the router links are missing? The interfaces are already up, but the adjacencies are not yet FULL. The later LSA adds the three router links. The subnet descriptions were already present.

## Following the same LSA to R4

A36 carries R2's LSA with checksum 0xAAD0 and age 1. In B22, R1 sends the same sequence and checksum to R4 with age 2. The packet sender is R1 but the advertising router is still R2. B26 contains an acknowledgment for that instance.

The age increase is consistent with interface transmission delay; it is not a measurement of elapsed wall-clock time. The original captures are included for checking these observations. The frame bodies were not independently decoded again during this rewrite.

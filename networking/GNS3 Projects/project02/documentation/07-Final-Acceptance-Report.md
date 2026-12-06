# Final checks

After the exercises I saved `show ip interface brief`, `show ip ospf neighbor`, `show ip ospf interface brief`, `show ip ospf database` and `show ip route ospf` on all four routers. All ten used transit interfaces and eight loopbacks were up/up. Neighbor counts were 2/3/2/3, all FULL. The saved configs match the addressing and cost plan; I found no remaining timer overrides, passive transit interfaces or incorrect wildcards.

## LSDB baseline

| RID | Sequence | Checksum | Link descriptions |
|---|---|---|---:|
| 1.1.1.1 | 0x8000001C | 0x2AFF | 6 |
| 2.2.2.2 | 0x80000012 | 0x0DBD | 8 |
| 3.3.3.3 | 0x80000013 | 0xCCF4 | 6 |
| 4.4.4.4 | 0x80000014 | 0xA598 | 8 |

Ages vary between collection times. The ages differ, but the sequence numbers, checksums and link counts match across all four routers. That is what I was looking for when comparing their databases.

## Comparing the final routes with my cost calculations

| Source | R1 | R2 | R3 | R4 |
|---|---:|---:|---:|---:|
| R1 | Local | 11 | 21 | 31 |
| R2 | 11 | Local | 11 | 21 |
| R3 | 21 | 11 | Local | 11 |
| R4 | 31 | 21 | 11 | Local |

Metrics apply to both destination loopbacks. R1→R4 next hops .2/.14; R2→R4 .6/.10; R4→R1 .17/.13/.9; R4→R2 .17/.9 (all in 10.0.0.0/24 address range). All remote loopbacks appear as /32 routes.

## Evidence index

| Router | Configuration | Verification |
|---|---|---|
| R1 | [Config](../configurations/R1_Config.txt) | [CLI](../verification/R1_Verification.txt) |
| R2 | [Config](../configurations/R2_Config.txt) | [CLI](../verification/R2_Verification.txt) |
| R3 | [Config](../configurations/R3_Config.txt) | [CLI](../verification/R3_Verification.txt) |
| R4 | [Config](../configurations/R4_Config.txt) | [CLI](../verification/R4_Verification.txt) |

The final outputs confirm the control plane and installed routes. I did not repeat CEF or ping tests for this snapshot, or verify startup-config persistence. Earlier forwarding results are in the failure notes. No production acceptance or security testing was performed.

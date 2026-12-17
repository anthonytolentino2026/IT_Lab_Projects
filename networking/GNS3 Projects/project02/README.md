# OSPF lab — EVE-NG

I'm studying for CCNP Enterprise and working through OSPF using four Cisco IOSv routers. For this lab I wanted to go beyond checking whether the neighbors are FULL and whether a ping works. I wanted to understand why a particular route is installed, and what actually changes in the database when a router goes down.

<div align="center">
  <img src="topology/EVE-NG-Topology.png"
       alt="OSPF Topology"
       width="950">
</div>

## A few things I investigated

One of the more interesting results was when I stopped R2. Its Router LSA was still in the database, but its loopbacks were already gone from R1's routing table. So the presence of an LSA alone isn't enough to say that the router is reachable. I checked the surviving routers' link descriptions to understand why SPF was no longer using R2.

I also looked at ECMP. R1 has three equal-cost paths to R4 but only two distinct next hops. In the opposite direction R4 actually installs three next hops. I used CEF exact-route to check how the forwarding decision changes with the source address.

During a simulated troubleshooting exercise I found an inconsistency in the supplied routing output: it showed only one next hop even though my cost calculation gave two equal-cost paths. I've included the calculation in the troubleshooting notes.

## Lab notes

- [Topology and addressing](documentation/01-Network-Design.md)
- [Configuration and initial checks](documentation/02-Implementation.md)
- [SPF, ECMP and CEF](documentation/03-Control-and-Forwarding-Plane.md)
- [What happens when a link or router goes down?](documentation/04-Resiliency-and-Convergence.md)
- [Following OSPF packets in Wireshark](documentation/05-Protocol-Packet-Analysis.md)
- [Troubleshooting](documentation/06-Troubleshooting-Case-Studies.md)
- [Final router checks](documentation/07-Final-Acceptance-Report.md)

The [router configs](configurations/), [CLI outputs](verification/) and [packet captures](packet-captures/) are included. The failure and recovery tests and timer mismatch were performed in EVE-NG. The other three troubleshooting cases were simulations using supplied command outputs. Earlier observations are recorded in the notes; I didn't run continuous probes to measure exact convergence time.

# Module 06 — Network Layer: Control Plane

## Module Goal

By the end of this module, you will understand **how a router's forwarding table (Module 05) actually gets built and kept up to date** — the algorithms that compute paths across a network, the real protocols that run those algorithms at Internet scale, and the centralized alternative (SDN) that some modern networks use instead of fully distributed computation. This module answers the question Module 05 deliberately left open.

## Topics Covered in This Module

1. **[Routing Algorithms: Link-State vs. Distance-Vector](01-routing-algorithms-link-state-vs-distance-vector.md)** — The two classic families of algorithm for computing shortest/best paths across a network, and a specific, famous failure mode of one of them.
2. **[Intra-AS Routing: OSPF](02-intra-as-routing-ospf.md)** — Routing *within* a single organization's network, using autonomous systems and a real link-state protocol as the worked example.
3. **[Inter-AS Routing: BGP](03-inter-as-routing-bgp.md)** — Routing *between* independently-operated networks — a genuinely different problem from Topic 2, requiring a genuinely different kind of protocol.
4. **[ICMP and Network Management](04-icmp-and-network-management.md)** — The network layer's own messaging protocol, and exactly how tools like `ping` and `traceroute` (previewed all the way back in Module 01) actually work.
5. **[The SDN Control Plane](05-the-sdn-control-plane.md)** — The centralized-controller model previewed in Module 05's final topic, covered fully: how it differs from traditional distributed routing, and what it trades away.
6. **[Module Summary](06-module-summary.md)** — Consolidated recap.

## Prerequisites

- Module 05 in full — especially [Network Layer Overview: Forwarding vs. Routing](../05-network-layer-data-plane/01-network-layer-overview-forwarding-vs-routing.md) and [Generalized Forwarding and the SDN Data Plane](../05-network-layer-data-plane/06-generalized-forwarding-and-sdn-data-plane.md).
- Module 01: [What Is a Network? What Is the Internet?](../01-foundations-of-networking/01-what-is-the-internet.md) — you need the "no central authority, many independent ISPs" picture for Topic 3 (BGP) to make sense.

## How to Study This Module

Topic 1 is foundational theory shared by Topics 2–3; don't skip its distance-vector "count-to-infinity" discussion, since it directly explains *why* the Internet needs two structurally different routing protocols rather than one. Topics 2 and 3 are best read back to back and compared directly — they solve genuinely different problems (routing within one organization vs. between many independent ones) using genuinely different approaches, and the contrast is the whole point. Topic 4 is a shorter, practical topic that finally explains tools you've been told about since Module 01. Topic 5 closes the loop opened at the end of Module 05.

# Module 05 — Network Layer: Data Plane

## Module Goal

By the end of this module, you will understand **how a single packet is actually forwarded, hop by hop, from a source host to a destination host anywhere on the Internet** — what a router physically does to each packet, how IP addressing works well enough to make routing decisions possible at all, and how the world has coped with IPv4's address space running out decades before anyone expected it to. This module (the **data plane**) deliberately covers only the *per-packet, fast-path* mechanics; Module 06 (the **control plane**) covers the separate question of how the forwarding tables routers use even get built in the first place.

## Topics Covered in This Module

1. **[Network Layer Overview: Forwarding vs. Routing](01-network-layer-overview-forwarding-vs-routing.md)** — The critical distinction between the data plane (fast, per-packet forwarding) and the control plane (slower, network-wide route computation) that this module and Module 06 are each entirely organized around.
2. **[Router Architecture and Packet Forwarding](02-router-architecture-and-packet-forwarding.md)** — What's physically inside a router: input ports, a switching fabric, output ports, and exactly where Module 01's queuing delay actually happens.
3. **[IPv4 Addressing and the IP Datagram](03-ipv4-addressing-and-the-ip-datagram.md)** — The structure of an IPv4 address, subnetting and CIDR notation, and the fields of an IP datagram's header.
4. **[NAT: Network Address Translation](04-nat-network-address-translation.md)** — Why NAT exists (address exhaustion), how it works mechanically, and what it costs.
5. **[IPv6](05-ipv6.md)** — Why a new version of IP was needed, what changed in its header design, and how the world is (slowly) transitioning to it.
6. **[Generalized Forwarding and the SDN Data Plane](06-generalized-forwarding-and-sdn-data-plane.md)** — A more flexible, modern way to think about forwarding — matching on more than just a destination address — and how this sets up Module 06's SDN control plane discussion.
7. **[Module Summary](07-module-summary.md)** — Consolidated recap.

## Prerequisites

- Module 01 in full, especially [The Network Core](../01-foundations-of-networking/03-the-network-core-packet-vs-circuit-switching.md) and [Delay, Loss, and Throughput](../01-foundations-of-networking/04-delay-loss-and-throughput.md).
- Module 03 in full — you need the transport-layer/network-layer boundary (Module 03, Topic 1) clearly established.

## How to Study This Module

Topic 1's forwarding/routing distinction is the organizing idea for both this module and Module 06 — get it clear before anything else. Topics 2–3 build the physical and addressing picture; Topic 4 (NAT) and Topic 5 (IPv6) are both, in different ways, direct consequences of the same underlying problem (IPv4 address exhaustion) — read them back to back and compare their trade-offs directly. Topic 6 is more forward-looking and connects directly to Module 06's final topic (the SDN control plane) — it's fine if it feels more abstract on a first read; it will click fully once you've read Module 06.

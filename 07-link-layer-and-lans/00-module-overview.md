# Module 07 — Link Layer & LANs

## Module Goal

By the end of this module, you will understand **how data actually crosses a single physical or wireless hop** — the lowest layer this course covers in depth before Module 08's wireless-specific detail. You'll learn how errors are detected on a single link, how multiple devices share one physical medium without constant collision, how Ethernet and switches actually move data within a local network, and how a device discovers the physical address behind an IP address it already knows.

## Topics Covered in This Module

1. **[Link Layer Services and Error Detection](01-link-layer-services-and-error-detection.md)** — What the link layer provides that the network layer above it doesn't, framing, and how errors are detected on a single hop.
2. **[Multiple Access Protocols](02-multiple-access-protocols.md)** — How multiple devices sharing one physical medium (a wire, a radio channel) avoid constantly talking over each other.
3. **[Ethernet](03-ethernet.md)** — The dominant wired LAN technology's frame format and its evolution from a shared to a switched medium.
4. **[Switches and ARP](04-switches-and-arp.md)** — How a link-layer switch learns and forwards, how it differs from a router (a distinction flagged all the way back in Module 01), and how ARP bridges IP addresses to link-layer addresses.
5. **[VLANs and Data Center Networking](05-vlans-and-data-center-networking.md)** — How one physical network can be logically split into multiple isolated networks, and a brief look at data center network design.
6. **[Module Summary](06-module-summary.md)** — Consolidated recap.

## Prerequisites

- Module 05 in full — you need IP addressing and the router/forwarding vocabulary already established.
- Module 01, Topic 1: [What Is a Network? What Is the Internet?](../01-foundations-of-networking/01-what-is-the-internet.md) — the router-vs-switch distinction was first flagged there.

## How to Study This Module

Topic 1 sets up vocabulary (framing, error detection) shared by everything after it. Topic 2 is a genuinely distinct, self-contained problem (channel sharing) worth understanding on its own terms before Topic 3 shows Ethernet as one concrete, historically important answer to it. Topic 4 is where this module's payoff arrives: finally resolving the router-vs-switch question from Module 01, and explaining ARP, the small but essential glue connecting Module 05's network layer to this module's link layer. Topic 5 is more applied/practical, useful context for real network design you're likely to encounter professionally.

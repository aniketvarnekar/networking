# Module 08 — Wireless & Mobile Networks

## Module Goal

By the end of this module, you will understand **why wireless links behave so differently from the wired links Module 07 assumed**, how Wi-Fi and cellular networks are actually structured, and how a network manages the genuinely new problem wired networks never had to solve: keeping track of a device that is physically moving from one point of attachment to another while communication continues.

## Topics Covered in This Module

1. **[Wireless Link Characteristics](01-wireless-link-characteristics.md)** — Why radio links are fundamentally harder to work with than wires: attenuation, interference, multipath propagation, and the hidden terminal problem flagged back in Module 07.
2. **[Wi-Fi (802.11)](02-wifi-802-11.md)** — Wi-Fi's architecture (access points, association) and CSMA/CA, its collision-*avoidance* answer to Module 07's collision-*detection* approach.
3. **[Cellular Networks: 4G and 5G](03-cellular-networks-4g-and-5g.md)** — The basic architecture of a cellular network and what's changed across generations.
4. **[Mobility Management](04-mobility-management.md)** — The genuinely new problem of a device moving between points of attachment mid-communication, and the general approaches used to solve it.
5. **[Module Summary](05-module-summary.md)** — Consolidated recap.

## Prerequisites

- Module 07 in full, especially [Multiple Access Protocols](../07-link-layer-and-lans/02-multiple-access-protocols.md) — Topic 2 of this module directly continues that discussion.
- Module 05, Topic 3: [IPv4 Addressing and the IP Datagram](../05-network-layer-data-plane/03-ipv4-addressing-and-the-ip-datagram.md) — needed for Topic 4's mobility discussion.

## How to Study This Module

Topic 1 explains *why* everything after it is necessary — read it first, and specifically connect it back to Module 07 Topic 2's brief mention of why CSMA/CD doesn't translate directly to wireless. Topics 2–3 are the two dominant real-world wireless technologies, worth comparing directly (short-range/unlicensed spectrum vs. wide-area/licensed spectrum). Topic 4 is conceptually the most novel material in this module — nothing in Modules 01–07 required handling a device that physically relocates mid-conversation, and it's worth taking slowly.

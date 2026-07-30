# Module 07 Summary

## Topic Coverage Verification

Every topic promised in the [Module Overview](00-module-overview.md) has been covered:

- [x] **Link Layer Services and Error Detection** — framing, and CRC-style error detection at a single hop
- [x] **Multiple Access Protocols** — channel partitioning, random access, taking turns, and CSMA/CD's collision detection
- [x] **Ethernet** — MAC addressing, the Ethernet frame, and the evolution from shared to switched medium
- [x] **Switches and ARP** — self-learning switches, the switch-vs-router distinction (finally resolved from Module 01), and ARP's IP-to-MAC resolution
- [x] **VLANs and Data Center Networking** — logical network isolation on shared hardware, and data center networks' distinct east-west-traffic-driven design priorities

## Practical Connections

- **Configuring guest Wi-Fi isolation on a home or office router** is a direct, practical instance of Topic 5's VLAN concept, even in consumer-grade equipment.
- **"Why can two devices ping each other by IP but nothing seems to actually connect"** is very often an ARP resolution problem (Topic 4) — now a specific, diagnosable hypothesis rather than a vague mystery.
- **Every professional network diagram** you'll encounter distinguishing switches from routers is now something you can explain precisely — layer, addressing scheme, and table-population mechanism, not just "one seems bigger than the other."
- **Data center architecture discussions** (Topic 5) you'll encounter in cloud/backend engineering contexts now have a conceptual home — east-west traffic and multi-path topologies aren't arbitrary jargon, but direct engineering responses to a specific traffic pattern.

## Frequently Confused Concepts (Recap)

| Confused pair | The distinction |
|---|---|
| MAC address vs. IP address | MAC: hardware-assigned, flat, single-hop scope; IP: hierarchically assigned, globally routable (Module 05) |
| Switch vs. router | Switch: MAC-based, self-learning, single local network; Router: IP-based, routing-algorithm-driven (Module 06), connects separate networks |
| Error detection vs. error correction | Link-layer CRC detects corruption and typically discards the frame — it doesn't identify or fix the specific corrupted bits |
| CSMA/CD vs. taking-turns protocols | CSMA/CD allows free transmission with collision detection/recovery; taking-turns protocols avoid collisions entirely via coordinated, rotating access |
| VLAN isolation vs. simple traffic labeling | VLANs provide structural, enforced isolation at the link layer — not merely an organizational or cosmetic label |

## What's Next

Modules 05–07 completed this course's coverage of wired, physically-connected networking — from the network layer's global addressing and routing down to a single Ethernet hop. But an enormous and growing share of real-world networking happens over radio instead of wires — phones, laptops, and countless devices that are never physically plugged into anything. **Module 08 — Wireless & Mobile Networks** picks up exactly where Topic 2's CSMA/CD-to-wireless flag left off: why wireless links behave so differently from wired ones, how Wi-Fi and cellular networks actually work, and how a network keeps track of a device that's physically moving.

Type **"Continue"** when you're ready for Module 08.

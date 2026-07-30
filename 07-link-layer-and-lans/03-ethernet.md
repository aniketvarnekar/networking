# Ethernet

## Learning Objectives

By the end of this section you should be able to:
- Describe the fields of an Ethernet frame and what each is for
- Explain MAC addresses and how they differ fundamentally from IP addresses
- Explain Ethernet's historical evolution from a shared to a switched medium, and why that evolution happened

## Prerequisites

- [Multiple Access Protocols](02-multiple-access-protocols.md)
- [Link Layer Services and Error Detection](01-link-layer-services-and-error-detection.md)

## Motivation

Ethernet is, by an enormous margin, the most widely deployed wired LAN technology in the world — understanding its frame format and addressing scheme is directly, practically useful, and it's also the cleanest real-world example of Topic 2's CSMA/CD in its original, historical context, before switching (Topic 4) made that original context mostly obsolete for modern deployments.

## Problem Statement

Devices on a local network need a way to address each other at the link layer — a concept genuinely distinct from Module 05's IP addressing, because link-layer addressing only needs to work *within* one local network (a single hop), not across the entire, globally-routed Internet. Something has to define both this addressing scheme and the exact byte-level structure devices use to exchange data over a shared or switched local medium.

## Concept

### MAC addresses: link-layer addressing

Every Ethernet-capable network interface has a **MAC address (Media Access Control address)** — a 48-bit address, conventionally written as six hexadecimal byte-pairs (e.g., `00:1A:2B:3C:4D:5E`), typically burned into the hardware by its manufacturer and (in the traditional design) intended to be globally unique.

| | IP address (Module 05) | MAC address |
|---|---|---|
| **Scope** | Globally meaningful — used for routing across the entire Internet | Only meaningful within a single local network/link — never used for routing beyond one hop |
| **Assignment** | Assigned based on network topology/location (hierarchically, via CIDR, Module 05) — changes if a device moves to a different network | Fixed to the specific hardware interface, largely independent of network location (in the traditional model) |
| **Who uses it to make decisions** | Routers (Module 05), for forwarding across networks | Switches (Topic 4) and the receiving interface itself, for delivery within one local network |

This is a genuinely important distinction, directly setting up Topic 4's ARP discussion: a device needs *both* addresses for different purposes — the IP address for the network layer's job (getting data to the right host, anywhere), and the MAC address for the link layer's job (getting a frame across the current, single, local hop).

### The Ethernet frame

```
┌─────────────┬─────────────┬──────┬───────────────────┬─────┐
│  Destination │   Source    │ Type │   Payload (the     │ CRC │
│  MAC Address │ MAC Address │      │  network-layer      │     │
│  (6 bytes)   │  (6 bytes)  │      │  datagram it carries)│     │
└─────────────┴─────────────┴──────┴───────────────────┴─────┘
```

| Field | Purpose |
|---|---|
| **Destination / Source MAC address** | Link-layer addressing for this one hop, as described above |
| **Type** | Which network-layer protocol's datagram this frame is carrying (analogous, one layer down, to Module 05's IP header "Protocol" field) |
| **Payload** | The actual network-layer datagram (Module 05) being carried across this one hop |
| **CRC** | Error detection (Topic 1), computed over the frame's contents |

A special MAC address, all-1s (`FF:FF:FF:FF:FF:FF`), is reserved as the **broadcast address** — a frame sent to this address is intended to be received by every device on the local network, used for purposes like Topic 4's ARP.

### Ethernet's evolution: from shared to switched medium

Classic, original Ethernet was a genuinely **shared medium** — every device on the network was physically connected to the same cable, and Topic 2's CSMA/CD was essential precisely because any two devices' transmissions could collide with each other on that literal, shared wire.

Modern Ethernet, almost universally today, is **switched**: every device connects via its own dedicated cable to a **switch** (Topic 4), and the switch itself is responsible for delivering each frame only to the specific device it's actually addressed to (or broadcasting it, when appropriate) — rather than every device sharing one literal wire and needing to detect and recover from collisions with each other directly.

This evolution is a direct, practical resolution of Topic 2's trade-offs: a switched Ethernet network essentially **eliminates the collision problem** for ordinary traffic, since each device has its own private, dedicated link to the switch rather than sharing a single physical medium with every other device at once — CSMA/CD's collision detection becomes largely unnecessary in this design, and modern switched Ethernet links commonly operate in **full-duplex** mode (able to send and receive simultaneously on the same link, since there's no shared medium to contend for at all), a mode where collisions are structurally impossible in the first place.

## Real-World Analogy

A MAC address is like a specific piece of hardware's permanently engraved serial number, assigned once by its manufacturer, and meaningful only to whoever is standing right next to that specific piece of equipment; an IP address is more like a mailing address, assigned based on *where* something currently is, and meaningful to a mail system spanning the whole country. Classic shared Ethernet is like several people trying to talk over one single, shared telephone party line, needing courtesy rules (listen first, stop immediately and retry if you talk over someone) to avoid constant confusion; switched Ethernet is like every person instead having their own dedicated, private phone line running directly to a smart operator (the switch) who listens to what's said and personally relays it only to the intended recipient — nobody shares a line with anybody else at all, so the party-line courtesy rules simply become unnecessary.

## Advantages of Ethernet's Design

- **MAC addresses provide simple, hardware-level, globally-unique-by-manufacturer addressing** with no need for local administrative assignment (contrast with IP addresses, which must be actively assigned based on network topology, per Module 05).
- **The evolution to switched Ethernet** dramatically improved both throughput and reliability by essentially eliminating the collision problem CSMA/CD (Topic 2) was originally built to manage, while remaining backward-compatible in frame format with the original design.

## Limitations

- **MAC addresses alone don't scale to Internet-wide routing** — they're flat (non-hierarchical), unlike Module 05's CIDR-based IP addressing, which is precisely why routing across the broader Internet relies on IP addresses (Module 05) rather than MAC addresses, reserving MAC addressing for use within a single local network/hop only.
- **The shift to switched Ethernet doesn't eliminate every scaling concern** for a local network — Topic 5's VLAN discussion covers a real, remaining challenge (isolating traffic within a large physical network) that switching alone doesn't solve.

## Best Practices

- When troubleshooting a local connectivity issue, remember that MAC addresses and IP addresses solve genuinely different problems at genuinely different scopes — a device can have a perfectly correct IP configuration while still having a link-layer (MAC-address-related) problem, or vice versa.
- Recognize that in virtually all modern network deployments, "Ethernet" implicitly means switched, full-duplex Ethernet — CSMA/CD-based shared-medium Ethernet is now primarily of historical/conceptual interest rather than something you'll typically need to reason about in current, real-world networks.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "A MAC address and an IP address serve the same purpose, just at different layers." | They serve genuinely different scopes of purpose: MAC addressing is only meaningful within one local hop, with no inherent hierarchy or topological meaning; IP addressing is hierarchical and globally meaningful for routing across the entire Internet (Module 05). |
| "Modern Ethernet still relies heavily on CSMA/CD to manage collisions." | Modern switched Ethernet, with each device on its own dedicated link to a switch, largely eliminates the shared-medium collision scenario CSMA/CD was designed for — full-duplex switched links commonly make collisions structurally impossible. |
| "Ethernet's frame format changed significantly when the technology moved from shared to switched." | The frame format itself (destination/source MAC, type, payload, CRC) has remained essentially the same; what changed was the physical topology and medium-access approach (dedicated links to a switch, rather than one shared wire), not the frame structure. |

## Interview Questions

1. **Q: How does a MAC address differ from an IP address in scope and assignment?**
   A: A MAC address is a hardware-level address, typically manufacturer-assigned and globally unique, meaningful only within a single local network/hop, with no inherent topological hierarchy. An IP address is hierarchically assigned based on network topology/location (Module 05), and is meaningful for routing across the entire Internet.

2. **Q: Why did the evolution from shared to switched Ethernet reduce the practical importance of CSMA/CD?**
   A: In switched Ethernet, each device has its own dedicated link to a switch rather than sharing one physical medium with every other device — since there's no longer a shared medium for multiple devices' transmissions to collide on, CSMA/CD's collision detection becomes largely unnecessary, and full-duplex switched links can make collisions structurally impossible.

3. **Q: What is the Ethernet broadcast address, and what is it used for?**
   A: The all-1s MAC address (`FF:FF:FF:FF:FF:FF`) — a frame sent to it is intended for every device on the local network; it's used for purposes like ARP (Topic 4), where a device needs to reach every other device on the local network without yet knowing a specific destination MAC address.

## Summary

- **MAC addresses** provide link-layer addressing, scoped only to a single local network/hop, fundamentally different from Module 05's globally-routable, hierarchical IP addresses.
- The **Ethernet frame** carries source/destination MAC addresses, a type field, the network-layer payload, and a CRC trailer for error detection (Topic 1).
- Ethernet evolved from a genuinely **shared medium** (requiring Topic 2's CSMA/CD) to a **switched** architecture, where dedicated per-device links to a switch largely eliminate the original collision problem.

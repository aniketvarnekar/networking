# Switches and ARP

## Learning Objectives

By the end of this section you should be able to:
- Explain precisely how a switch learns which device is on which port, with no manual configuration
- Finally, precisely answer Module 01's deferred question: what's the real difference between a switch and a router?
- Explain ARP: the exact problem it solves, and its request/reply mechanism

## Prerequisites

- [Ethernet](03-ethernet.md)
- Module 05, Topic 2: [Router Architecture and Packet Forwarding](../05-network-layer-data-plane/02-router-architecture-and-packet-forwarding.md)

## Motivation

Module 01, Topic 1 flagged, without fully explaining, that a router and a (link-layer) switch are both "packet switches" but work differently — a distinction this course has been holding open since the very first module. This topic finally resolves it, and introduces ARP, the small, essential protocol that lets Module 05's IP-addressed world and this module's MAC-addressed world actually work together.

## Problem Statement

A switch connecting many devices needs to deliver each arriving frame only to the specific device it's addressed to (via MAC address, Topic 3) — but a switch, out of the box, has no idea which of its many physical ports leads to which specific device's MAC address. Separately: a device that already knows another device's IP address (Module 05) still can't actually send it an Ethernet frame (Topic 3) without first knowing the *MAC address* behind that IP address — something has to bridge this specific, small, but essential gap.

## Concept

### How a switch learns, with zero manual configuration

A switch maintains its own internal table, mapping MAC addresses to the specific physical port they were last seen on. It builds this table **automatically**, through **self-learning**, using nothing but the frames it naturally observes passing through it:

1. When a frame arrives on some port, the switch records: "the frame's *source* MAC address is reachable via *this* port" — updating its table with this observation.
2. To decide where to *send* an arriving frame, the switch looks up the frame's *destination* MAC address in its table:
   - If found, it forwards the frame **only** out that specific port (not broadcasting it everywhere).
   - If not yet found (the switch has never seen a frame *from* that MAC address, so it doesn't know which port leads to it), it **floods** the frame out every port except the one it arrived on — safely reaching the actual destination regardless of where it is, at the cost of some unnecessary extra traffic on this first occasion.

```
Switch's learning table (built automatically, over time):

  MAC Address           →  Port
  00:1A:2B:3C:4D:5E       →  3     (learned because a frame
                                    FROM this address once
                                    arrived on port 3)
  AA:BB:CC:DD:EE:FF       →  7

Frame arrives, destined for 00:1A:2B:3C:4D:5E:
   → found in table → forward ONLY out port 3

Frame arrives, destined for an address NOT yet in the table:
   → flood out every port except the one it arrived on
```

Once a device's MAC address has been "learned" this way (essentially the first time it ever sends any frame through the switch), subsequent frames addressed to it are forwarded efficiently, directly to just the correct port, with no flooding needed.

### The switch vs. router distinction, finally resolved

| | **(Link-layer) Switch** | **Router** (Module 05) |
|---|---|---|
| **Forwards based on** | MAC address (Topic 3) — link-layer addressing | IP address (Module 05) — network-layer addressing |
| **Table populated by** | Self-learning, automatically, from observed traffic (this topic) | A routing algorithm (Module 06 — OSPF, BGP), a genuinely more involved process |
| **Scope** | Operates within a single local network (does not itself connect separate networks together) | Explicitly connects separate networks together, forwarding traffic between them |
| **Does it decrement TTL (Module 05, Topic 3)?** | No — TTL is a network-layer concept; a switch doesn't touch it at all | Yes — decrementing TTL at every hop is specifically a router's job |
| **Layer it operates at** | Link layer (this module) | Network layer (Module 05) |

This is the precise resolution to Module 01's deferred question: both devices are, in the loose sense Module 01 used, "packet switches" that receive something on one link and forward it out another — but they operate at genuinely different layers, using genuinely different addressing, with genuinely different table-population mechanisms. A switch is, in an important sense, "dumber" (simpler self-learning, no routing algorithm needed) but also strictly more limited in scope (only within one local network) than a router.

### ARP: bridging IP addresses to MAC addresses

**ARP (Address Resolution Protocol)** solves the specific problem in this topic's Problem Statement: a device that knows another local device's **IP address** needs to discover that device's **MAC address** before it can actually construct and send an Ethernet frame (Topic 3) to it.

```
Device A knows Device B's IP address (192.168.1.20), but not
its MAC address, and needs to send it a frame.

Device A broadcasts an ARP Request (to the Ethernet broadcast
address, Topic 3):
   "Who has IP 192.168.1.20? Please tell 192.168.1.10 (me)."

Every device on the local network receives this broadcast, but
ONLY the device that actually owns 192.168.1.20 responds:

Device B sends an ARP Reply, directly back to Device A:
   "192.168.1.20 is at MAC address AA:BB:CC:DD:EE:FF."

Device A now caches this mapping (an ARP cache/table) and can
construct a properly-addressed Ethernet frame to Device B.
```

A device maintains an **ARP cache** — a temporary table of recently-resolved IP-to-MAC mappings — so this request/reply exchange only needs to happen once per destination, periodically, rather than before every single frame.

### Putting it all together: sending a datagram to a local destination

1. A device's network layer (Module 05) determines a datagram needs to go to a specific IP address on the local network.
2. The link layer needs that destination's MAC address to build the actual Ethernet frame (Topic 3) — it checks its **ARP cache** first; if not present, it performs an **ARP Request/Reply** exchange (this topic) to discover it.
3. The frame is constructed with the correct destination MAC address and sent — a **switch** along the way (this topic) forwards it, using its self-learned MAC-address-to-port table, toward the correct destination.

This single sequence is a clean, concrete illustration of Module 01's layering idea in action: the network layer's job (determine the destination) and the link layer's job (actually deliver a frame to that destination on this one hop) remain cleanly separated, with ARP as the small, specific piece of glue connecting the addressing schemes each layer uses.

## Real-World Analogy

A switch's self-learning is like a receptionist who, without being told anything in advance, simply remembers which office door people came out of the first time they walked past the front desk — after that, whenever mail arrives for that specific person by name, the receptionist already knows exactly which door to deliver it to directly, rather than needing to shout the name down every hallway (flooding) each time. ARP is like a new employee who's been told a specific person's job title and department (an IP address's rough equivalent) but doesn't yet know which literal office door is theirs — so they call out down the hallway "whoever holds this specific job title, please tell me your office number" and only that one specific person answers, after which the new employee simply remembers the answer for next time (the ARP cache).

## Advantages of This Design

- **Zero manual configuration required for a switch to function correctly** — self-learning happens automatically, purely from observing ordinary traffic.
- **ARP resolves the IP-to-MAC gap with minimal overhead** — a broadcast request/reply exchange, cached afterward, rather than requiring any centrally-maintained, pre-configured mapping table.
- **The switch/router distinction (this topic, finally resolved) lets each device type be optimized for its actual job** — a switch's simpler self-learning suits its narrower, single-local-network scope; a router's more involved routing-algorithm-driven table (Module 06) suits its broader, cross-network job.

## Limitations / Failure Modes

- **Flooding an unlearned destination's frame adds some unnecessary traffic**, though this is typically brief and self-correcting once the switch observes a reply and learns the address.
- **ARP relies on trusting broadcast replies with no built-in authentication** — a malicious device could, in principle, falsely claim to own an IP address it doesn't (a real security consideration, touched on further in Module 09).
- **A switch's learning table entries can become stale** if a device changes which physical port it's connected to — most implementations handle this by "re-learning" quickly once new traffic from that device's MAC address is observed on its new port, but a brief window of stale forwarding can occur.

## Best Practices

- When diagnosing "device A can't reach device B on the same local network," check whether ARP resolution is succeeding (an unresolved ARP request is a common, specific, and diagnosable cause of this exact symptom) before assuming a higher-layer problem.
- Keep the switch/router distinction sharp when describing network architecture: a switch never operates across separate networks, and never touches network-layer information like TTL or IP addresses at all in its core forwarding decision.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "A switch and a router are basically the same device, just marketed differently." | They operate at genuinely different layers (link vs. network), use genuinely different addressing (MAC vs. IP) for forwarding decisions, and populate their tables through genuinely different mechanisms (self-learning vs. routing algorithms, Module 06). |
| "ARP is a network-layer (IP) protocol." | Although ARP resolves IP addresses to MAC addresses, it's generally treated as operating at the boundary between the network and link layers specifically to solve this addressing-translation problem — its request/reply exchange itself is carried directly over Ethernet frames (Topic 3), not encapsulated as an IP datagram, the way ordinary network-layer traffic is. |
| "A switch needs to be told, in advance, which MAC address is on which port." | This is exactly what self-learning eliminates — a switch builds this mapping automatically and continuously, purely by observing the source addresses of ordinary frames passing through it, with no manual configuration required. |

## Interview Questions

1. **Q: How does a switch learn which port a given MAC address is reachable through, without any manual configuration?**
   A: It observes the *source* MAC address of every frame arriving on each port and records that mapping in its own table — the next time a frame is addressed *to* that same MAC address, the switch can forward it directly out the correct port instead of flooding it everywhere.

2. **Q: What is the precise difference between a switch and a router?**
   A: A switch forwards frames based on MAC addresses (link-layer), operates only within a single local network, and populates its forwarding table via automatic self-learning from observed traffic. A router forwards datagrams based on IP addresses (network-layer, Module 05), explicitly connects separate networks together, decrements TTL at each hop, and populates its forwarding table via routing algorithms (Module 06).

3. **Q: What specific problem does ARP solve, and how does it solve it?**
   A: It resolves a known IP address to the corresponding MAC address needed to actually construct and send an Ethernet frame to that destination. It works via a broadcast ARP Request ("who has this IP address?") that every local device receives, to which only the device actually owning that IP address sends back an ARP Reply revealing its MAC address — cached afterward to avoid repeating the exchange for every frame.

## Summary

- A **switch** builds its MAC-address-to-port forwarding table automatically via **self-learning**, observing the source address of ordinary traffic — requiring zero manual configuration.
- The **switch vs. router** distinction, finally resolved: different layer (link vs. network), different addressing (MAC vs. IP), different table-population mechanism (self-learning vs. routing algorithms), and different scope (single local network vs. connecting separate networks).
- **ARP** resolves a known IP address to its corresponding MAC address via a broadcast request/reply exchange, bridging Module 05's network-layer addressing to this module's link-layer addressing — the small but essential glue that lets a device actually construct a properly-addressed frame to a destination it only knew by IP address.

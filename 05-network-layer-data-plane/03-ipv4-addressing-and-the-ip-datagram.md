# IPv4 Addressing and the IP Datagram

## Learning Objectives

By the end of this section you should be able to:
- Read and interpret an IPv4 address and a CIDR-notation address block
- Explain subnetting and why it exists
- List the major fields of an IP datagram header and what each is for
- Explain IP fragmentation and why it's generally avoided when possible

## Prerequisites

- [Router Architecture and Packet Forwarding](02-router-architecture-and-packet-forwarding.md) — you need longest prefix matching to understand why CIDR blocks are structured the way they are
- Module 01, Topic 5: [Protocol Layers and Encapsulation](../01-foundations-of-networking/05-protocol-layers-and-encapsulation.md)

## Motivation

Every IP address you've seen mentioned in Modules 01–04 (like `127.0.0.1`) has been used without explaining its structure. This topic gives you that structure precisely — not just "four numbers separated by dots," but the actual addressing scheme that makes longest prefix matching (Topic 2) and hierarchical, scalable routing (Module 06) possible in the first place.

## Problem Statement

Module 05's forwarding tables (Topic 2) need to represent enormous numbers of destination hosts efficiently, as a manageable number of table entries rather than one entry per individual host. This requires an addressing scheme that's inherently **hierarchical** — where addresses that are "close" in the network's topology also look similar as raw numbers, letting one compact table entry cover a huge range of physically/topologically related hosts at once.

## Concept

### IPv4 address structure

An **IPv4 address** is a 32-bit number, conventionally written in **dotted-decimal notation**: four 8-bit numbers (each 0–255), separated by dots — e.g., `192.168.1.10`. With 32 bits total, there are about 4.3 billion possible addresses — a number that seemed enormous when IPv4 was designed (Module 01's history topic) and has proven, decades later, to be nowhere near enough for a world with billions of connected devices (the exact problem Topics 4–5 address).

### Subnetting and CIDR notation

Rather than treating all 32 bits as one flat address space, an IPv4 address is conceptually split into two parts: a **network portion** (identifying which specific network/subnet a host belongs to) and a **host portion** (identifying that specific host within its network). **CIDR (Classless Inter-Domain Routing)** notation makes this split explicit: an address is written with a `/N` suffix, where N is the number of bits (counting from the left) that make up the network portion.

```
192.168.1.0/24

192.168.1.0   →  the network address (host portion all zeros)
     /24      →  the first 24 bits are the network portion;
                  the remaining 8 bits are the host portion,
                  giving 2^8 = 256 possible host addresses in
                  this specific subnet (192.168.1.0 through
                  192.168.1.255, with a couple of addresses
                  reserved for special purposes)
```

This is exactly what makes Topic 2's longest prefix matching meaningful: a forwarding table entry for `192.168.1.0/24` represents 256 individual host addresses as **one single table entry**, and a more specific entry like `192.168.1.128/25` can exist alongside it to route half of that range differently, if needed — the entire hierarchical, compact addressing scheme this course's routers (Topic 2) depend on.

### Subnets and interfaces

Formally, a **subnet** is a set of devices whose IP addresses share the same network portion, and which can reach each other directly at the link layer (Module 07) without needing to be forwarded through a router at all. Every device's network interface (not the device itself) has its own IP address — a router, in particular, typically has a distinct IP address on **each** of its own interfaces, one per subnet it directly connects to, since it's simultaneously a member of multiple different subnets, one through each of its links.

### The IPv4 datagram header

```
 0        4        8               16                        31
┌────────┬────────┬────────────────┬─────────────────────────┐
│Version │  IHL   │  Type of       │      Total Length         │
│  (4)   │        │  Service       │                            │
├────────┴────────┴────────────────┼────────┬────────┬────────┤
│           Identification          │ Flags  │ Fragment Offset │
├─────────────────┬─────────────────┼────────┴─────────────────┤
│  Time to Live    │    Protocol      │         Header Checksum   │
├─────────────────┴─────────────────┴───────────────────────────┤
│                      Source IP Address                          │
├─────────────────────────────────────────────────────────────┤
│                    Destination IP Address                        │
├─────────────────────────────────────────────────────────────┤
│                      Options (if any)                            │
├─────────────────────────────────────────────────────────────┤
│                      Application Data (payload)                  │
└─────────────────────────────────────────────────────────────┘
```

| Field | Purpose |
|---|---|
| **Version** | `4` for IPv4 (Topic 5 covers IPv6's differently-structured header) |
| **Header length (IHL)** | How long the header itself is (since Options can make it variable-length) |
| **Total length** | Total size of the datagram (header + data) |
| **Identification, Flags, Fragment Offset** | Used together for **fragmentation** (see below) — identifying which original datagram a fragment belongs to and where it fits |
| **Time to Live (TTL)** | A countdown value, decremented by 1 at every router hop; the datagram is discarded if it reaches 0 — this prevents a misrouted packet from circulating forever in a routing loop, and is also exactly the mechanism `traceroute` (Module 01, Topic 4) exploits to discover each hop along a path |
| **Protocol** | Which transport-layer protocol's segment this datagram is carrying (e.g., a value indicating "TCP" or "UDP") — the network-layer equivalent of Module 03, Topic 1's port-number-based demultiplexing, but one layer up: this tells the receiving host's network layer which transport-layer module should receive the payload |
| **Header checksum** | Error detection for the header itself (recomputed and checked at every hop, since the TTL field changes at every hop) |
| **Source / Destination IP address** | The addressing this entire topic has been building up to |

### Fragmentation

Different physical links (Module 07) have different **maximum transmission units (MTUs)** — the largest frame they can carry in one piece. If a datagram is larger than the MTU of a link it needs to cross, it must be split into smaller **fragments**, each with its own IP header (sharing the same Identification field value, so the destination can recognize which fragments belong together), and each carrying enough information (via Fragment Offset) for the destination to reassemble them back into the original datagram.

Fragmentation is generally something modern network design tries to **avoid** where possible — reassembly requires the destination host to hold onto fragments until all of them arrive, adds processing overhead, and if even one fragment is lost, the entire original datagram is unusable (since TCP/UDP-level retransmission, Module 03, operates on whole segments, not individual fragments) — a real, practical cost that makes fragmentation something to minimize rather than rely on.

## Real-World Analogy

CIDR-style addressing is like a postal addressing system organized as country → region → city → street → house number, where a package can be routed correctly at each stage using only the portion of the address relevant to that stage — a regional sorting facility only needs to check "which city" (the network portion, at its level of the hierarchy) without needing to examine the full street address at all, exactly the way a router's forwarding table entry for a whole subnet doesn't need a separate rule for every individual host within it. The TTL field is like a "return to sender if not delivered by hop #64" stamp added to a letter specifically designed to keep it from being passed endlessly between the same few confused sorting facilities forever, in case of a genuine routing mistake.

## Advantages of This Design

- **Hierarchical addressing (via CIDR) enables compact forwarding tables** — a router doesn't need a table entry for every individual host on the Internet, only for address ranges relevant to its own forwarding decisions.
- **TTL prevents routing loops from causing datagrams to circulate forever**, a genuinely important safety property for a network with no central authority (Module 01) coordinating every router's forwarding table simultaneously.
- **The Protocol field cleanly hands off to the correct transport-layer module** on the receiving host, mirroring (one layer up) exactly the demultiplexing idea from Module 03, Topic 1.

## Limitations / Failure Modes

- **32-bit addressing is a hard, fixed ceiling** (~4.3 billion addresses) that the modern number of internet-connected devices has already exceeded — Topics 4–5 cover the two major responses to this (NAT and IPv6).
- **Fragmentation is costly and fragile** — a single lost fragment invalidates the entire original datagram, and reassembly adds real processing burden at the destination; real-world systems generally try to avoid triggering fragmentation at all (e.g., by discovering a path's minimum MTU in advance) rather than relying on it routinely.
- **CIDR-based address allocation requires careful, hierarchical planning** by network operators — poorly planned subnetting can lead to wasted address space or awkward, inefficient forwarding-table structures.

## Best Practices

- When designing or reasoning about a subnet layout, choose a CIDR prefix length that reasonably matches the actual number of hosts expected in that subnet — an oversized `/16` for a subnet that will only ever hold a few dozen hosts wastes a large amount of address space.
- Prefer designs and configurations that avoid triggering IP fragmentation (e.g., respecting a path's actual MTU) over relying on fragmentation/reassembly as a routine mechanism.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "An IP address belongs to a device." | Strictly, an IP address belongs to a specific network **interface** — a device with multiple interfaces (like a router, or a laptop with both Wi-Fi and Ethernet active) has a distinct IP address per interface, not one address representing the whole device. |
| "The `/24` in `192.168.1.0/24` refers to the fourth number in the address." | It refers to the number of bits (from the left) that make up the network portion — `/24` means the first 24 bits (i.e., the first three of the four dotted-decimal numbers) are the network portion, regardless of what any specific number in the address happens to be. |
| "TTL measures elapsed time, as its name suggests." | Despite the name, TTL is a simple hop-count decremented by exactly 1 at each router, not a measurement of actual elapsed time — its purpose is bounding the number of hops a misrouted datagram can traverse, not enforcing a time-based expiry. |

## Interview Questions

1. **Q: What does the `/24` in a CIDR-notation address like `192.168.1.0/24` mean?**
   A: It specifies that the first 24 bits of the 32-bit address make up the network portion, leaving the remaining 8 bits as the host portion — meaning this notation represents an entire range of 256 addresses as a single, compact block.

2. **Q: What is the TTL field for, and why does the name slightly overstate what it measures?**
   A: It's a countdown, decremented by 1 at every router hop, that causes a datagram to be discarded once it reaches zero — preventing a datagram from circulating forever due to a routing loop. Despite its name, it counts hops, not elapsed time.

3. **Q: Why is IP fragmentation generally something network designs try to avoid rather than rely on?**
   A: A fragmented datagram requires the destination to hold and reassemble all its fragments before the data is usable, adding processing overhead — and if even one fragment is lost, the entire original datagram becomes unusable, since transport-layer retransmission (Module 03) operates on whole segments, not individual IP fragments.

## Summary

- An **IPv4 address** is a 32-bit number, split via **CIDR notation** (`/N`) into a network portion and a host portion, enabling hierarchical, compact forwarding-table entries (Topic 2's longest prefix matching).
- The **IP datagram header** carries source/destination addresses, a **TTL** hop-count safety mechanism, a **Protocol** field for transport-layer demultiplexing, and fields supporting **fragmentation** when a datagram exceeds a link's MTU.
- Fragmentation is functionally necessary but costly and fragile, and is generally avoided by design where possible.

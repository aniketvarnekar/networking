# Router Architecture and Packet Forwarding

## Learning Objectives

By the end of this section you should be able to:
- Name and describe the four major components inside a router
- Explain exactly where and why queuing delay (Module 01, Topic 4) actually occurs inside a router
- Explain longest prefix matching and why it's necessary for forwarding-table lookups

## Prerequisites

- [Network Layer Overview: Forwarding vs. Routing](01-network-layer-overview-forwarding-vs-routing.md)
- Module 01, Topic 4: [Delay, Loss, and Throughput](../01-foundations-of-networking/04-delay-loss-and-throughput.md)

## Motivation

Module 01 described a router only abstractly, as "a packet switch." This topic finally opens that box: what's physically inside, and — crucially — exactly which internal component is responsible for the queuing delay and packet loss that Module 01, Topic 4 discussed, since it's easy to gesture vaguely at "the router" without knowing precisely where the actual bottleneck lives.

## Problem Statement

A router needs to receive a packet on one of potentially many incoming links, determine which outgoing link should carry it, and physically move it there — potentially while dozens of other packets are arriving on other input links simultaneously, all needing to be forwarded at once. This requires genuine, purpose-built internal architecture, not just "a computer that runs a lookup."

## Concept

### The four components of a router

```
   ┌──────────────┐                              ┌──────────────┐
   │  Input Port  │──┐                        ┌──│ Output Port  │
   ├──────────────┤  │                        │  ├──────────────┤
   │  Input Port  │──┼──▶  Switching  ────────▶┼──│ Output Port  │
   ├──────────────┤  │      Fabric            │  ├──────────────┤
   │  Input Port  │──┘                        └──│ Output Port  │
   └──────────────┘                              └──────────────┘
          ▲                                              │
          │                    ┌─────────────────┐        │
          └────────────────────│ Routing Processor│────────┘
                               │ (runs control-   │
                               │  plane routing    │
                               │  algorithms,       │
                               │  maintains the      │
                               │  forwarding table)   │
                               └─────────────────┘
```

| Component | Job |
|---|---|
| **Input ports** | Receive an arriving packet on a physical link, perform basic link-layer processing (Module 07), and — critically — perform the actual **forwarding table lookup** (using the packet's destination address) to determine which output port it needs to reach |
| **Switching fabric** | The internal mechanism that physically moves a packet from its input port to the correct output port, once the lookup has determined where it needs to go |
| **Output ports** | Buffer/queue packets waiting to be transmitted out on their physical link, and actually transmit them once the link is free |
| **Routing processor** | Runs the (comparatively slow) control-plane routing algorithms (Module 06) and uses their results to maintain and update the forwarding table that input ports consult — this component is deliberately **not** in the fast, per-packet forwarding path at all |

### Where queuing delay actually happens

Module 01, Topic 4 introduced queuing delay somewhat abstractly, as something that happens "at a router." More precisely: queuing happens primarily at **output ports**. If packets are arriving (from potentially several different input ports simultaneously, each having independently completed its own lookup and switching-fabric transfer) faster than a specific output port's physical link can transmit them, those packets must wait in a buffer at that output port — and if that buffer is full when yet another packet arrives needing that same output port, the packet is dropped. This is precisely Module 01's packet loss, now located exactly: at an **output port's buffer**, specifically because multiple packets from different sources are contending for one single, finite-bandwidth outgoing link.

(Some queuing can also occur at input ports, if the switching fabric itself can't move packets through fast enough — but output port queuing, driven by contention for the outgoing link's finite bandwidth, is the dominant, most conceptually important case, and the one this course focuses on.)

### Longest prefix matching

A router's forwarding table doesn't (and, at Internet scale, could not possibly) contain one entry per individual destination host address — instead, it contains entries for **ranges** of addresses (covered precisely in Topic 3's CIDR notation), each range pointing to a specific output link. Because address ranges in a forwarding table can be nested (a very broad range pointing one way, with a narrower, more specific sub-range within it pointing a different way), a router uses **longest prefix matching**: among all the table entries whose range includes the packet's destination address, the router picks the entry with the **longest** (most specific) matching prefix — the most specific rule wins over any broader rule that also happens to match.

```
Forwarding table (simplified):

  Prefix              →  Output Link
  200.23.16.0/20        →  Link A   (a broad range)
  200.23.18.0/23        →  Link B   (a narrower range, nested inside the above)

  Incoming packet destination: 200.23.18.5

  Both entries technically "match" this address — but 200.23.18.0/23
  is the LONGER (more specific) matching prefix, so Link B is chosen,
  even though the broader 200.23.16.0/20 entry also matched.
```

This mechanism is exactly what makes it possible for large blocks of addresses to be forwarded simply (as one entry) in most of the network, while still allowing a smaller, specific sub-range within that block to be routed differently somewhere that needs an exception — without requiring a separate table entry for every individual address.

## Real-World Analogy

Think of a large sorting facility (a router): packages arrive at various receiving docks (input ports), a worker at each dock glances at the shipping label and checks a lookup sheet to determine which conveyor belt zone the package needs (the forwarding-table lookup, done at the input port), an internal conveyor system physically carries it there (the switching fabric), and it waits in a bin at its assigned loading dock (an output port) until a truck on that specific route is ready to depart — if packages are arriving at that loading dock faster than trucks can leave with them, packages pile up in that bin (queuing delay), and if the bin is completely full, an arriving package has nowhere to go and is simply turned away (packet loss) — precisely because *that specific dock's* outbound truck capacity, not the facility as a whole, is the bottleneck. The facility's separate planning office (the routing processor) periodically updates the lookup sheets everyone uses, but does so far less often than packages actually arrive.

## Advantages of This Architecture

- **Parallelism** — multiple input ports can perform their own forwarding-table lookups simultaneously, rather than a single, shared bottleneck processing every packet serially.
- **Clean separation of the fast path from the slow path** — the routing processor's comparatively slow, complex work never sits directly in the per-packet forwarding path, keeping forwarding itself fast (Topic 1's core idea, now visible in the actual hardware layout).
- **Longest prefix matching** lets forwarding tables stay compact (large address blocks as single entries) while still supporting fine-grained exceptions where genuinely needed.

## Limitations / Failure Modes

- **Output port buffers are finite** — under sustained contention for one output link, this is the concrete, physical location where Module 01's queuing delay and eventual packet loss actually occur.
- **A poorly-sized buffer creates a genuine trade-off** — too small, and transient bursts cause unnecessary packet loss; too large, and packets can sit queued for uncomfortably long periods before transmission (a phenomenon sometimes called "bufferbloat" in real network engineering discussions), adding significant delay even without any actual loss.
- **Longest prefix matching adds lookup complexity** compared to an exact-match lookup — real router hardware uses specialized, highly optimized data structures and hardware to perform this efficiently at the speeds modern links require.

## Best Practices

- When reasoning about where congestion-related delay or loss originates in a network path, be precise: it's specifically at an **output port's buffer**, due to contention for that one link's outbound capacity — not "somewhere inside the router" vaguely.
- When designing or reasoning about forwarding tables, remember that more specific (longer-prefix) entries always take precedence over broader ones that also match — a common source of subtle misconfiguration if this rule is misunderstood.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "A router looks up the forwarding table once for the whole router, not per input port." | Modern router architecture performs the forwarding-table lookup at each input port independently, specifically to allow multiple packets arriving on different input ports to be processed in parallel rather than serially. |
| "Queuing delay happens equally likely anywhere inside a router." | It's concentrated specifically at output ports, precisely because that's where packets from potentially many different input ports contend for one single outgoing link's finite bandwidth. |
| "When multiple forwarding-table entries match a destination address, the router picks whichever one appears first in the table." | It picks the entry with the **longest** (most specific) matching prefix, regardless of table ordering — this is the defining rule of longest prefix matching. |

## Interview Questions

1. **Q: Where inside a router does queuing delay (and eventual packet loss) actually occur, and why there specifically?**
   A: At output ports — because packets arriving from potentially several different input ports can all need the same single outgoing link at once, and that link's outbound bandwidth (and its associated buffer) is finite, contention there is where packets wait (queuing delay) or get dropped (loss) if the buffer is full.

2. **Q: What is longest prefix matching, and why is it necessary?**
   A: When a packet's destination address matches more than one entry in a forwarding table (because address ranges can be nested), the router selects the entry with the longest (most specific) matching prefix. It's necessary because forwarding tables represent large address ranges as compact single entries, while still needing to support more specific exceptions nested within those ranges.

3. **Q: Why is the routing processor deliberately kept separate from a router's fast, per-packet forwarding path?**
   A: The routing processor runs comparatively slow, complex control-plane algorithms (Module 06) to compute and update the forwarding table; keeping it out of the per-packet path ensures the actual forwarding decision for each individual packet remains a fast, simple table lookup, matching Topic 1's forwarding/routing timescale distinction.

## Summary

- A router consists of **input ports** (perform the forwarding-table lookup), a **switching fabric** (physically moves packets to the right output port), **output ports** (buffer and transmit outgoing packets), and a **routing processor** (maintains the forwarding table, running the comparatively slow control-plane algorithms from Module 06).
- **Queuing delay and packet loss** occur specifically at output ports, due to contention among packets from multiple input ports for one link's finite outbound capacity.
- **Longest prefix matching** resolves cases where a destination address matches multiple forwarding-table entries, always favoring the most specific (longest-prefix) match.

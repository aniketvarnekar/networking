# Delay, Loss, and Throughput

## Learning Objectives

By the end of this section you should be able to:
- Name and calculate the four components of nodal delay: processing, queuing, transmission, propagation
- Explain the difference between transmission delay and propagation delay (the single most confused pair of terms in this topic)
- Explain what throughput is and why it's governed by the **bottleneck link**
- Reason about traceroute-style output using this vocabulary

## Prerequisites

- [The Network Core: Packet Switching vs. Circuit Switching](03-the-network-core-packet-vs-circuit-switching.md) — you need to understand queuing and store-and-forward before the delay breakdown here will make sense.

## Motivation

"The internet feels slow" is a vague complaint. This topic gives you the precise vocabulary to turn that vagueness into a specific, diagnosable question: is it a processing delay, a queuing delay, a transmission delay, or a propagation delay problem? This vocabulary is reused constantly in every later module — especially Module 03 (TCP's behavior is largely a reaction to delay and loss) and Module 05/06 (routing decisions consider delay).

## Problem Statement

A packet traveling from a source to a destination crosses a series of routers. At *each* router (each "node") along the path, the packet experiences delay before it moves to the next node. To reason about total end-to-end delay — or to make sense of a `traceroute` command's output — you need to know exactly what's contributing to the delay at each hop, because each component has a different cause and a different fix.

## Concept

### The four types of delay at a single node

For each router (node) a packet passes through, the total **nodal delay** is the sum of four components:

```
d_nodal = d_proc + d_queue + d_trans + d_prop
```

| Component | What it is | What it depends on |
|---|---|---|
| **Processing delay (d_proc)** | Time for the router to examine the packet's header (check for bit errors, determine the outgoing link) | Router hardware speed; typically microseconds — usually the smallest component |
| **Queuing delay (d_queue)** | Time the packet waits in the outgoing link's buffer before it can be transmitted, because other packets are ahead of it or the link is busy | How congested the outgoing link currently is — highly **variable**, can range from zero (empty queue) to packet loss (buffer overflow) |
| **Transmission delay (d_trans)** | Time to push *all* of the packet's bits onto the link, one after another | Packet length (L, in bits) ÷ link bandwidth (R, in bits/sec): `d_trans = L / R` |
| **Propagation delay (d_prop)** | Time for a single bit, once transmitted, to physically travel across the link's length to reach the other end | Physical link length (d) ÷ the signal's propagation speed in that medium (s, close to the speed of light): `d_prop = d / s` |

### Transmission delay vs. propagation delay — the critical distinction

These two are the most commonly confused terms in this entire topic, because both are properties of a single link, but they measure completely different things:

- **Transmission delay** is about **pushing bits out** — how long it takes the sender to get the *entire packet* onto the wire. It depends on packet size and link bandwidth. A slow (low-bandwidth) link or a large packet means a longer transmission delay.
- **Propagation delay** is about **the bits physically traveling** — once a bit is on the wire, how long until it *reaches the other end*, purely due to the physical distance and the signal's travel speed (close to, but not exactly, the speed of light, depending on the medium). It depends on distance, not on bandwidth or packet size at all.

**Concrete analogy to separate them:** Think of a convoy of cars (bits) entering a highway (link) one at a time from a toll booth (the sender).
- **Transmission delay** is how long it takes the toll booth to dispatch *all* the cars in the convoy, one by one, onto the highway (depends on how many cars there are and how fast the toll booth can process them — packet size and bandwidth).
- **Propagation delay** is how long it takes for *any single car*, once it's on the highway, to drive the highway's full length to reach the other end (depends purely on the highway's length and the speed limit — distance and propagation speed).

A short, high-bandwidth link (like a fast link within a single building) can have negligible propagation delay but non-trivial transmission delay for a large packet. A long, high-bandwidth link (like an undersea fiber cable) can have the opposite: minimal transmission delay per packet but substantial propagation delay just because of the physical distance. Satellite links are the most extreme real-world example of propagation delay dominating: a geostationary satellite sits roughly 35,700 km up, so even at near-light-speed, a round trip adds hundreds of milliseconds — no amount of bandwidth upgrade fixes this, because it's a distance problem, not a rate problem.

### End-to-end delay

The total delay from source to destination is the sum of the nodal delay at every hop along the path — every router's processing + queuing + transmission delay, plus every link's propagation delay. This is exactly what a `traceroute` (or `tracert`) tool measures and reports, hop by hop.

### Packet loss (recap and precise definition)

As introduced in Topic 3: at any node, the queue that holds packets waiting for transmission has finite capacity. When a packet arrives at a full queue, the router drops it — no space to hold it. This is **packet loss**, and its rate generally increases as the offered traffic load on a link approaches or exceeds that link's capacity.

### Throughput

**Throughput** is the actual rate, in bits/second, at which data is successfully delivered between sender and receiver — distinct from a link's raw **bandwidth** (its theoretical maximum rate).

When data travels across multiple links in sequence, each with its own bandwidth, the **end-to-end throughput is capped by the single slowest link on the path** — called the **bottleneck link**.

```
Sender ──100 Mbps──▶ Router ──2 Mbps──▶ Router ──1 Gbps──▶ Receiver

Even though two of the three links are very fast, the middle 2 Mbps link
caps the achievable end-to-end throughput at 2 Mbps (in practice, slightly
less, accounting for overhead). Upgrading the other two links to 10 Gbps
each would not improve throughput at all — the bottleneck link is what
must be upgraded.
```

This single idea — throughput is governed by the bottleneck, not the average or the fastest link — is one of the most practically useful facts in this entire topic; it directly explains why, e.g., upgrading your home Wi-Fi router doesn't help if your ISP plan itself is the bottleneck, or vice versa.

## Real-World Analogy

Picture a delivery truck's journey from a warehouse to a customer, passing through several distribution depots:

- **Processing delay** = time at each depot for a worker to read the shipping label and decide which loading dock the package goes to.
- **Queuing delay** = time the package sits on a loading dock waiting for a truck, because other packages are ahead of it in line.
- **Transmission delay** = time for the depot's workers to actually load *all* the boxes in this shipment onto the truck, one at a time.
- **Propagation delay** = time for the loaded truck to physically drive from one depot to the next.
- **Throughput** = the rate at which packages successfully arrive at the customer's door over time — and if one particular depot-to-depot leg only has small, slow trucks compared to every other leg, that one leg alone caps how fast packages can ultimately arrive, no matter how efficient every other leg is.

## Advantages of This Vocabulary

- Turns a vague "it's slow" complaint into a specific, testable hypothesis (which delay component, or which bottleneck link).
- Directly explains real, non-obvious phenomena: why upgrading bandwidth doesn't fix a satellite link's lag (propagation delay, distance-bound), why a healthy-looking network still stutters under load (queuing delay, contention-bound).

## Limitations

- Real path delay is rarely stable — queuing delay especially fluctuates constantly with real-time traffic, so any single measurement is a snapshot, not a guarantee of future performance.
- `traceroute`-style measurements show delay to *routers along the path*, not necessarily delay to the specific destination application — some routers deprioritize or don't respond to the measurement packets at all, showing up as gaps or timeouts in the output.

## Best Practices

- When diagnosing "slow" performance, isolate which delay component is actually large before proposing a fix — a bandwidth upgrade does nothing for a propagation-delay-dominated problem (e.g., talking to a server on another continent), and a server-side fix does nothing for a congested queuing-delay problem in the network path.
- When estimating throughput for a multi-hop connection, always identify the bottleneck link first — it alone determines the ceiling.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "Higher bandwidth always means lower delay." | Bandwidth affects transmission delay only. Propagation delay (distance-bound) and queuing delay (contention-bound) are unaffected by bandwidth upgrades. |
| "Throughput and bandwidth mean the same thing." | Bandwidth is a link's theoretical maximum rate; throughput is the actual achieved end-to-end rate, which is capped by the slowest (bottleneck) link and reduced further by loss, contention, and protocol overhead. |
| "Transmission delay and propagation delay are basically the same thing, just different names." | Transmission delay depends on packet size and bandwidth (pushing bits out); propagation delay depends purely on physical distance and signal speed (bits traveling). They can dominate in opposite scenarios. |

## Interview Questions

1. **Q: What are the four components of nodal delay, and which one is most variable in practice?**
   A: Processing, queuing, transmission, and propagation delay. Queuing delay is the most variable — it depends on real-time contention for the outgoing link and can range from zero to (when the buffer overflows) packet loss.

2. **Q: Why does a satellite internet connection have high latency even with high bandwidth?**
   A: Latency here is dominated by propagation delay, which depends only on physical distance and signal speed — a geostationary satellite's ~35,700 km altitude adds hundreds of milliseconds of round-trip propagation delay regardless of how much bandwidth the link offers.

3. **Q: If a connection crosses five links with bandwidths 100, 50, 200, 10, and 500 Mbps, what's the maximum possible end-to-end throughput?**
   A: 10 Mbps — throughput is capped by the bottleneck (slowest) link on the path, regardless of how fast the other links are.

## Summary

- Nodal delay = processing + queuing + transmission + propagation delay, at each hop along a path.
- **Transmission delay** (packet size ÷ bandwidth) is about pushing bits out; **propagation delay** (distance ÷ signal speed) is about bits physically traveling — they're independent and can each dominate in different scenarios.
- **Packet loss** occurs when a full queue can't hold an arriving packet.
- **Throughput** is the actual achieved delivery rate, capped by the single **bottleneck link** on the end-to-end path — not by the average or fastest link.

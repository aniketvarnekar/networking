# The Network Core: Packet Switching vs. Circuit Switching

## Learning Objectives

By the end of this section you should be able to:
- Explain what happens inside a packet switch (router) to a piece of data as it crosses the network core
- Define packet switching and circuit switching, and explain how each allocates link resources
- Explain **statistical multiplexing** and why it's the key efficiency advantage of packet switching
- Argue, with a concrete example, why the Internet chose packet switching over the older telephone-network model

## Prerequisites

- [What Is a Network? What Is the Internet?](01-what-is-the-internet.md)
- [The Network Edge and Access Networks](02-the-network-edge-and-access-networks.md)

## Motivation

"The network core" is the mesh of routers and backbone links data crosses between access networks. *How* that core moves data — not just *that* it moves data — is one of the most consequential design decisions in networking history, and it's the reason the Internet works so differently from the traditional telephone network it grew up alongside.

## Problem Statement

Imagine a single physical link is shared by many different communication sessions at once (many users' web requests, video calls, downloads, all needing to cross the same backbone cable). There are two fundamentally different ways to let them share it:

1. **Reserve a fixed slice of the link for each session for its entire duration**, whether or not that session is actively sending data at any given instant.
2. **Chop all data into small chunks and let sessions share the link on demand, chunk by chunit, with no pre-reserved slices.**

The telephone network historically used approach 1. The Internet uses approach 2. This single choice cascades into almost everything else that makes the Internet behave (and fail) the way it does.

## Concept

### Circuit switching (approach 1)

In a **circuit-switched network**, before any data is sent, the network reserves a dedicated slice of resources (a fraction of link bandwidth, or a fraction of time) along the entire path, for the entire duration of the "call." This reserved slice is called a **circuit**.

- **Frequency-division multiplexing (FDM):** each circuit gets a permanently assigned frequency band, all circuits transmitting simultaneously on their own band.
- **Time-division multiplexing (TDM):** each circuit gets a periodically-recurring time slot; during its slot it can transmit at the full link rate, and it's silent for everyone else's slots.

Once a circuit is established, that capacity is guaranteed and unshared — this is exactly how a traditional landline phone call works: dial, the network reserves a path and a slice of capacity end-to-end, and it stays reserved even during silence in the conversation.

### Packet switching (approach 2 — what the Internet uses)

In a **packet-switched network**, there is no reservation at all. Data (an email, a file, a piece of a video) is broken into small chunks called **packets**. Each packet is individually stamped with the destination's address and sent into the network. Every packet switch (router) it passes through does the same simple job:

1. Receive the packet fully (or enough of it) on an incoming link.
2. Look at its destination address, and consult a **forwarding table** to decide which outgoing link gets it one hop closer to the destination.
3. Send it out on that link — but only once that link is free, because many packets from many different, unrelated sessions are all competing for the same outgoing link.

This "receive completely, then forward" behavior is called **store-and-forward** transmission, and it's fundamental to how every packet switch operates: a router cannot start forwarding any part of a packet until it has received the packet's entirety and (typically) checked it for errors.

```
Sender's packets:  [P1][P2][P3] ───▶  Router  ───▶  outgoing link
                                        │
                          Also arriving on other incoming
                          links: packets from OTHER unrelated
                          sessions, all competing for the
                          same outgoing link right now.
```

Because packets from many different sessions interleave on the same link on a first-come, first-served (or similar) basis, with nothing pre-reserved, this sharing scheme is called **statistical multiplexing** — "statistical" because how much of the link any one session actually gets, at any given moment, depends on the unpredictable, statistical mix of everyone else's demand at that same moment, not on a fixed guarantee.

### Queuing and packet loss

Because nothing is pre-reserved, a router's outgoing link can become momentarily oversubscribed — more packets want to leave on it, right now, than its bandwidth can carry. The router holds excess packets in a **queue (buffer)** and sends them as capacity frees up.

But that buffer is finite. If it's already full when a new packet arrives, the router has no choice but to **drop** it. This is **packet loss**, and it is a completely normal, expected occurrence in packet-switched networks — not a malfunction. Module 03 covers exactly how higher layers (TCP) detect and recover from this.

### Why the Internet chose packet switching

| Dimension | Circuit switching | Packet switching |
|---|---|---|
| **Resource guarantee** | Yes — reserved capacity is guaranteed for the whole session | No — "best-effort"; a session's share depends on everyone else's current demand |
| **Efficiency under bursty traffic** | Poor — a reserved circuit sits idle (wasting capacity) during any silence in the session | Good — idle sessions consume zero shared capacity, freeing it for others via statistical multiplexing |
| **Setup overhead** | Requires an explicit call-setup phase to reserve the circuit before any data flows | None — a packet can just be sent; the network figures out per-packet forwarding on the fly |
| **Predictability** | High — once established, performance is guaranteed and constant | Lower — performance depends on real-time contention from other traffic; can vary and packets can be dropped |
| **Scalability for bursty, many-to-many traffic (like internet applications)** | Poor fit — most internet traffic (web browsing, messaging) is bursty with long idle gaps, which wastes reserved circuits | Excellent fit — this is precisely the traffic pattern statistical multiplexing is efficient for |

Most internet traffic (a web page load, a chat message, a file download) is **bursty**: short intense periods of activity separated by long idle gaps. Reserving fixed capacity for that entire session, idle time included, would waste enormous amounts of capacity across millions of simultaneous sessions. Packet switching's willingness to trade a *guarantee* for *efficiency* is precisely why the Internet — designed from the start to carry many diverse, bursty data sessions cheaply and at scale — adopted it, while the telephone network, designed for one, continuous, latency-sensitive voice stream per call, had historically leaned on circuit switching.

## Real-World Analogy

Circuit switching is like reserving an entire private highway lane for your car from your house to your destination, for your whole trip, whether you're actually driving or stopped for lunch — nobody else can use that lane even while you're not moving.

Packet switching is like ordinary lane-sharing on a public highway: no one has a reserved lane; every car (packet) merges in based on current traffic, and if the highway is briefly jammed, some cars wait at an on-ramp (queue) — and if the on-ramp itself is full, some cars are simply turned away (packet loss) and have to be sent again later.

## Advantages of Packet Switching

- **Statistical multiplexing efficiency** — no capacity is wasted on idle sessions; a link's full capacity is available to whoever currently has data to send.
- **No call setup required** — a device can start sending data immediately, with no network-wide reservation handshake first.
- **Naturally fault-tolerant routing** — since each packet is routed independently, packets can be rerouted around a failed router or link on the fly, without needing to renegotiate an entire reserved circuit.

## Disadvantages / Failure Modes of Packet Switching

- **No guaranteed capacity or delay** — under heavy contention, a session can be starved, delayed, or have packets dropped, with no built-in guarantee against it.
- **Packet loss is a first-class, expected event**, not an edge case — anything built on top (Module 03's TCP) must actively detect and recover from it.
- **Variable delay (jitter)** — because queuing delay depends on unpredictable real-time contention, the time to deliver each packet varies, which is a real problem for latency-sensitive applications like live voice/video (Module 02).

## Best Practices

- When reasoning about "why did my request take longer than expected," remember queuing delay at a congested router is a completely normal, expected packet-switching phenomenon — not evidence of a broken network.
- Design latency-sensitive applications assuming variable delay and occasional loss are the *default* condition of a packet-switched network, not exceptions to handle only in rare cases.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "Packet loss means the network is broken." | Packet loss is a routine, expected consequence of finite router buffers under statistical multiplexing — higher layers (TCP, Module 03) are specifically designed to detect and recover from it. |
| "Circuit switching is strictly worse than packet switching." | Circuit switching guarantees fixed capacity and constant delay, which is genuinely superior for a single, continuous, predictable-bandwidth session (its use in traditional telephony wasn't a mistake) — it's just a poor fit for the Internet's bursty, many-session traffic pattern. |
| "A router can start forwarding a packet before it's fully received." | Standard packet switches use store-and-forward: the entire packet must arrive before any of it is forwarded onward (needed to check for transmission errors and read the full header). |

## Interview Questions

1. **Q: What is statistical multiplexing, and why is it more efficient than circuit switching for internet traffic?**
   A: It's sharing a link's capacity among many sessions on demand, with nothing pre-reserved — an idle session consumes zero capacity, freeing it for others. This suits bursty traffic (like web browsing) far better than circuit switching, which reserves fixed capacity for a session's entire duration, wasting it during idle periods.

2. **Q: What is store-and-forward transmission?**
   A: A packet switch (router) must fully receive an entire packet on its incoming link before it begins transmitting any part of it out on the next link — used to allow error checking and to read the destination address in the packet's header before deciding where to forward it.

3. **Q: Why can a router drop a packet, and is that a bug?**
   A: A router queues excess packets in a finite buffer when an outgoing link is momentarily oversubscribed; if the buffer is already full when a new packet arrives, it's dropped. This is a normal, expected consequence of statistical multiplexing over finite resources — not a malfunction.

## Summary

- The **network core** moves data using either **circuit switching** (pre-reserved, guaranteed capacity for a session's entire duration) or **packet switching** (no reservation; data is chopped into packets forwarded hop-by-hop on demand).
- Packet switches perform **store-and-forward**: fully receive a packet, then forward it based on its destination address.
- Packet switching relies on **statistical multiplexing** — efficient for the Internet's bursty traffic, at the cost of no guaranteed capacity, variable delay, and expected packet loss under contention.
- The Internet chose packet switching for efficiency at scale with bursty, many-session traffic; the traditional telephone network historically favored circuit switching for its single, continuous, latency-sensitive voice sessions.

# TCP Reliable Delivery and Flow Control

## Learning Objectives

By the end of this section you should be able to:
- Explain how TCP's sequence and cumulative acknowledgment numbers apply Topic 3–4's principles concretely
- Explain fast retransmit and why it recovers from loss faster than waiting for a timeout
- Define flow control precisely, and explain how it's distinct from congestion control (Topic 7)
- Explain how TCP's receive window field implements flow control

## Prerequisites

- [Reliable Data Transfer: Fundamentals](03-reliable-data-transfer-fundamentals.md)
- [Pipelining: Go-Back-N and Selective Repeat](04-pipelining-go-back-n-and-selective-repeat.md)
- [TCP Connection Management](05-tcp-connection-management.md)

## Motivation

This topic is where Topics 3–4's theory and Topic 5's segment structure fully connect: TCP's reliability mechanism is a real, working instance of the pipelined, cumulative-acknowledgment approach those topics built up conceptually. This topic also introduces **flow control**, a genuinely distinct problem from reliability that's easy to conflate with congestion control (Topic 7) — a common interview trap this topic deliberately gets you ready for.

## Problem Statement

TCP treats the data an application sends not as a series of discrete messages, but as one continuous **stream of bytes** — so its sequence numbers count *bytes*, not packets. Given this byte-stream model, and everything Topics 3–4 established about acknowledgments, sequence numbers, and pipelining, how does TCP actually detect and recover from loss in practice — and separately, how does it prevent a fast sender from overwhelming a receiver that simply can't process data as quickly as it arrives?

## Concept

### TCP's sequence numbers count bytes, not segments

Unlike the simplified stop-and-wait examples in Topic 3 (which numbered whole pieces of data), TCP's sequence number for a segment is the byte-stream position of the **first byte** of data in that segment. If a segment carries bytes 1000–1499 of the stream, its sequence number is 1000, and (per Topic 5's cumulative-acknowledgment field) an ACK with acknowledgment number 1500 means "I have successfully received every byte up through 1499, and I'm now expecting byte 1500 next."

### Cumulative acknowledgments, TCP-style

TCP's acknowledgments are **cumulative**, in the same spirit as Topic 4's Go-Back-N — an ACK for byte 1500 implicitly confirms everything before it, even if multiple segments contributed those bytes. This means a single lost ACK doesn't necessarily require retransmitting data: if a later ACK for a higher byte number arrives, it still confirms everything up through that point, making individual ACK loss largely self-healing as long as *some* later ACK gets through.

### Fast retransmit: recovering from loss before the timer even expires

Relying purely on Topic 3's timeout-based retransmission works, but timeouts are often set conservatively (long enough to avoid unnecessary retransmissions of merely-delayed data — Topic 3's trade-off), meaning a genuine loss can sit undetected for a relatively long time if the sender waits purely for its timer.

TCP adds a faster-reacting mechanism: whenever a receiver gets a segment **out of order** (because an earlier segment is missing), it immediately re-sends an ACK for the last correctly-received in-order byte — a **duplicate ACK**. If the sender receives **three duplicate ACKs** in a row for the same byte number, it treats this as strong evidence that the next expected segment was lost (not just delayed, since multiple *later* segments have evidently arrived out of order, meaning the network is still delivering fine) and retransmits it immediately, **without waiting for its timer to expire at all**. This is called **fast retransmit**, and it's a direct, practical refinement of Topic 3's basic timeout idea — reacting to a strong *signal* of loss (repeated duplicate ACKs) rather than only to the *absence* of any signal (a timer simply running out).

### Flow control: protecting the receiver, not the network

**Flow control** is a distinct problem from anything Topics 3–4 addressed: even if the network delivers every segment perfectly and promptly, the **receiving application** might be slow to read data out of its receive buffer (perhaps it's busy doing something else). If the sender keeps pipelining data faster than the receiving application consumes it, the receiver's buffer can fill up and overflow, causing data loss that has nothing to do with the network at all — purely a mismatch between sending rate and the receiver's own processing rate.

TCP solves this using the **receive window** field from Topic 5's segment structure: on every segment it sends (including ACKs), the receiver reports how much *additional* buffer space it currently has available. The sender is required to keep the amount of unacknowledged, in-flight data at or below this advertised window — if the receive window shrinks to zero (the receiver's buffer is completely full), the sender must stop sending entirely until the receiver's application catches up and the receiver advertises a larger window again.

```
Receiver's buffer:  [ data waiting to  ][      free space       ]
                     be read by the app          ▲
                                                  │
                                     This much is advertised as
                                     the receive window — the
                                     sender may have at most
                                     this much unacknowledged
                                     data in flight.
```

### Flow control vs. congestion control — the critical distinction

This is one of the most commonly confused pairs of concepts in all of networking, so it's worth stating with maximum precision here, ahead of Topic 7:

| | Flow control | Congestion control (Topic 7) |
|---|---|---|
| **Protects** | The **receiver** | The **network** (routers, links, other connections sharing them) |
| **Problem being solved** | Receiver's application is too slow to consume data as fast as it arrives | Too much aggregate traffic is overwhelming a shared link somewhere in the network core |
| **Mechanism** | Receiver advertises its available buffer space (receive window) | Sender infers network congestion (e.g., from loss) and self-limits its own sending rate, independent of what the receiver's buffer can handle |
| **Whose state limits the sender** | The single receiver's buffer capacity | The condition of the shared network path, potentially affected by many *other* connections the sender has no direct visibility into |

Flow control is a purely **two-party** concern (sender and receiver only); congestion control (Topic 7) is fundamentally a concern about **shared, third-party resources** (the network core, and every other connection competing for it) — a distinction worth holding onto precisely, since interview questions frequently probe exactly this confusion.

## Real-World Analogy

Flow control is like a conveyor belt delivering packages to a warehouse worker who can only unload them so fast: the worker periodically signals back "I have room for 10 more boxes right now" (the receive window), and the belt operator is careful never to send more than that many boxes before hearing an updated signal — this protects the *worker* from being buried in boxes, regardless of how fast the delivery trucks arriving at the warehouse's loading dock could otherwise go. Congestion control (Topic 7), by contrast, is about the delivery trucks themselves noticing the *highway* leading to the warehouse is jammed with traffic from many other trucks headed to many other destinations, and slowing down to avoid making that jam worse — a completely separate concern from anything about the warehouse worker's own unloading speed.

## Advantages of This Design

- **Fast retransmit** meaningfully reduces recovery time after a loss compared to relying solely on timeouts, without requiring any change to the timeout value itself.
- **Flow control via the receive window** cleanly protects a slow receiver using information (buffer availability) that only the receiver itself actually has, communicated back to the sender through the exact same segment structure already used for acknowledgments — no separate mechanism required.
- **Keeping flow control and congestion control conceptually and mechanically separate** allows each to be reasoned about, and even evolved, somewhat independently (indeed, various congestion control algorithms have been introduced and refined over TCP's history — Topic 7 — without needing to touch flow control's receive-window mechanism at all).

## Limitations / Failure Modes

- **Fast retransmit requires at least three duplicate ACKs to trigger** — a loss near the very end of a data transfer, where fewer than three subsequent segments exist to generate duplicate ACKs, still has to fall back to timeout-based recovery.
- **A zero receive window can stall a connection entirely** until the receiving application catches up — TCP includes a small mechanism (periodic "window probes") to check whether the window has reopened, to avoid the sender waiting forever without ever checking again.
- **Flow control alone says nothing about protecting the network** — a connection can be perfectly well-behaved with respect to its receiver's buffer while still contributing to network congestion if congestion control (Topic 7) weren't also present.

## Best Practices

- When explaining or being asked about a "TCP slowed down" scenario, first identify whether it's a flow-control situation (a slow receiving application) or a congestion-control situation (Topic 7 — a congested network path) before attributing a cause — they have different fixes.
- Recognize fast retransmit as a genuine latency optimization, not a correctness requirement — TCP remains correct (if slower to recover) even without it, purely via timeouts; understanding this separates "what makes TCP correct" (Topics 3–4's core ideas) from "what makes TCP fast" (fast retransmit, and Topic 7's congestion control).

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "Flow control and congestion control are two names for the same TCP mechanism." | They protect against entirely different problems (a slow receiver vs. a congested network) using entirely different mechanisms (the receive window vs. congestion-window adjustments based on inferred network conditions, Topic 7) — conflating them is one of the most common TCP misunderstandings. |
| "TCP always waits for its retransmission timer to expire before resending lost data." | Fast retransmit lets TCP react to three duplicate ACKs and resend immediately, without waiting for the (often much longer) timeout — timeout-based retransmission is a fallback for cases fast retransmit doesn't catch, not the only mechanism. |
| "TCP's sequence numbers count segments (packets)." | TCP's sequence numbers count individual **bytes** in the overall stream — a segment's sequence number is the stream position of its first byte, which is why segments of different sizes still fit consistently into one continuous numbering scheme. |

## Interview Questions

1. **Q: What triggers TCP's fast retransmit, and why is it faster than waiting for a timeout?**
   A: Receiving three duplicate ACKs in a row for the same byte number, which signals that later segments are arriving successfully (out of order) while an earlier one is apparently missing — a strong, fast signal of loss, rather than the comparatively slow, conservative process of waiting for a timer (deliberately set long to avoid unnecessary retransmissions of merely-delayed data) to expire.

2. **Q: What problem does TCP flow control solve, and what mechanism implements it?**
   A: It prevents a fast sender from overwhelming a slow-to-consume receiver, protecting the receiver's own buffer — implemented via the receive window field, which the receiver uses to advertise how much additional data it's currently willing to accept, capping how much unacknowledged data the sender may have in flight.

3. **Q: How do flow control and congestion control differ in what they protect?**
   A: Flow control protects the specific receiver's buffer from being overwhelmed by a fast sender — a two-party concern. Congestion control (Topic 7) protects the shared network itself (links, routers, and other competing connections) from being overwhelmed by aggregate traffic — a concern involving third parties the sender has no direct visibility into.

## Summary

- TCP's sequence numbers count **bytes**, not segments; its cumulative acknowledgments confirm all bytes up through a given point.
- **Fast retransmit** (triggered by three duplicate ACKs) lets TCP recover from loss faster than waiting for a timeout.
- **Flow control** uses the receive window to prevent a sender from overwhelming a slow receiver's buffer — a fundamentally different problem, with a fundamentally different mechanism, from **congestion control** (Topic 7), which protects the shared network rather than the receiver.

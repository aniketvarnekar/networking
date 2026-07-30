# UDP: Connectionless Transport

## Learning Objectives

By the end of this section you should be able to:
- List every field in a UDP header and explain why the header is so small
- Explain precisely what guarantees UDP does and does not provide
- Explain UDP's checksum mechanism and what it can and cannot detect
- Justify, with real examples, why an application would deliberately choose UDP over TCP

## Prerequisites

- [Transport Services, Multiplexing, and Demultiplexing](01-transport-services-multiplexing-and-demultiplexing.md)

## Motivation

UDP is the simplest possible transport protocol, and understanding it fully takes very little time — but it's an essential reference point for Topics 3–4, which build up everything UDP deliberately *doesn't* provide. Understanding what a "bare minimum" transport protocol looks like makes it much clearer exactly what extra machinery TCP adds, and why each piece of that machinery exists.

## Problem Statement

Some applications don't want or need everything a reliable, connection-oriented transport service provides — they want the network layer's best-effort, host-to-host delivery, extended *only* just enough to reach the correct process (Topic 1's process-to-process gap), with as little additional overhead, delay, or built-in behavior as possible. UDP exists specifically to serve that need.

## Concept

### UDP's minimal header

```
 0                   16                  31
┌──────────────────┬───────────────────┐
│   Source Port     │  Destination Port │
├──────────────────┼───────────────────┤
│      Length       │      Checksum     │
├──────────────────┴───────────────────┤
│              Application Data          │
│                (payload)               │
└─────────────────────────────────────┘
```

Just 8 bytes of header, total:

| Field | Purpose |
|---|---|
| **Source port** | Which process sent this (used by the receiver if it needs to reply) |
| **Destination port** | Which process on the receiving host this is for (Topic 1's demultiplexing) |
| **Length** | Total size (header + data) of this UDP segment, in bytes |
| **Checksum** | A simple error-detection value, computed over the segment (and a small piece of network-layer header information called a pseudo-header) |

Compare this to TCP's header (Topic 5) — UDP's is roughly a third the size, with none of TCP's connection-state, sequence-number, or acknowledgment fields, because UDP simply doesn't do any of the things those fields would support.

### What UDP does and does not guarantee

| Guarantee | Does UDP provide it? |
|---|---|
| Delivery to the correct process | Yes (via destination port, Topic 1) |
| Basic error detection (has this segment been corrupted?) | Yes, via the checksum — though it can only *detect*, not correct |
| Guaranteed delivery (no loss) | **No** |
| In-order delivery | **No** |
| No duplicate delivery | **No** |
| Connection setup / handshake | **No** — a UDP segment can be sent immediately, with zero setup delay |
| Congestion control (Topic 7) | **No** |
| Flow control (Topic 6) | **No** |

If a UDP segment is lost, corrupted beyond what the checksum-verifying receiver will accept, or arrives out of order relative to others, UDP itself does absolutely nothing about it — the segment is simply dropped (on checksum failure) or delivered as-is (if it arrives at all), and it is entirely up to the **application** built on top of UDP to notice and react, if it cares to at all.

### The checksum: what it can and can't do

UDP's checksum is computed by the sender over the segment's contents (and a pseudo-header including source/destination IP addresses, borrowed conceptually from the network layer purely for this calculation — a deliberate, narrow exception to strict layering, as noted in Module 01). The receiver recomputes the same checksum over the segment it received; if the values don't match, the segment is known to have been corrupted in transit and is discarded.

This detects **most**, but not all, forms of corruption — it's a lightweight check, not a cryptographically strong one, and it says nothing about *loss* (a segment that never arrives at all produces no checksum mismatch, because there's nothing to check) or *ordering* (each segment's checksum is independent of any other segment's).

### Why an application would choose UDP

Given how little UDP does compared to TCP, it might seem like TCP is simply strictly better — but UDP's lack of guarantees is exactly what makes it a *better* fit for certain applications:

| Reason to choose UDP | Explanation |
|---|---|
| **No connection setup delay** | TCP's handshake (Topic 5) costs at least one round-trip time before any application data can even be sent; UDP has none — valuable for applications sending very small amounts of data where setup overhead would dominate (e.g., DNS, Module 02 Topic 3) |
| **No retransmission-induced delay** | TCP will pause delivery of later data to retransmit lost earlier data, in order to preserve strict in-order delivery (Topic 3) — for real-time media, a late retransmitted packet is often *more* harmful than simply skipping the lost data and moving on, which is exactly what UDP-based real-time applications choose to do |
| **No built-in congestion control throttling** | TCP will deliberately slow down under perceived congestion (Topic 7) — some applications prefer to manage their own sending rate (e.g., adjusting media quality themselves) rather than have the transport layer do it for them |
| **Lower per-packet overhead** | An 8-byte header vs. TCP's larger header (Topic 5) matters when sending many small messages |

Real-time voice and video calls are the canonical example: a UDP-based approach that occasionally drops or skips a fraction-of-a-second of audio/video is usually a *better* user experience than a TCP-based approach that stalls the entire stream waiting to retransmit and reorder one lost packet before letting anything newer play — a direct, practical illustration of Module 02 Topic 1's "timing vs. reliability" trade-off table.

## Real-World Analogy

UDP is like sending a postcard: you write it, drop it in a mailbox, and move on — no phone call to confirm the recipient is home first (no connection setup), no tracking number, no guarantee it arrives, and no automatic resend if it's lost. This is genuinely fine, even preferable, for situations where speed and simplicity matter more than certainty — you wouldn't want to hold up sending postcard #2 just because you haven't yet confirmed postcard #1 arrived.

## Advantages of UDP

- **Minimal overhead and delay** — no handshake, tiny header, no built-in throttling.
- **Simplicity** — a small, easy-to-implement, easy-to-reason-about protocol.
- **Full control left to the application** — an application that knows better than a generic transport protocol what to do about loss/ordering (e.g., real-time media) can implement exactly the behavior it wants, rather than fighting against TCP's built-in choices.

## Disadvantages of UDP

- **No reliability whatsoever** — any application needing guaranteed delivery must either build its own reliability mechanism on top (a nontrivial undertaking, effectively reinventing parts of Topics 3–4) or use TCP instead.
- **No congestion control** — a UDP-based application that sends aggressively, with no self-restraint, can contribute to network congestion (Topic 7) without any of TCP's built-in fairness/backoff behavior — a real concern in network design.
- **No ordering guarantee** — segments can arrive in a different order than they were sent, and UDP does nothing to reorder them; an application needing order must track sequence information itself.

## Best Practices

- Never assume a single UDP send has arrived unless the application itself has implemented some form of acknowledgment — treat every UDP send as genuinely "fire and forget" unless proven otherwise by application-level logic.
- If building a UDP-based application that needs *some* reliability without needing *all* of TCP's guarantees (e.g., ordering matters but occasional loss is fine), implement exactly the specific guarantee needed at the application layer rather than reaching for full TCP by default.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "UDP is just a worse, older version of TCP." | UDP and TCP serve genuinely different needs — UDP's lack of guarantees is a deliberate design choice that suits certain applications (real-time media, DNS) better than TCP's guarantees would. |
| "UDP's checksum guarantees the data wasn't corrupted." | The checksum only *detects* most corruption (causing the receiver to discard the segment) — it provides no guarantee against corruption occurring, and provides no protection against loss or reordering at all. |
| "An application using UDP has no way to get reliable delivery." | The application itself can implement whatever reliability mechanism it needs (acknowledgments, retransmission, sequence numbers) on top of UDP — UDP just doesn't provide this automatically the way TCP does. |

## Interview Questions

1. **Q: What does UDP's header contain, and why is it so much smaller than TCP's?**
   A: Just source port, destination port, length, and checksum (8 bytes total) — it's small because UDP doesn't maintain any connection state, sequence numbers, acknowledgments, or congestion control information, all of which TCP's larger header must carry.

2. **Q: Why would a real-time video call application choose UDP over TCP?**
   A: TCP guarantees in-order delivery by retransmitting lost data and holding back later data until the gap is filled, which introduces exactly the kind of delay real-time media can't tolerate — dropping or skipping a lost frame (UDP's behavior) is usually less disruptive to the user than stalling playback to wait for a retransmission.

3. **Q: Can UDP's checksum detect packet loss?**
   A: No — the checksum only lets a receiver detect whether a segment it actually received was corrupted in transit. A segment that never arrives at all produces no checksum event of any kind; loss detection would have to be implemented by the application itself, on top of UDP.

## Summary

- UDP is a **connectionless**, minimal transport protocol: an 8-byte header (source port, destination port, length, checksum), no setup phase, no reliability, ordering, or congestion control guarantees.
- Its checksum can **detect** corruption in an arrived segment, but says nothing about loss or ordering.
- Applications choose UDP specifically **because** of what it lacks — no setup delay, no retransmission-induced stalls, no built-in throttling — which suits real-time media, simple query/response protocols like DNS, and applications implementing their own custom reliability logic.

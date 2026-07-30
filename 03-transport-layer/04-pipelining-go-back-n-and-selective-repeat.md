# Pipelining: Go-Back-N and Selective Repeat

## Learning Objectives

By the end of this section you should be able to:
- Calculate why stop-and-wait is inefficient over links with significant propagation delay, using real numbers
- Explain what pipelining is and what new problem it introduces (needing to track multiple sequence numbers/acknowledgments at once)
- Compare Go-Back-N and Selective Repeat: what each does on a single lost packet, and the trade-off between them

## Prerequisites

- [Reliable Data Transfer: Fundamentals](03-reliable-data-transfer-fundamentals.md)
- Module 01: [Delay, Loss, and Throughput](../01-foundations-of-networking/04-delay-loss-and-throughput.md) — you need propagation delay and round-trip time for the efficiency calculation here

## Motivation

Topic 3 built a *correct* reliable data transfer protocol — but "correct" and "efficient" are different goals, and stop-and-wait fails the second one badly on any link with meaningful propagation delay (which, per Module 01, includes almost every real long-distance internet path). This topic fixes that, and its solution — pipelining — is exactly what real TCP does, making this topic a direct bridge to Topics 5–6.

## Problem Statement

In Topic 3's stop-and-wait protocol, the sender transmits one piece of data, then sits **idle**, waiting for an ACK, before sending anything else. Consider a concrete, realistic example: a link with a one-way propagation delay of 15 milliseconds (not unusual for a long-distance path, per Module 01), and a data unit that takes negligible time to transmit compared to that delay. The sender transmits, then waits roughly one full round-trip time (30 ms) before the ACK comes back and it can send the *next* piece of data. If the link's actual bandwidth could support sending continuously, stop-and-wait is using only a tiny fraction of that capacity — most of the time, the sender is simply idle, waiting, while the link itself sits unused.

## Concept

### Pipelining: sending multiple pieces of data before waiting for any ACK

**Pipelining** fixes this directly: instead of waiting for each ACK before sending the next piece of data, the sender is allowed to have **multiple** unacknowledged pieces of data "in flight" at once, up to some limit (called a **window**).

```
Stop-and-wait:                    Pipelined:

Send 1                            Send 1, 2, 3, 4, 5 ── (all before any ACK arrives)
   │ (idle, waiting)                  │
   ▼                                  ▼
Receive ACK 1                     Receive ACK 1, 2, 3...  (as they trickle back)
   │                                  
   ▼                              (link stays busy the whole time, instead
Send 2                             of sitting idle between each send)
   │ (idle, waiting)
   ▼
...
```

This directly attacks the idle-time problem: as long as the window is large enough, the sender keeps transmitting continuously, and the link's actual capacity gets used, rather than being wasted waiting on each individual round trip.

### The new problem pipelining introduces

Allowing multiple unacknowledged pieces of data in flight reopens a question Topic 3's single-bit sequence number already answered for stop-and-wait, but which now needs a real answer: **if one specific piece of data among several in flight is lost or corrupted, what exactly should the sender do?** Does it resend *everything* sent since then, or only the specific piece that actually failed? This is where the two classic pipelined protocols diverge.

### Go-Back-N (GBN)

In **Go-Back-N**, the receiver only ever accepts data **strictly in order** — if piece #4 is lost but pieces #5, #6, #7 subsequently arrive, the receiver **discards** #5, #6, and #7 (even though they arrived intact), because it's only willing to accept the next expected piece in sequence. It sends what's called a **cumulative acknowledgment** — an ACK for piece N means "I have successfully received everything up through N, in order."

When the sender's timer for the oldest unacknowledged piece expires, it retransmits **every** currently-unacknowledged piece of data it sent — not just the one that was actually lost. This is where the protocol's name comes from: the sender goes *back* and resends starting from the lost piece, even for later pieces the receiver may have already received correctly (and then had to discard, per the rule above).

| Go-Back-N | Behavior |
|---|---|
| Receiver buffer needed | None — out-of-order arrivals are simply discarded, not stored |
| What gets retransmitted after one loss | Every unacknowledged piece from the lost one onward, even ones that arrived fine |
| Acknowledgment style | Cumulative (one ACK number confirms everything up to it) |

### Selective Repeat (SR)

**Selective Repeat** fixes GBN's main inefficiency: instead of discarding out-of-order arrivals, the receiver **buffers** them, and sends an **individual acknowledgment** for each specific piece of data it successfully receives — regardless of whether earlier pieces are still missing.

When the sender detects (via its own per-piece timer) that one specific piece was lost, it retransmits **only that specific piece** — not everything sent after it, since the receiver has likely already correctly buffered the later pieces and doesn't need them resent.

| Selective Repeat | Behavior |
|---|---|
| Receiver buffer needed | Yes — out-of-order arrivals are stored until the missing piece(s) fill the gap |
| What gets retransmitted after one loss | Only the specific lost piece |
| Acknowledgment style | Individual (one ACK per specific piece received) |

### The trade-off

| Dimension | Go-Back-N | Selective Repeat |
|---|---|---|
| **Receiver complexity** | Simple — no buffering of out-of-order data needed | More complex — must buffer and later reassemble out-of-order data |
| **Bandwidth efficiency after a single loss** | Worse — retransmits potentially many pieces of data that actually arrived fine | Better — retransmits only the specific lost piece |
| **Best suited for** | Links where losses are rare and the window is small (the retransmission penalty is small) | Links where losses are more frequent or the window is large (the retransmission penalty of GBN would otherwise be severe) |

Real TCP (Topic 6) uses a hybrid approach that leans conceptually closer to selective-repeat-style efficiency (via mechanisms like selective acknowledgments) while still using a cumulative-acknowledgment-style sequence numbering scheme at its core — a good example of a real, deployed protocol borrowing the best aspects of both classic approaches rather than being a pure implementation of either.

## Real-World Analogy

Go-Back-N is like a strict teacher collecting a stack of numbered homework pages one at a time in order: if page 4 is missing from the stack, they refuse to accept pages 5, 6, and 7 even if the student hands them over — they simply hand the whole stack of remaining pages back to be resubmitted starting from page 4, even though pages 5–7 were perfectly fine. Selective Repeat is like a more accommodating teacher who accepts pages 5, 6, and 7 out of order, sets them carefully aside, and asks only for the specific missing page 4 to be resubmitted — filing everything into the right order once it's all eventually collected.

## Advantages

- **Pipelining in general** dramatically improves link utilization on high-propagation-delay links compared to stop-and-wait, directly solving the efficiency problem this topic opened with.
- **Go-Back-N's** simplicity (no receiver-side buffering or reordering logic) makes it easier to implement correctly.
- **Selective Repeat's** targeted retransmission avoids wasting bandwidth resending data that already arrived successfully.

## Limitations / Failure Modes

- **Go-Back-N wastes significant bandwidth after a single loss** if the window is large — one lost piece near the start of a large window can force retransmission of many pieces that were never actually a problem.
- **Selective Repeat requires meaningfully more receiver-side complexity and memory** (buffering out-of-order arrivals), which is a real implementation cost, especially historically relevant when memory was a scarcer resource.
- **Both protocols still fundamentally depend on a correctly-chosen timeout value** (Topic 3's limitation carries over unchanged) — pipelining doesn't remove the difficulty of distinguishing "genuinely lost" from "merely delayed."

## Best Practices

- When reasoning about a pipelined protocol's efficiency, always calculate using real round-trip time and window size numbers (as this topic's opening example did) — "pipelining is more efficient" is true, but the *magnitude* of the improvement depends entirely on the specific delay and window size involved.
- When choosing (or evaluating) between GBN-style and SR-style retransmission behavior for a new protocol, weigh expected loss rate and window size explicitly — GBN's simplicity is a reasonable choice when losses are rare, SR's efficiency matters more as losses become more frequent or windows grow larger.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "Pipelining just means sending data faster." | Pipelining specifically means allowing multiple unacknowledged pieces of data in flight simultaneously, filling the round-trip-time "idle gap" that stop-and-wait wastes — it's about utilization of existing capacity, not raw sending speed. |
| "Go-Back-N and Selective Repeat differ only in how many pieces of data can be in flight." | Both use a similar windowing concept for how much can be in flight; the real difference is what happens to out-of-order data at the receiver (discarded vs. buffered) and how much gets retransmitted after a single loss (everything since vs. just the lost piece). |
| "Selective Repeat is strictly better, so Go-Back-N is obsolete." | Selective Repeat's efficiency advantage comes at the cost of real receiver-side buffering/reassembly complexity — Go-Back-N remains a reasonable, simpler choice when losses are infrequent enough that its retransmission inefficiency rarely matters in practice. |

## Interview Questions

1. **Q: Why is stop-and-wait inefficient specifically on links with high propagation delay, even if the link has plenty of bandwidth?**
   A: The sender sits idle for roughly one full round-trip time after each send, waiting for an ACK before sending anything else — on a high-propagation-delay link, that idle time dominates, so the link's actual bandwidth capacity goes largely unused regardless of how fast it could otherwise carry data.

2. **Q: When a single packet is lost, what does Go-Back-N do differently from Selective Repeat?**
   A: Go-Back-N retransmits every unacknowledged packet from the lost one onward, even ones that arrived successfully (because the receiver discards anything out of order). Selective Repeat retransmits only the specific lost packet, since the receiver buffers out-of-order arrivals instead of discarding them.

3. **Q: What receiver-side capability does Selective Repeat require that Go-Back-N does not?**
   A: The ability to buffer packets that arrive out of order (i.e., after a gap caused by an earlier lost packet) and later reassemble them into the correct order once the missing packet is retransmitted and received.

## Summary

- **Stop-and-wait** (Topic 3) wastes link capacity by idling for a full round-trip time after every single send — a real, calculable problem on high-propagation-delay links.
- **Pipelining** fixes this by allowing multiple unacknowledged pieces of data in flight at once, but requires a policy for what happens when one of them is lost.
- **Go-Back-N** discards out-of-order arrivals and retransmits everything from the lost packet onward (simple, less bandwidth-efficient after a loss).
- **Selective Repeat** buffers out-of-order arrivals and retransmits only the specific lost packet (more complex, more bandwidth-efficient after a loss).
- Real TCP (Topic 6) borrows ideas from both approaches rather than purely implementing either one.

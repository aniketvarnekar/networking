# TCP Congestion Control

## Learning Objectives

By the end of this section you should be able to:
- Explain why congestion control is necessary even when flow control (Topic 6) already exists
- Explain slow start and congestion avoidance, and why TCP's growth pattern differs between the two phases
- Explain the AIMD (Additive Increase, Multiplicative Decrease) principle and why it produces reasonably fair sharing among competing connections
- Explain how TCP infers "the network is congested" without any router explicitly telling it so

## Prerequisites

- [TCP Reliable Delivery and Flow Control](06-tcp-reliable-delivery-and-flow-control.md) — you need the flow-control/congestion-control distinction established there
- Module 01: [The Network Core](../01-foundations-of-networking/03-the-network-core-packet-vs-circuit-switching.md) — queuing, statistical multiplexing, and packet loss under contention

## Motivation

This topic closes the loop on one of the biggest ideas in this entire course: Module 01 established that packet switching's efficiency comes from statistical multiplexing, with no reserved capacity and no guarantee against congestion. TCP congestion control is the mechanism that actually makes millions of independent, uncoordinated TCP connections share that unreserved capacity in a way that (mostly) doesn't collapse under its own weight — arguably one of the most important pieces of engineering underlying the Internet's continued stability at massive scale.

## Problem Statement

Topic 6's flow control protects one specific receiver's buffer — but it says nothing about the shared network path in between. If every TCP connection selfishly sent as much data as its receiver's window would allow, with no regard for how many *other* connections were simultaneously competing for the same links and routers, congestion (Module 01, Topic 4's queuing delay, worsening into packet loss as router buffers overflow) would become severe and self-reinforcing: more loss triggers more retransmissions, adding still more traffic to an already-overloaded path. Something has to make each individual connection **self-limit** its own sending rate based on the shared network's actual condition — even though no single connection can directly observe how congested that shared network currently is.

## Concept

### Inferring congestion without being told directly

No router along a TCP connection's path explicitly messages the sender "you're causing congestion, slow down" (in the basic, classic design — some modern extensions do add limited explicit signaling, but the classic mechanism this topic covers does not rely on it). Instead, TCP infers congestion **indirectly**, primarily by treating **packet loss as a signal of congestion**: since Module 01 established that packet loss occurs when a router's buffer overflows under contention, a lost segment is treated as strong evidence that somewhere along the path, a link is currently oversubscribed.

This is a deliberately clever piece of design: it requires no cooperation or explicit signaling from routers at all — every router in the path can remain exactly as simple as Module 01 described (queue, forward, drop when full), and the *sender* does all the adaptive work, purely by watching its own loss/timeout behavior.

### The congestion window

TCP maintains a second window, separate from Topic 6's receive window, called the **congestion window (cwnd)** — the sender's own self-imposed estimate of how much data the *network* (not the receiver) can currently handle without becoming congested. The actual amount of data TCP is allowed to have in flight at any time is the **smaller** of the receive window (Topic 6, protecting the receiver) and the congestion window (this topic, protecting the network) — a clean, explicit combination of both concerns previously kept conceptually distinct.

### Slow start: probing cautiously at the beginning

When a new TCP connection begins (or resumes after a loss event), it has **no information at all** about how much capacity the network path can currently support. Rather than guessing aggressively and risking immediate, severe congestion, TCP starts with a small congestion window and grows it **exponentially** — roughly doubling it every round-trip time — for as long as segments continue to be acknowledged successfully. This phase is called **slow start** (a slightly misleading name — its *growth rate* is actually fast, exponential; the name refers to starting from a small, cautious initial value).

```
cwnd over time during slow start:

cwnd
 │                                    ● (loss detected — exit slow start)
 │                              ●
 │                        ●
 │                  ●
 │            ●
 │      ●
 │●
 └─────────────────────────────────────▶ time (round-trip times)
     (roughly doubling each RTT)
```

Slow start continues until either a loss is detected (treated as a signal the sender has now found, and slightly exceeded, the network's actual current capacity) or the congestion window reaches a threshold value, at which point TCP transitions into the next phase.

### Congestion avoidance: cautious, linear growth

Once past the initial slow-start phase, TCP switches to **congestion avoidance**: instead of continuing to double the congestion window each round-trip time, it now grows it only **linearly** (increasing by roughly one segment's worth per round-trip time) — a much more cautious rate of growth, appropriate now that the sender has some idea it's operating near the network's actual capacity rather than starting from complete uncertainty.

### AIMD: additive increase, multiplicative decrease

The overall pattern — cautious linear growth during normal operation, punctuated by a sharp, large drop whenever loss is detected — is called **AIMD (Additive Increase, Multiplicative Decrease)**:

- **Additive increase**: while things are going well (no loss), grow the congestion window by a small, fixed amount each round-trip time (this is the congestion-avoidance phase's linear growth).
- **Multiplicative decrease**: the moment loss is detected, cut the congestion window sharply — commonly by half — rather than reducing it gradually.

```
cwnd
 │        ╱╲              ╱╲
 │      ╱   ╲           ╱   ╲
 │    ╱      ╲        ╱      ╲
 │  ╱         ╲     ╱         ╲
 │╱            ╲__╱             ╲__...
 └─────────────────────────────────────▶ time
   (linear climb, then a sharp halving on each loss event — the
    characteristic "sawtooth" pattern of TCP congestion control)
```

This produces TCP's well-known **sawtooth** throughput pattern over time: a steady, cautious climb, followed by a sharp drop whenever the sender's own growing aggressiveness finally triggers a loss, followed by another steady climb — an ongoing, self-correcting probe of the network's actual, currently-available capacity, repeated indefinitely for the life of the connection.

### Why AIMD produces reasonably fair sharing

A remarkable emergent property of AIMD is that when multiple TCP connections share a single bottleneck link (Module 01, Topic 4), each independently running this same additive-increase/multiplicative-decrease logic with no coordination between them, their respective sending rates tend to **converge toward roughly equal shares** of the shared link's capacity over time — a connection that happens to be sending faster than another loses proportionally more from a multiplicative decrease (cutting a bigger number in half removes more than cutting a smaller number in half), while a connection with a smaller window keeps additively climbing at the same fixed rate as everyone else. This isn't a perfect or instantaneous fairness guarantee, but it's a genuinely elegant, decentralized approximation of fairness, achieved with zero central coordination — entirely consistent with Module 01's description of the Internet as a system with no central authority.

## Real-World Analogy

TCP congestion control is like merging cautiously onto a highway with unknown current traffic conditions: rather than accelerating to full speed immediately (which risks slamming into unexpectedly heavy traffic), you speed up cautiously but quickly at first (slow start), then, once you have some sense you're near the actual flow of traffic, you switch to gently, incrementally increasing your speed a little at a time (congestion avoidance) — and the moment you have to brake hard because traffic ahead is jammed (a loss event), you don't just tap the brakes, you slow down substantially before cautiously speeding back up again (multiplicative decrease, then additive increase). Every driver on the highway doing this same thing independently, with no traffic controller coordinating them, still tends to result in traffic flowing at a roughly fair, shared pace overall — not because anyone is enforcing it centrally, but because this individual driving strategy happens to produce that collective outcome.

## Advantages of TCP Congestion Control

- **Requires zero cooperation from routers** — the entire mechanism is implemented purely at the sender, inferring congestion indirectly from loss, consistent with keeping the network core simple (Module 01).
- **Self-correcting and adaptive** — it continuously re-probes the network's actual current capacity rather than relying on any fixed, pre-configured rate, adapting automatically as network conditions genuinely change over the life of a connection.
- **Emergent fairness among independent, uncoordinated connections**, without requiring any central coordinating authority — directly compatible with the Internet's decentralized nature (Module 01).

## Limitations / Failure Modes

- **Treating all loss as a congestion signal can be wrong** — on links with high inherent bit-error rates (some wireless links, Module 08) that lose packets due to corruption rather than congestion, classic TCP congestion control can unnecessarily throttle its sending rate even though the network isn't actually congested at all.
- **The sawtooth pattern means throughput is never perfectly steady** — even under otherwise ideal, stable network conditions, TCP's own congestion-avoidance behavior introduces a periodic climb-and-drop pattern by design.
- **Fairness is only approximate, and can be skewed** — connections with very different round-trip times, for instance, don't converge to exactly equal shares under naive AIMD, since a connection with a shorter round-trip time gets to run its additive-increase step more frequently in the same real amount of time.

## Best Practices

- When diagnosing throughput that seems to "sawtooth" or periodically dip, recognize this as potentially normal, expected TCP congestion-avoidance behavior rather than automatically assuming a network fault.
- When designing or evaluating a network with lossy, non-congestion-related packet loss (e.g., certain wireless scenarios, Module 08), be aware that classic loss-based TCP congestion control may under-perform — this is a known, real limitation, and part of the motivation behind more modern, refined congestion control algorithms that attempt to distinguish congestion-caused loss from corruption-caused loss.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "Congestion control and flow control are the same mechanism." | Congestion control protects the shared network from being overwhelmed by aggregate traffic (inferred from loss); flow control (Topic 6) protects one specific receiver's buffer (signaled via the receive window) — Topic 6 covers this distinction directly, and it's worth re-reading if this feels shaky. |
| "TCP grows its sending rate exponentially for the entire life of a connection." | Exponential growth (slow start) only happens at the very beginning (or right after a loss event, restarting the process) — once past the slow-start threshold, growth becomes linear (congestion avoidance), specifically to be more cautious once the sender has some sense of the network's actual capacity. |
| "A router tells TCP senders when the network is congested." | Classic TCP congestion control infers congestion purely from the sender's own observed packet loss — no explicit signal from routers is required, keeping the network core itself simple, per Module 01. |

## Interview Questions

1. **Q: How does TCP detect network congestion, given that routers don't explicitly tell it?**
   A: It infers congestion indirectly, primarily by treating packet loss as a signal that some router's buffer along the path has overflowed due to contention (Module 01) — no explicit cooperation from routers is required.

2. **Q: What's the difference between TCP's slow start and congestion avoidance phases?**
   A: Slow start grows the congestion window exponentially (roughly doubling each round-trip time), used at the very start of a connection when nothing is known about available capacity. Congestion avoidance grows it only linearly (a small, fixed increase per round-trip time), used once the sender has some estimate it's operating near the network's actual capacity, to probe further capacity more cautiously.

3. **Q: What does AIMD stand for, and why does it tend to produce fair sharing among competing connections with no central coordination?**
   A: Additive Increase, Multiplicative Decrease — the congestion window grows by a small fixed amount when things are going well, and is cut sharply (e.g., halved) on loss. Because a multiplicative decrease removes more from a connection currently sending faster than from one sending slower, while additive increase adds the same fixed amount to everyone, independently-run instances of this logic tend to converge toward comparable shares of a shared bottleneck link over time.

4. **Q: Why can classic TCP congestion control underperform on a lossy wireless link?**
   A: It treats all packet loss as a congestion signal and throttles its sending rate in response — but on a link where loss is actually caused by bit-corruption or interference (Module 08) rather than router-buffer overflow from contention, this throttling is an inappropriate reaction that reduces throughput without there being any actual congestion to relieve.

## Summary

- **Congestion control** protects the shared network (distinct from flow control's protection of the receiver, Topic 6), inferring congestion indirectly from observed packet loss, with no explicit cooperation from routers required.
- **Slow start** grows the congestion window exponentially at first; **congestion avoidance** grows it linearly once some estimate of available capacity exists — together producing TCP's overall **AIMD** (Additive Increase, Multiplicative Decrease) pattern and its characteristic sawtooth throughput graph.
- AIMD's asymmetric increase/decrease behavior produces reasonably fair, emergent sharing of a bottleneck link among many independent, uncoordinated TCP connections — a genuinely elegant example of decentralized behavior producing a globally reasonable outcome, fitting the Internet's overall decentralized design (Module 01).

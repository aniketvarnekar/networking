# Multiple Access Protocols

## Learning Objectives

By the end of this section you should be able to:
- Explain the multiple access problem precisely
- Describe the three broad families of solution: channel partitioning, random access, and taking turns
- Explain CSMA/CD's collision detection approach and why it's specifically suited to wired shared media

## Prerequisites

- [Link Layer Services and Error Detection](01-link-layer-services-and-error-detection.md)
- Module 01, Topic 3: [The Network Core: Packet Switching vs. Circuit Switching](../01-foundations-of-networking/03-the-network-core-packet-vs-circuit-switching.md) — statistical multiplexing's core idea reappears here at a different layer

## Motivation

This topic is a genuinely self-contained problem worth understanding on its own terms: how do multiple devices, physically sharing one communication medium, take turns using it without constant, wasteful interference? It's also a direct, practical continuation of Module 01's statistical multiplexing idea, applied one layer down and at a much smaller physical scale.

## Problem Statement

Many link-layer technologies involve multiple devices sharing a single physical medium — a single length of cable (classic Ethernet), or a shared radio frequency band (Wi-Fi, Module 08). If two devices transmit onto that shared medium at the same time, their signals **interfere** with each other (a **collision**), typically corrupting both transmissions so that neither is received correctly. Something has to coordinate *when* each device is allowed to transmit, to keep this problem manageable.

## Concept

### Three broad families of solution

| Family | Core idea | Trade-off |
|---|---|---|
| **Channel partitioning** | Divide the shared medium's capacity into fixed portions (by time, frequency, or code) and permanently assign one portion to each device | Simple, collision-free by design, but wastes capacity when a device with an assigned portion has nothing to send — directly analogous to Module 01's circuit-switching inefficiency under bursty traffic |
| **Random access** | Let any device transmit whenever it has data, but include a mechanism to detect and recover from the resulting occasional collisions | Efficient when traffic is bursty and unpredictable (most real traffic, per Module 01), at the cost of some capacity lost to actual collisions and their recovery |
| **Taking turns** | Devices take turns transmitting in some agreed, rotating order (e.g., passing a "token" that grants permission to transmit) | Avoids both channel-partitioning's waste and random access's collisions, but requires additional coordination overhead and can be more complex to manage, especially if a device fails while "holding the turn" |

This is, at heart, exactly the same underlying tension Module 01, Topic 3 introduced between circuit switching (fixed, guaranteed, but wasteful under bursty demand) and packet switching (efficient, but with no guarantee and real contention) — reappearing here as a link-layer-specific instance of the same general problem, at the scale of "who gets to use this one shared wire/channel right now" instead of "who gets to use this one shared network link right now."

### Random access in more detail: CSMA/CD

The most historically important random-access approach for wired shared media is **CSMA/CD (Carrier Sense Multiple Access with Collision Detection)** — the approach classic (non-switched) Ethernet used:

- **Carrier sense**: before transmitting, a device first **listens** to the shared medium; if it's already busy (someone else is transmitting), the device waits.
- **Multiple access**: any device may attempt to transmit once it senses the medium is idle — no fixed, pre-assigned schedule (unlike channel partitioning).
- **Collision detection**: **while transmitting**, a device continues listening to the medium; if it detects that its own transmission has collided with someone else's (their combined signal doesn't match what it expects from just its own transmission), it immediately **stops transmitting** and (after a randomized waiting period, to reduce the chance of an immediate repeat collision with the same other device) tries again later.

```
Device wants to transmit
        │
        ▼
   Sense the medium: is it currently busy?
        │
   ┌────┴────┐
  Busy       Idle
   │           │
  Wait      Begin transmitting, while
             CONTINUING to listen
                   │
             ┌─────┴─────┐
         Collision      No collision
         detected        detected
             │               │
      Stop immediately,   Finish
      wait a random        transmitting
      backoff period,       normally
      then retry
```

Detecting a collision **while still transmitting**, rather than only discovering it afterward, is specifically what makes this approach efficient on a wired medium: a device wastes only a small amount of time (up to the point it notices the collision and stops) rather than transmitting its entire frame uselessly before finding out it collided.

### Why wireless links need a different approach (previewed here, covered fully in Module 08)

CSMA/CD's collision-*detection* relies on a device being able to listen to the shared medium *while simultaneously transmitting on it* and reliably notice a collision — this works reasonably well on a wired medium, but is considerably harder on a wireless one, where a device's own transmission can overwhelm its own receiver's ability to simultaneously listen for other, potentially much weaker, competing signals (and where a further complication, the "hidden terminal problem," means two devices might not even be able to hear each other at all, despite both being able to reach a shared access point). This is exactly why Module 08's Wi-Fi topic introduces a related but distinct approach — collision *avoidance* rather than collision *detection* — and this topic's brief flag here is meant to make that distinction feel motivated, not arbitrary, once you reach it.

## Real-World Analogy

Channel partitioning is like a shared meeting room with a strict, permanently fixed schedule — each department gets exactly 9:00–9:30 every day, whether or not they actually have anything to discuss that day, wasting the slot on days they don't. Random access (CSMA/CD) is like a shared conversation at a dinner table with an informal but effective norm: listen before speaking, and if you start talking at the exact same moment as someone else, both of you immediately notice the overlap, stop, and — after each waiting a random, differently-lengthed moment (specifically to avoid both jumping back in at exactly the same instant again) — one of you tries again. Taking-turns protocols are like passing a single physical "speaking token" around the table in a fixed order — nobody talks over anybody else, but everyone has to wait for their turn even if they have nothing to say, and if whoever's currently holding the token gets distracted or leaves, the whole system needs a way to recover.

## Advantages and Disadvantages

| | Channel partitioning | Random access (CSMA/CD) | Taking turns |
|---|---|---|---|
| **Advantage** | Simple, collision-free by design | Efficient for bursty, unpredictable traffic (most real traffic) | No collisions, no fixed waste on idle devices |
| **Disadvantage** | Wastes capacity on idle assigned devices | Some capacity lost to actual collisions and recovery | Coordination overhead; a stalled or failed device holding "the turn" can disrupt the whole scheme |

## Best Practices

- When evaluating a multiple-access scheme for a new shared-medium technology, match the choice to the expected traffic pattern (predictable and steady favors channel partitioning; bursty and unpredictable, per Module 01, favors random access) rather than defaulting to one approach out of familiarity.
- Recognize CSMA/CD's collision-detection reliance on being able to listen while transmitting as a wired-medium-specific assumption — a flag worth remembering explicitly before Module 08 explains why wireless needs something different.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "Multiple access protocols exist only for wireless networks." | The multiple access problem (many devices sharing one physical medium) applies just as much to classic wired shared media (like original, non-switched Ethernet) — CSMA/CD was specifically designed for a wired context. |
| "CSMA/CD prevents collisions from ever happening." | It doesn't prevent collisions — it detects them quickly once they occur (by continuing to listen while transmitting) and recovers via a randomized retry, minimizing wasted time rather than eliminating collisions outright. |
| "Channel partitioning is always worse than random access." | Channel partitioning avoids collisions entirely and is a perfectly reasonable choice when traffic per device is steady and predictable — its weakness (wasted capacity on idle assigned slots) specifically matters for bursty traffic, not universally. |

## Interview Questions

1. **Q: What are the three broad families of multiple access protocol, and what's the core trade-off between them?**
   A: Channel partitioning (fixed, collision-free, but wasteful under bursty/idle traffic), random access (efficient for bursty traffic, but with real collision/recovery cost), and taking turns (avoids both collisions and fixed waste, but adds coordination overhead and a dependency on smooth hand-off between devices).

2. **Q: How does CSMA/CD minimize the cost of a collision, compared to simply detecting it after the fact?**
   A: A transmitting device continues listening to the medium while it transmits, so it can detect a collision and immediately stop, wasting only a small amount of time — rather than transmitting an entire frame uselessly before later discovering it collided.

3. **Q: Why doesn't CSMA/CD's exact approach translate directly to wireless links?**
   A: Collision detection requires a device to reliably listen to the medium while simultaneously transmitting on it — on a wireless link, a device's own transmission can overwhelm its ability to hear other, weaker signals at the same time, and the hidden terminal problem (two devices unable to hear each other despite both reaching a shared access point) further complicates direct collision detection — motivating Module 08's different, collision-avoidance-based approach for Wi-Fi.

## Summary

- The **multiple access problem** — coordinating many devices sharing one physical medium — has three broad families of solution: **channel partitioning** (fixed, wasteful under bursty traffic), **random access** (efficient for bursty traffic, with real collision cost), and **taking turns** (no collisions or fixed waste, but coordination overhead).
- **CSMA/CD** (classic wired Ethernet's random-access approach) senses the medium before transmitting and detects collisions *while* transmitting, minimizing wasted time via immediate stop-and-randomized-retry.
- Wireless links need a related but distinct approach (previewed here, covered fully in Module 08), since CSMA/CD's assumption of listening-while-transmitting doesn't hold as cleanly over radio.

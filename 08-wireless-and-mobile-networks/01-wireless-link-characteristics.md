# Wireless Link Characteristics

## Learning Objectives

By the end of this section you should be able to:
- Explain attenuation, interference, and multipath propagation as three distinct causes of wireless signal degradation
- Explain the hidden terminal problem precisely, and why it doesn't have a wired equivalent
- Explain why these characteristics, together, mean wireless links generally have meaningfully higher error rates than wired links

## Prerequisites

- Module 07, Topic 2: [Multiple Access Protocols](../07-link-layer-and-lans/02-multiple-access-protocols.md) — this topic directly follows up on that topic's closing note about wireless
- Module 01, Topic 2: [The Network Edge and Access Networks](../01-foundations-of-networking/02-the-network-edge-and-access-networks.md) — unguided media were introduced there

## Motivation

Module 07 was built almost entirely around wired assumptions — a signal travels along a solid, physically bounded medium (Module 01's "guided media"), reasonably shielded from outside interference. Wireless links break several of those assumptions simultaneously, and understanding exactly how is necessary before Topics 2–3's real protocols (Wi-Fi, cellular) will make sense as anything other than an arbitrary list of extra rules.

## Problem Statement

A signal traveling through open air (an "unguided medium," Module 01) is subject to physical effects a signal confined to a copper wire or fiber-optic cable simply doesn't experience in the same way. Understanding these effects precisely — not just "wireless is less reliable" vaguely — is what actually motivates the specific engineering choices Topics 2–3 make.

## Concept

### Three distinct causes of wireless signal degradation

| Effect | What it is | Why it happens |
|---|---|---|
| **Attenuation** | Signal strength weakens as it travels farther from the transmitter | Radio energy spreads out and dissipates over distance — the same fundamental reason a shout gets quieter the farther away you are |
| **Interference** | Other radio sources (other devices, other networks, non-networking equipment like microwave ovens on certain frequencies) add unwanted energy on top of the intended signal | Radio spectrum, especially unlicensed bands (Module 01, Topic 2's Wi-Fi discussion), is shared among many uncoordinated sources simultaneously |
| **Multipath propagation** | Parts of the same transmitted signal arrive at the receiver via multiple different physical paths (direct line-of-sight, plus reflections off walls, furniture, buildings), each path having a slightly different length, causing the copies to arrive at slightly different times and interfere with each other | Radio waves reflect off physical objects in the environment in ways a signal confined to a wire never has occasion to |

These three effects, together, are exactly why a wireless link (Module 01, Topic 2's access-network discussion) generally has a meaningfully higher raw bit-error rate than a comparable wired link — not because wireless engineering is somehow worse, but because the underlying physical medium (open air, shared and reflective) is genuinely more hostile than a shielded, dedicated wire.

### The hidden terminal problem

Beyond raw signal degradation, wireless multiple access (previewed in Module 07, Topic 2) faces a structural problem wired shared media don't have: two devices, both able to reach a common access point, may **not be able to hear each other at all**, due to distance or an obstruction between them specifically (even though each can hear the access point fine).

```
      Device A                Access Point               Device B

        📡 ─────── can hear ────────▶ 📡 ◀──── can hear ─────── 📡

        📡 ─────────────── CANNOT hear each other ─────────────▶ 📡
                    (e.g., a wall between them, or too far apart)
```

If Device A senses the medium (Module 07, Topic 2's carrier sense) and hears nothing, it assumes it's safe to transmit — but Device B might be transmitting to the access point *at that exact same moment*, entirely undetected by Device A, since A can't hear B directly at all. The two transmissions collide **at the access point** even though neither sending device could have known, from its own listening, that a collision was about to happen. This is precisely why Module 07, Topic 2 flagged that CSMA/CD's "listen while transmitting, detect the collision yourself" approach doesn't translate cleanly to wireless: a wireless device's own carrier-sensing simply cannot reliably detect this specific kind of collision, since the interference happens somewhere else (at the access point), not somewhere the transmitting device itself could have observed.

## Real-World Analogy

Attenuation is like a shouted conversation getting harder to hear the farther apart two people stand. Interference is like trying to hold that same conversation in a crowded room full of other people also talking loudly at the same time, on top of your own conversation. Multipath propagation is like shouting in a large, echoing hall, where your own voice bounces off multiple walls and arrives back at the listener slightly staggered, garbling the original sound. The hidden terminal problem is like two people, each able to hear and be heard by a mutual friend standing exactly between them, but too far apart (or with a thick wall between them) to hear each other directly at all — each one might reasonably start talking to that mutual friend at the same moment, having no way to know the other was about to do the exact same thing, and their words collide only in the friend's ears, not in either speaker's own.

## Advantages of Understanding These Characteristics Precisely

- **Explains, rather than merely asserts, why wireless protocols (Topics 2–3) look meaningfully different from wired ones (Module 07)** — every specific design choice in Wi-Fi and cellular protocols traces back to one or more of these physical realities.
- **Gives you a genuinely useful diagnostic framework** for real wireless connectivity problems — "is this attenuation (too far/too many walls), interference (a crowded spectrum), multipath (a particularly reflective environment), or a hidden-terminal-style scenario?" is a far more useful starting question than "why is my Wi-Fi bad."

## Limitations

- **These effects can't be fully engineered away, only mitigated** — no amount of clever protocol design (Topics 2–3) eliminates attenuation, interference, or multipath at the physical level; protocols can only adapt to, tolerate, or work around them (e.g., through error correction, retransmission, or smarter access schemes).
- **The hidden terminal problem specifically cannot be solved by a transmitting device acting alone** — since the problem is fundamentally about what a *third party* (the access point) experiences, not something the transmitting device's own listening can ever directly detect; a real solution requires the access point or a coordination mechanism to be involved, which is exactly what Topic 2's Wi-Fi protocol provides.

## Best Practices

- When troubleshooting real wireless performance issues, systematically consider each of the three degradation causes separately (distance for attenuation, competing devices/networks for interference, physical environment for multipath) rather than treating "bad Wi-Fi" as one undifferentiated problem.
- When designing a wireless deployment, recognize that simply increasing transmit power addresses attenuation but does nothing for interference or multipath, and can even worsen interference for neighboring networks — a genuine, non-obvious trade-off worth knowing in advance.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "Wireless links are just 'lower quality' wired links." | The specific physical causes (attenuation, interference, multipath) are qualitatively different from anything a wired link experiences — it's not a matter of degree on the same scale, but genuinely different physical phenomena requiring genuinely different engineering responses. |
| "The hidden terminal problem happens because a device isn't listening carefully enough before transmitting." | It happens regardless of how carefully a device listens — the fundamental issue is that the colliding signals never reach the transmitting device's own receiver at all; there's nothing for it to detect, no matter how carefully it senses the medium. |
| "Increasing a wireless access point's transmit power always improves reliability." | It can help with attenuation (reaching farther), but does nothing for multipath propagation, and can actively worsen interference for both the access point's own network and any neighboring wireless networks sharing the same spectrum. |

## Interview Questions

1. **Q: What are the three main physical causes of wireless signal degradation, and how do they differ?**
   A: Attenuation (signal weakening with distance), interference (other radio sources adding unwanted energy), and multipath propagation (the same signal arriving via multiple reflected paths at slightly different times, causing self-interference) — three distinct physical phenomena, not different degrees of the same one.

2. **Q: What is the hidden terminal problem, and why can't a transmitting device solve it just by listening more carefully before transmitting?**
   A: It occurs when two devices can each reach a common access point but can't hear each other directly (due to distance or an obstruction); each may transmit believing the medium is clear, and their signals collide only at the access point — a location neither transmitting device's own listening can ever observe, no matter how carefully it senses the medium.

3. **Q: Why doesn't CSMA/CD (Module 07, Topic 2) translate directly to a wireless setting?**
   A: CSMA/CD relies on a device detecting a collision by listening to the medium while transmitting; on a wireless link, a device's own transmission can overwhelm its ability to hear a competing signal, and the hidden terminal problem means a relevant collision may occur somewhere (the access point) the transmitting device can't observe at all.

## Summary

- Wireless links suffer from three distinct physical degradation effects — **attenuation**, **interference**, and **multipath propagation** — none of which have a direct equivalent on a wired link.
- The **hidden terminal problem** means two devices can collide at a shared access point without either one being able to detect this themselves, since they can't hear each other directly.
- Together, these characteristics explain why wireless protocols (Topics 2–3) require meaningfully different engineering approaches than the wired protocols covered in Module 07.

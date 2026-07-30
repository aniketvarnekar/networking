# Link Layer Services and Error Detection

## Learning Objectives

By the end of this section you should be able to:
- List what the link layer provides on top of the physical layer
- Explain framing and why it's necessary
- Explain how a simple checksum-style error-detection scheme (like CRC, conceptually) works and what it can and can't catch

## Prerequisites

- Module 01, Topic 5: [Protocol Layers and Encapsulation](../01-foundations-of-networking/05-protocol-layers-and-encapsulation.md)
- Module 05, Topic 1: [Network Layer Overview: Forwarding vs. Routing](../05-network-layer-data-plane/01-network-layer-overview-forwarding-vs-routing.md)

## Motivation

Every layer above this one (Modules 02–06) has quietly assumed that data crossing a single physical hop just... works. This module finally looks at that single hop directly — and this topic specifically establishes the vocabulary (framing, error detection) that Topics 2–5 all build on.

## Problem Statement

The physical layer (briefly mentioned in Module 01, Topic 5, and not covered in depth in this course) is only concerned with transmitting raw bits across a physical medium — it has no concept of grouping those bits into any meaningful unit, and no way to know if any of those bits were corrupted in transit (by electrical interference, signal degradation, or radio noise). The link layer sits directly above it and has to solve both problems for a single hop, before the network layer (Module 05) above can do anything meaningful with the data.

## Concept

### What the link layer provides

| Service | What it means |
|---|---|
| **Framing** | Grouping a stream of raw bits into discrete units (**frames**), each carrying its own header/trailer — the link-layer equivalent of Module 01's encapsulation, one layer down from the network-layer datagram it carries |
| **Link access / medium access control** | Deciding *when* a device is allowed to actually transmit on a shared medium (fully covered in Topic 2) |
| **Reliable delivery (on some link types)** | Some link-layer technologies (particularly certain wireless links, Module 08) implement their own hop-by-hop error recovery, given that a single wireless hop can be considerably more error-prone than a wired one — though many wired link types (like Ethernet, Topic 3) don't bother, relying on higher layers (Module 03's TCP) to handle end-to-end reliability instead |
| **Error detection** | Letting the receiving end of a single hop detect (not necessarily correct) whether the frame's bits were corrupted in transit |

### Framing

A frame wraps whatever the network layer handed it (a datagram, Module 05) with its own link-layer header (and often a trailer) — exactly Module 01's encapsulation diagram, at the specific layer boundary between network and link. The header typically includes link-layer addressing (Topic 3's Ethernet/MAC addresses) and enough information for the receiver to know where the frame begins and ends within the raw stream of bits arriving on the physical medium.

### Error detection: catching corruption on a single hop

Because a single physical/wireless hop can introduce bit errors (electrical noise, radio interference), the link layer typically includes some form of **error-detection code** — conceptually similar in spirit to Module 03's UDP/TCP checksums, but computed and checked independently at **every single hop**, rather than only end-to-end.

A widely-used, more robust scheme than a simple checksum is **CRC (Cyclic Redundancy Check)**: the sender computes a value based on treating the frame's bits as a large binary number and performing a specific polynomial-division-style calculation, appending the remainder to the frame; the receiver performs the same calculation and checks whether the result matches what's expected. CRC is significantly better than a simple summed checksum at detecting realistic patterns of transmission errors (particularly clusters of consecutive bit errors, called burst errors, which are common in real physical transmission and which simpler checksums can sometimes fail to catch) — though, like any error-detection code, it can only **detect**, not automatically correct, an error; a frame that fails its check is typically simply discarded at that hop.

```
Frame:  [ Link-layer header | Network-layer datagram (payload) | CRC/trailer ]

Receiver:  recompute the CRC over the received frame's contents
           │
           ▼
   Does it match the CRC value the frame itself carries?
           │
     ┌─────┴─────┐
    Yes           No
     │             │
  Accept       Discard (this specific link's error-detection job
  the frame     is done; recovery, if any, is a HIGHER layer's
                 concern, e.g., a lost frame simply becomes a
                 lost datagram that Module 03's TCP would need
                 to detect and retransmit end-to-end)
```

## Real-World Analogy

Framing is like putting each individual letter you write into its own sealed envelope with a clear "start here, end here" boundary, rather than mailing an undifferentiated, continuous scroll of handwriting and hoping the recipient can figure out where one letter ends and the next begins — directly echoing the exact problem Module 03, Topic 3 demonstrated for TCP's byte stream, just one layer further down, and solved here systematically for every single hop rather than left to individual applications. A CRC-style error-detection code is like including a specific, cleverly-calculated "checksum digit" on a shipping label, computed from the package's actual declared contents; if a warehouse worker recomputes that digit from what actually arrived and it doesn't match the label, they know *something* was altered or damaged in transit — without necessarily being able to tell exactly what, or fix it themselves — so the safest thing to do is simply refuse the package rather than risk delivering something known to be wrong.

## Advantages of This Design

- **Framing and error detection are handled independently at every single hop**, catching corruption close to where it actually occurred, rather than only being discoverable much later, end-to-end.
- **CRC-style checks are computationally cheap relative to how effectively they catch realistic error patterns** (especially burst errors), a good practical engineering trade-off for something that must run on every single frame, at every single hop, across an entire network.

## Limitations

- **Error detection, not correction** — a link layer that detects a corrupted frame typically just discards it; recovering the lost data (if that matters to the application) is left to a higher layer (Module 03's TCP, if the application needs guaranteed delivery) unless the specific link-layer technology also separately implements its own retransmission (as some wireless link types do, Module 08).
- **Per-hop error checking doesn't guarantee end-to-end correctness on its own** — Module 03's transport-layer checksums exist precisely because relying solely on link-layer checks at each hop wouldn't, by itself, protect against every possible source of corruption across the whole end-to-end path (e.g., corruption introduced by a router's own internal processing, not just the physical link itself).

## Best Practices

- When designing or reasoning about a new link-layer technology, treat framing and error detection as two clearly separate, both-necessary concerns — one defines where a unit of data begins/ends, the other tells you whether to trust its contents.
- Don't assume link-layer error detection removes the need for transport-layer reliability (Module 03) — they operate at different scopes (single hop vs. full end-to-end path) and both exist for good, non-overlapping reasons.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "Link-layer error detection means data can never arrive corrupted at the application." | It only guarantees that a single hop's *own* introduced errors are usually caught and the frame discarded — it says nothing about corruption introduced elsewhere in the end-to-end path, which is exactly why transport-layer checksums (Module 03) also exist. |
| "A CRC failing means the receiver can figure out which bits were wrong and fix them." | CRC (like most error-detection codes) only detects that *something* doesn't match — it doesn't identify or correct the specific corrupted bits; the standard response is simply to discard the frame. |
| "Framing is only necessary for wireless links, not wired ones." | Every link-layer technology needs framing, regardless of medium — the physical layer beneath any link type transmits raw bits with no inherent concept of where one unit of data ends and the next begins. |

## Interview Questions

1. **Q: What does framing solve, and why is it necessary at the link layer specifically?**
   A: It groups a continuous stream of raw bits (which the physical layer has no concept of dividing) into discrete units with clear boundaries, adding a link-layer header (and often a trailer) — necessary because nothing below the link layer has any notion of where one meaningful unit of data ends and another begins.

2. **Q: What is CRC, and what's its key advantage over a simpler checksum for link-layer error detection?**
   A: A Cyclic Redundancy Check — a polynomial-division-based calculation appended to a frame, recomputed and compared by the receiver. It's notably better than simpler checksums at catching burst errors (clusters of consecutive corrupted bits), a common real pattern in physical transmission errors.

3. **Q: If a link layer already performs error detection at every hop, why does TCP (Module 03) still need its own end-to-end checksum?**
   A: Link-layer checks only catch errors introduced on that specific hop's physical medium; they don't protect against corruption introduced elsewhere along the full end-to-end path (e.g., inside a router's own processing) — an end-to-end, transport-layer check covers the whole path a link-layer check alone cannot.

## Summary

- The link layer adds **framing** (grouping raw bits into discrete units with headers/trailers) and **error detection** (catching, though not correcting, corruption on a single hop) on top of the physical layer's raw bit transmission.
- **CRC** is a robust, widely-used error-detection scheme, particularly effective against burst errors, though — like all error-detection codes — it only detects, never automatically corrects, corruption.
- Per-hop link-layer error checking and end-to-end transport-layer checking (Module 03) serve different scopes and both remain necessary.

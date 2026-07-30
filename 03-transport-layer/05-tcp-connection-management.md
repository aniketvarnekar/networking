# TCP Connection Management

## Learning Objectives

By the end of this section you should be able to:
- Explain every field in a TCP segment header and what it's used for
- Trace the three-way handshake step by step and explain why exactly three steps (not two, not four) are needed
- Trace TCP's connection teardown process
- Explain why TCP is called "connection-oriented" given that the network layer beneath it has no concept of a connection at all

## Prerequisites

- [Transport Services, Multiplexing, and Demultiplexing](01-transport-services-multiplexing-and-demultiplexing.md)
- [Reliable Data Transfer: Fundamentals](03-reliable-data-transfer-fundamentals.md)

## Motivation

Everything from Topics 3–4 was general theory about building reliability over an unreliable channel. This topic and the next two apply that theory to one real, specific, enormously important protocol: TCP. Connection management specifically is the part of TCP that has no real analog in Topics 3–4's theory — it's the part of TCP dealing with a question those topics never had to ask: how do two hosts, with no prior contact, agree to *start* and later *cleanly end* a reliable data exchange?

## Problem Statement

Topics 3–4 assumed a sender and receiver were already both ready and both aware a data exchange was happening. In reality, a TCP client wants to establish a connection with a server that has no idea, in advance, that this specific client is about to contact it. Both sides need to agree on: that a connection is starting, and — since Topic 3 established that sequence numbers are essential for reliability — what **initial sequence number** each side will start counting from. Note this initial sequence number is deliberately *not* simply zero for every new connection (partly for basic protection against confusion with segments from a prior, already-closed connection between the same two endpoints).

## Concept

### The TCP segment structure

```
 0                             16                            31
┌─────────────────────────────┬─────────────────────────────┐
│         Source Port          │       Destination Port       │
├─────────────────────────────┴─────────────────────────────┤
│                      Sequence Number                         │
├───────────────────────────────────────────────────────────┤
│                   Acknowledgment Number                      │
├────────┬────────┬─────────────────────────────────────────┤
│ Header │ Flags  │              Receive Window                │
│ Length │(SYN,ACK,│                                            │
│        │FIN, etc)│                                            │
├─────────────────────────────┬─────────────────────────────┤
│           Checksum            │        Urgent Pointer         │
├───────────────────────────────────────────────────────────┤
│                     Options (variable length)                 │
├───────────────────────────────────────────────────────────┤
│                        Application Data                       │
└───────────────────────────────────────────────────────────┘
```

| Field | Purpose |
|---|---|
| **Source / destination port** | Process-to-process addressing (Topic 1) |
| **Sequence number** | Identifies the position, in bytes, of this segment's data within the overall byte stream — the mechanism Topic 3–4's abstract "sequence numbers" become concretely |
| **Acknowledgment number** | The next byte the receiver expects — TCP uses **cumulative acknowledgments** (Topic 4's Go-Back-N-style ACK semantics) |
| **Flags** | Single-bit control flags including **SYN** (synchronize — used to establish a connection), **ACK** (this segment's acknowledgment field is valid), **FIN** (finish — used to close a connection), **RST** (reset — abruptly abort a connection) |
| **Receive window** | Used for flow control (Topic 6) — how much more data the receiver is currently willing to accept |
| **Checksum** | Error detection, conceptually identical in purpose to UDP's (Topic 2) |

### The three-way handshake

Before any application data can be exchanged, TCP requires an explicit setup exchange called the **three-way handshake**:

```
Client                                              Server
   │                                                    │
   │───── SYN, seq = x ────────────────────────────────▶│  "I'd like to connect;
   │                                                    │   my starting sequence
   │                                                    │   number is x"
   │                                                    │
   │◀──── SYN, ACK, seq = y, ack = x+1 ─────────────────│  "Acknowledged; my own
   │                                                    │   starting sequence
   │                                                    │   number is y"
   │                                                    │
   │───── ACK, ack = y+1 ───────────────────────────────▶│  "Acknowledged; let's
   │                                                    │   begin sending data"
   ▼                                                    ▼
Connection established — application data can now flow in both directions
```

**Why exactly three steps, not two:** A two-way exchange (client sends SYN, server sends SYN-ACK) would let the *server* confirm it heard the client, but the *client's* acknowledgment of the server's own initial sequence number would have nowhere to go — the server would have no confirmation that its own SYN-ACK was received before starting to send data assuming the client is ready. The third step is what gives the server that confirmation, ensuring **both** sides have exchanged and acknowledged an initial sequence number before either commits to treating the connection as fully open. This ties directly back to Topic 3's principle: an acknowledgment is only meaningful once the thing being acknowledged is itself confirmed to have been received — the three-way handshake is exactly enough exchanges to establish that in both directions.

This handshake exchange costs **one full round-trip time** before any application data can be sent — the exact overhead Module 02's HTTP topic referenced when explaining why persistent connections (reusing one already-established TCP connection for multiple requests) matter, and part of the motivation behind HTTP/3's use of QUIC (Module 02, Topic 2), which reduces this setup cost.

### Connection teardown

Closing a TCP connection is also an explicit exchange, using the **FIN** flag, and — because TCP connections are actually **full-duplex** (data can flow independently in both directions) — each direction is closed somewhat independently:

```
Client                                              Server
   │───── FIN ──────────────────────────────────────────▶│  "I'm done sending"
   │◀──── ACK ────────────────────────────────────────────│
   │                                                       │  (server can still send
   │                                                       │   data to the client here,
   │                                                       │   if it has more)
   │◀──── FIN ─────────────────────────────────────────────│  "I'm done sending too"
   │───── ACK ──────────────────────────────────────────▶│
   ▼                                                       ▼
Connection fully closed
```

Each side independently signals "I have no more data to send" via its own FIN, and the connection is only fully closed once both directions have been closed this way — reflecting that a TCP connection is really two independent, simultaneous data streams (client-to-server and server-to-client) sharing the same connection state.

### Why "connection-oriented" is a transport-layer illusion

It's worth being explicit about something Module 01's layering discussion sets up perfectly: the network layer beneath TCP (Module 05) has **no concept of a connection at all** — every IP packet is forwarded independently, with no memory of any previous packet. TCP's "connection" is **entirely a transport-layer construct**, maintained purely as state kept by the two communicating end systems themselves (tracking sequence numbers, acknowledgment numbers, window sizes) — the network in between is exactly as connectionless and packet-switched (Module 01) for a TCP conversation as it is for a UDP one. This is precisely why the phrase "connection-oriented" describes a **service** the transport layer provides to applications, not a property of the underlying network.

## Real-World Analogy

The three-way handshake is like two people confirming a phone call is actually connected before starting to talk over each other: "Hello, can you hear me?" (SYN) → "Yes, I can hear you, can you hear me?" (SYN-ACK) → "Yes, I can hear you too, go ahead" (ACK) — only after this brief three-step exchange does either party start saying anything that actually matters, because before it, neither could be sure the other was truly listening. Connection teardown is like each person separately saying "I'm done talking" and having the other briefly confirm they heard that — but either person can keep talking until *they* say they're done, even after the other has already said so, matching TCP's independent, full-duplex closing of each direction.

## Advantages of This Design

- **Mutual confirmation before data exchange** — neither side commits to a connection, or its associated initial sequence number, without confirmation the other side received and acknowledged it too.
- **Graceful, explicit teardown** — both sides get a clear, unambiguous signal that the other has finished, rather than needing to guess when a conversation has ended.
- **State lives only at the endpoints** — consistent with the network layer's simplicity (Module 05), the "connection" is a lightweight bookkeeping construct at just two hosts, not something the network core needs to track or support in any special way.

## Limitations / Failure Modes

- **The handshake costs a full round-trip time before any data flows** — a real, measurable cost for short-lived connections, which is exactly why techniques like HTTP persistent connections (Module 02) and newer protocols like QUIC (Module 01's history topic) exist to reduce or avoid repeating this cost.
- **A half-open or abruptly-terminated connection** (e.g., one side crashes without sending a FIN) can leave the other side holding connection state it doesn't realize is now meaningless — TCP includes other mechanisms (like keepalive probes, outside this course's core scope) to eventually detect and clean this up.
- **The three-way handshake itself is a known target for a class of denial-of-service attack** (a flood of SYNs with no intention of completing the handshake, exhausting a server's half-open-connection resources) — covered conceptually in Module 09.

## Best Practices

- When designing or debugging any protocol requiring mutual setup confirmation, ask whether two exchanges are actually sufficient (rarely, since one side's final acknowledgment usually has nowhere to go without a third step) — TCP's three-step reasoning generalizes to other mutual-confirmation problems.
- Recognize connection setup cost as a real, avoidable overhead for very short-lived exchanges — this is precisely the trade-off consideration behind choosing UDP (Topic 2) or connection-reuse strategies for latency-sensitive, short-message applications.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "TCP's connection exists inside the network, and routers are aware of it." | The connection is purely transport-layer state kept at the two end systems; routers (network layer, Module 05) forward each IP packet independently with no awareness of TCP connections at all. |
| "A two-way handshake (SYN, then SYN-ACK) would be just as safe as three." | Without the third step, the server has no confirmation that the client actually received and acknowledged the server's own initial sequence number before the server might start sending data, risking the two sides being out of sync about what's been confirmed. |
| "Closing a TCP connection happens in one shared step for both directions." | TCP connections are full-duplex; each direction is closed independently via its own FIN/ACK exchange, since one side may still have data left to send even after the other has said it's finished. |

## Interview Questions

1. **Q: Why does TCP's handshake require exactly three steps rather than two?**
   A: Two steps (SYN, then SYN-ACK) would let the server confirm receipt of the client's SYN, but would leave the server without confirmation that the client received and acknowledged the server's own initial sequence number — the third step (the client's final ACK) closes that gap, ensuring both sides have mutually confirmed before data exchange begins.

2. **Q: In what sense is TCP "connection-oriented" if the underlying network layer has no concept of connections at all?**
   A: TCP's connection is purely a transport-layer construct — state (sequence numbers, acknowledgment numbers, window size) maintained only at the two communicating end systems. The network layer beneath it forwards every packet independently and has no awareness of any connection; "connection-oriented" describes the service TCP provides to applications, not a property of the network itself.

3. **Q: Why is TCP connection teardown a four-step exchange rather than mirroring the three-step handshake exactly?**
   A: Because TCP connections are full-duplex, each direction must be closed independently — one side finishing (FIN + ACK) doesn't mean the other side is also finished sending, so a separate FIN + ACK exchange is needed for the other direction, giving four steps total rather than three.

## Summary

- TCP segments carry sequence numbers, cumulative acknowledgment numbers, control flags (SYN, ACK, FIN, RST), and a receive window, on top of the source/destination port addressing from Topic 1.
- The **three-way handshake** (SYN, SYN-ACK, ACK) mutually establishes both sides' initial sequence numbers before any application data flows, costing one round-trip time.
- **Teardown** closes each full-duplex direction independently via its own FIN/ACK exchange.
- TCP's "connection" is purely transport-layer state at the two end systems — the network layer beneath remains exactly as connectionless and packet-switched as it is for UDP.

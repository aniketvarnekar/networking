# Transport Services, Multiplexing, and Demultiplexing

## Learning Objectives

By the end of this section you should be able to:
- Explain precisely what the transport layer adds on top of what the network layer already provides
- Define multiplexing and demultiplexing, and explain why both are needed
- Explain how a segment gets demultiplexed to the correct socket using port numbers
- Explain the difference in demultiplexing between UDP and TCP

## Prerequisites

- Module 02, Topic 1: [Network Application Architectures and the Socket Interface](../02-application-layer/01-network-application-architectures-and-the-socket-interface.md)
- Module 01: [Protocol Layers and Encapsulation](../01-foundations-of-networking/05-protocol-layers-and-encapsulation.md)

## Motivation

Module 02 used the phrase "the transport layer delivers this reliably" without explaining how. Before diving into *how* (Topics 3–4), it's worth being precise about exactly what job the transport layer is doing that the network layer (Module 05) beneath it does not — because it's a surprisingly narrow, specific gap, and understanding that gap precisely explains why the transport layer exists as its own layer at all.

## Problem Statement

The network layer (Module 05) provides **host-to-host** delivery — given a destination IP address, it can get a packet from one *machine* to another *machine*, somewhere on the Internet. But Module 02 established that what actually communicates are **processes**, not machines, and a single machine runs many processes simultaneously. The network layer's host-to-host service, by itself, has no concept of "which process" — something above it has to bridge that final gap from *host* to *process*.

## Concept

### What the transport layer adds

The transport layer takes the network layer's host-to-host delivery service and extends it into a **process-to-process** delivery service — the exact gap identified in the Problem Statement. It does this using two mechanisms, present in every transport protocol:

1. **Multiplexing** (at the sender) — gathering data from multiple sockets (multiple processes/conversations) on the same host, and passing each piece down to the network layer with enough additional information to later identify which socket it came from.
2. **Demultiplexing** (at the receiver) — using that additional information to correctly deliver each arriving piece of data up to the right socket, out of potentially many sockets active on the receiving host.

```
Sending host                                    Receiving host
┌──────────────────────┐                     ┌──────────────────────┐
│ Socket A │ Socket B  │                     │ Socket A │ Socket B  │
│    │          │      │                     │    ▲          ▲      │
│    ▼          ▼      │                     │    │          │      │
│  ┌──────────────┐    │   over the network  │  ┌──────────────┐    │
│  │ MULTIPLEXING │────┼──────────────────────┼─▶│DEMULTIPLEXING│    │
│  │ (add headers)│    │                     │  │(read headers)│    │
│  └──────────────┘    │                     │  └──────────────┘    │
└──────────────────────┘                     └──────────────────────┘
```

The "additional information" added during multiplexing is exactly the **transport-layer header** from Module 01's encapsulation discussion — specifically, source and destination **port numbers**.

### Demultiplexing using port numbers

Every transport-layer segment carries a source port number and a destination port number in its header. The receiving host's operating system uses this information to hand the segment's payload to the correct socket. The exact rule differs between UDP and TCP, and the difference matters:

| Protocol | What identifies a socket | Consequence |
|---|---|---|
| **UDP** | Destination IP address + destination port number alone | Two segments with the same destination port, from *different* source hosts/ports, are delivered to the *same* UDP socket — UDP sockets don't distinguish who's talking to them beyond the destination port |
| **TCP** | The full 4-tuple: source IP, source port, destination IP, destination port | Each distinct combination of these four values identifies a *separate* TCP connection/socket — meaning a server can maintain many simultaneous, independent connections all arriving at the *same* destination port (e.g., port 443), because each one has a different source IP/port distinguishing it |

This is precisely why a web server can handle thousands of simultaneous client connections all directed at port 443 — TCP's 4-tuple demultiplexing treats each client's connection as distinct, even though they all share the same destination port, as long as at least one of the other three values (source IP, source port) differs, which is virtually always true across different clients.

### Connectionless vs. connection-oriented transport service

This module covers exactly two transport protocols, corresponding to the two ends of a genuine trade-off introduced conceptually in Module 02:

- **UDP (User Datagram Protocol)** — a **connectionless** service: no setup phase, no guarantee of delivery, ordering, or duplicate protection. Covered fully in Topic 2.
- **TCP (Transmission Control Protocol)** — a **connection-oriented** service: requires an explicit setup phase (Topic 5), and provides reliable, in-order, duplicate-free delivery (Topics 3–4 build the theory; Topics 5–7 show TCP's actual implementation) plus congestion control (Topic 7).

Every application from Module 02 is built on exactly one of these two services — HTTP, SMTP, and IMAP all use TCP (they need reliable, ordered delivery); DNS primarily uses UDP (a single small query/response pair doesn't benefit much from connection setup overhead, and can simply be retried by the application if lost); video streaming's segment downloads (Module 02, Topic 5) use TCP (via HTTP), while some real-time media applications use UDP-based protocols to avoid TCP's retransmission-induced delay (Topic 3 explains exactly why that delay exists).

## Real-World Analogy

Think of the network layer as a postal service that can only guarantee "this package will reach the correct building" — it has no concept of which specific department inside that building the package is for. The transport layer's multiplexing/demultiplexing is the building's own internal mailroom system: every outgoing package gets labeled with a sender's department and an intended recipient department (port numbers), and the mailroom uses those labels to sort every arriving package to the correct desk, even when many different departments are simultaneously sending and receiving mail through the same building. A UDP-style mailroom just checks "which desk is this addressed to" and delivers it there, regardless of who sent it. A TCP-style mailroom keeps track of specific, ongoing correspondences (this desk is having an active back-and-forth exchange with that specific outside address), and treats each such correspondence as a distinct, tracked thread, even if many of them happen to be addressed to the same desk.

## Advantages of This Design

- **Clean separation of concerns** — the network layer only ever needs to solve host-to-host delivery; process-to-process delivery is entirely the transport layer's job, another direct payoff of Module 01's layering discussion.
- **Many simultaneous conversations on one host, cheaply** — multiplexing/demultiplexing via port numbers (and, for TCP, the full 4-tuple) lets a single host support enormous numbers of concurrent sockets without the network layer needing to know anything about any of them.

## Limitations

- **Port numbers are a finite resource** (16 bits, 0–65535) — while the 4-tuple identification used by TCP means this is rarely a practical constraint for a busy server (many distinct client 4-tuples can share one destination port), a single host initiating many *outgoing* connections can, in extreme cases, exhaust its own available ephemeral source ports.
- **UDP's simpler destination-port-only demultiplexing** means a UDP-based application must handle sender identification itself, at the application layer, if it needs to distinguish between different remote senders — the transport layer won't do this for it the way TCP's 4-tuple does.

## Best Practices

- When reasoning about how many simultaneous clients a TCP server can serve on one port, remember it's bound by the number of distinct 4-tuples possible (effectively enormous in practice, since client IP/port combinations vary), not by the number of available destination ports.
- When choosing between TCP and UDP for a new application, revisit Module 02 Topic 1's requirements table (reliability, timing, throughput) — the choice should be driven by what the application actually needs, not by familiarity or default habit.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "A server can only handle one connection per port number." | TCP identifies connections by the full 4-tuple (source IP, source port, destination IP, destination port) — many distinct client connections can share the same destination port on the server, as long as their own source IP/port differs. |
| "The network layer already handles delivery to the right port." | The network layer only handles host-to-host delivery based on IP addresses; it has no concept of ports or processes at all — that entire job belongs to the transport layer's multiplexing/demultiplexing. |
| "UDP can distinguish between different senders the same way TCP does." | UDP demultiplexes based only on the destination IP and port — it doesn't use the sender's IP/port to separate traffic into distinct "connections" the way TCP's 4-tuple does; an application using UDP that needs to distinguish senders must do so itself. |

## Interview Questions

1. **Q: What specific gap does the transport layer fill that the network layer alone doesn't cover?**
   A: The network layer provides host-to-host delivery (getting data to the right machine); the transport layer extends this to process-to-process delivery (getting data to the right process on that machine), via multiplexing at the sender and demultiplexing at the receiver, using port numbers.

2. **Q: Why can a web server handle many simultaneous connections all on port 443?**
   A: TCP demultiplexes using the full 4-tuple (source IP, source port, destination IP, destination port), not just the destination port — different clients almost always differ in source IP and/or source port, so each client's connection is treated as a distinct socket even though they share the same destination port.

3. **Q: How does UDP's demultiplexing differ from TCP's, and what's the practical consequence?**
   A: UDP demultiplexes using only the destination IP and port, ignoring the source — so all datagrams sent to a given UDP socket are delivered to it regardless of sender, and the application itself must handle distinguishing between different senders if that matters for its purposes.

## Summary

- The transport layer extends the network layer's host-to-host delivery into **process-to-process** delivery, via **multiplexing** (sender) and **demultiplexing** (receiver), using port numbers carried in the transport-layer header.
- **UDP** demultiplexes using destination IP + port alone; **TCP** demultiplexes using the full 4-tuple, which is why many distinct TCP connections can share one destination port.
- Every application uses either UDP's **connectionless** service or TCP's **connection-oriented** service, chosen based on what that application actually needs (Module 02's requirements table).

# Module 03 — Transport Layer

## Module Goal

By the end of this module, you will understand **how a reliable, in-order byte-stream service (which nearly every application in Module 02 quietly depends on) is actually built on top of an unreliable, packet-switched network core** (Module 01) — and how the alternative, deliberately unreliable service (UDP) works instead, and why applications sometimes prefer it. This is the layer where the Internet's most consequential engineering trade-offs (reliability vs. speed, fairness vs. throughput) actually get made.

## Topics Covered in This Module

1. **[Transport Services, Multiplexing, and Demultiplexing](01-transport-services-multiplexing-and-demultiplexing.md)** — What the transport layer adds on top of the network layer's host-to-host delivery; how port numbers let a single host run many simultaneous network conversations at once.
2. **[UDP: Connectionless Transport](02-udp-connectionless-transport.md)** — The simplest possible transport protocol: minimal header, no setup, no guarantees — and exactly why some applications prefer this.
3. **[Reliable Data Transfer: Fundamentals](03-reliable-data-transfer-fundamentals.md)** — Building reliability from scratch, incrementally: acknowledgments, sequence numbers, timers, and what breaks at each step.
4. **[Pipelining: Go-Back-N and Selective Repeat](04-pipelining-go-back-n-and-selective-repeat.md)** — Why sending one packet at a time is unacceptably slow, and the two classic pipelined solutions.
5. **[TCP Connection Management](05-tcp-connection-management.md)** — The three-way handshake, connection teardown, and TCP's segment structure.
6. **[TCP Reliable Delivery and Flow Control](06-tcp-reliable-delivery-and-flow-control.md)** — How TCP applies Topics 3–4's principles in practice, plus flow control: protecting a slow receiver from being overwhelmed.
7. **[TCP Congestion Control](07-tcp-congestion-control.md)** — Protecting the *network*, not just the receiver, from being overwhelmed — slow start, congestion avoidance, and fairness among competing connections.
8. **[Module Summary](08-module-summary.md)** — Consolidated recap.

## Prerequisites

- Module 01 in full — especially [The Network Core](../01-foundations-of-networking/03-the-network-core-packet-vs-circuit-switching.md) (packet loss is normal and expected) and [Delay, Loss, and Throughput](../01-foundations-of-networking/04-delay-loss-and-throughput.md).
- Module 02, Topic 1: [Network Application Architectures and the Socket Interface](../02-application-layer/01-network-application-architectures-and-the-socket-interface.md) — you need the socket/port-number vocabulary already established there.

## How to Study This Module

Topics 1–2 are relatively light and build vocabulary. Topics 3–4 are the conceptual core of the entire module — they build reliable data transfer up from nothing, one broken assumption at a time, and if you rush them, TCP (Topics 5–7) will feel like arbitrary machinery instead of an inevitable consequence of the problems Topics 3–4 expose. Give Topics 3–4 real time; re-read them if TCP doesn't click on the first pass. Topics 5–7 then apply everything before it to one real, enormously important protocol — by the end of Topic 7 you should be able to explain why a single TCP connection behaves the way it does under real network conditions (slow to start, backs off under loss, shares bandwidth "fairly" with other connections).

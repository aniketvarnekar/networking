# Module 03 Summary

## Topic Coverage Verification

Every topic promised in the [Module Overview](00-module-overview.md) has been covered:

- [x] **Transport Services, Multiplexing, and Demultiplexing** — process-to-process delivery, port numbers, UDP vs. TCP demultiplexing (destination port alone vs. full 4-tuple)
- [x] **UDP: Connectionless Transport** — minimal header, no guarantees, checksum's limits, why applications choose it deliberately
- [x] **Reliable Data Transfer: Fundamentals** — building reliability incrementally: error detection, ACK/NAK, sequence numbers, timers
- [x] **Pipelining: Go-Back-N and Selective Repeat** — why stop-and-wait wastes capacity, cumulative vs. individual acknowledgments, retransmission trade-offs
- [x] **TCP Connection Management** — segment structure, the three-way handshake, full-duplex teardown, why "connection-oriented" is a transport-layer construct
- [x] **TCP Reliable Delivery and Flow Control** — byte-stream sequence numbers, fast retransmit, the receive window, and the flow-control/congestion-control distinction
- [x] **TCP Congestion Control** — inferring congestion from loss, slow start, congestion avoidance, AIMD, and emergent fairness

## Practical Connections

- **Every "why does my API call to a new server feel slightly slower on the first request" observation** is Topic 5's handshake round-trip cost, directly — and exactly why connection pooling/reuse (Module 02's persistent connections) is a standard performance practice.
- **"My download speed climbs for the first few seconds, then plateaus"** is TCP slow start (Topic 7) visibly happening in real time — not a fluke, but the deliberate, cautious probing behavior this module explained in detail.
- **Choosing gRPC/HTTP vs. a custom UDP protocol for a new real-time application** is precisely Module 02 Topic 1's and this module's Topic 2 trade-off table, applied to an actual engineering decision.
- **A "TCP connection reset" (RST) error** you'll encounter debugging real systems is a direct, concrete instance of Topic 5's segment flags doing exactly what they're defined to do.

## Frequently Confused Concepts (Recap)

| Confused pair | The distinction |
|---|---|
| Acknowledgments alone vs. full reliable data transfer | ACKs alone don't handle total loss of data or the ACK itself — timers and sequence numbers (Topic 3) are also required |
| Go-Back-N vs. Selective Repeat | GBN discards out-of-order data and resends everything since a loss; SR buffers out-of-order data and resends only the lost piece |
| TCP's "connection" vs. the network layer beneath it | The connection is transport-layer state at the two end systems only; the network layer forwards every packet independently with no awareness of it |
| Flow control vs. congestion control | Flow control protects the receiver's buffer (receive window); congestion control protects the shared network (congestion window, inferred from loss) |
| Slow start vs. congestion avoidance | Slow start grows the congestion window exponentially from a small initial value; congestion avoidance grows it linearly once some capacity estimate exists |

## What's Next

Module 03 explained how the transport layer moves data reliably (or deliberately doesn't) between two *processes* — but it quietly assumed the network layer beneath it could already get data from one *host* to another, anywhere on the Internet, and that a router could always find the right next hop for a given destination IP address. **Module 05 — Network Layer: Data Plane** opens that assumption up: how does IP addressing actually work, how does a router decide where to forward a packet, and what happens when the world runs out of IPv4 addresses to hand out? (This course covers Modules 05–06 as one topic split into data plane and control plane, matching the book's own division of network-layer material into two chapters.)

Type **"Continue"** when you're ready for Module 04 (Socket Programming & Practical Labs) — the hands-on module that lets you actually build and observe everything from Modules 02–03 yourself.

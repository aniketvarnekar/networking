# Module 04 — Socket Programming & Practical Labs

## Module Goal

By the end of this module, you will have **actually built** a working UDP client/server and TCP client/server yourself, and observed real network traffic for a live exchange — turning every concept from Modules 02–03 (sockets, ports, the three-way handshake, byte streams vs. messages) from something you've read about into something you've watched happen on your own machine. This is the one module in the course that requires you to run code and a tool, not just read.

## Topics Covered in This Module

1. **[The Socket API and the Programming Model](01-the-socket-api-and-the-programming-model.md)** — The concrete lifecycle of a socket (create, bind, connect/listen-accept, send/receive, close), and how `SOCK_DGRAM` and `SOCK_STREAM` map directly onto UDP and TCP from Module 03.
2. **[Building a UDP Client and Server](02-building-a-udp-client-and-server.md)** — A full, line-by-line worked example, demonstrating UDP's connectionless, message-oriented behavior in actual running code.
3. **[Building a TCP Client and Server](03-building-a-tcp-client-and-server.md)** — A full, line-by-line worked example, demonstrating TCP's connection-oriented, byte-stream behavior — including why your own code must handle message framing that UDP gave you "for free."
4. **[Observing Network Traffic with Packet Capture](04-observing-network-traffic-with-packet-capture.md)** — Using a packet capture tool to literally see the three-way handshake, TCP segments, and UDP datagrams from Module 03 happening on the wire, for the exchanges you just built.
5. **[Module Summary](05-module-summary.md)** — Consolidated recap.

## Prerequisites

- Module 02, Topic 1 and Module 03 in full — this module builds working code directly on top of that theory and assumes you're comfortable with sockets, ports, TCP vs. UDP, and the three-way handshake conceptually.
- **General programming literacy** in reading code (variables, function calls, loops, conditionals) in any language — this module uses **Python**, chosen because its socket library maps almost one-to-one onto the general concepts from Topic 1, with minimal language-specific ceremony obscuring the networking ideas themselves. Every code example is explained line by line, including Python-specific syntax, so no prior Python experience is assumed — only prior programming experience in general (any language).
- A working Python 3 installation (any recent version) to actually run the examples yourself. Topic 4 additionally requires installing a packet capture tool (covered in that topic).

## How to Study This Module

Don't just read this module — **type out and run every example yourself**, exactly as the Java course this structure is modeled on insists for its own code. Reading a socket program and running it produce genuinely different levels of understanding: running it lets you actually watch a client and server talk to each other, introduce a deliberate bug and see exactly what breaks, and (in Topic 4) watch the underlying bytes fly past in a packet capture tool. Topics 2–3 are best read side by side with a terminal open, typing along. Topic 4 is the payoff for everything in Modules 01–03: seeing the abstract concepts (headers, sequence numbers, the handshake) as literal bytes on your own screen.

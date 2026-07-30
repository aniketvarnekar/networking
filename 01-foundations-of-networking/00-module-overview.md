# Module 01 — Foundations of Networking

## Module Goal

By the end of this module, you will understand **what a computer network fundamentally is, what its pieces are called, and how to reason about its performance** — before you learn a single protocol by name. Every later module builds on this mental model. Skipping it is the #1 reason people memorize protocol acronyms (TCP, DNS, BGP...) without ever understanding *why* the internet is shaped the way it is.

## Topics Covered in This Module

1. **[What Is a Network? What Is the Internet?](01-what-is-the-internet.md)** — Defining a computer network from first principles, then describing the Internet as one specific, enormous instance of one: its physical view (hosts, links, routers, ISPs) and its service view (an infrastructure that applications build on top of).
2. **[The Network Edge and Access Networks](02-the-network-edge-and-access-networks.md)** — End systems (clients and servers), and the different ways they connect to the rest of the network: home broadband (cable, DSL, fiber), cellular, enterprise/campus, and data center networks.
3. **[The Network Core: Packet Switching vs. Circuit Switching](03-the-network-core-packet-vs-circuit-switching.md)** — How data actually travels through the interior of the network, and why the Internet chose packet switching over the older telephone-network model of circuit switching.
4. **[Delay, Loss, and Throughput](04-delay-loss-and-throughput.md)** — The vocabulary and math for reasoning about network performance: the four types of delay, why packets get dropped, and why throughput is governed by the weakest link.
5. **[Protocol Layers and Encapsulation](05-protocol-layers-and-encapsulation.md)** — The single most important organizing idea in networking: splitting the impossibly complex problem of "make two machines communicate" into independent, stacked layers, each with its own job, and how encapsulation physically implements that idea.
6. **[A Brief History of Networking](06-a-brief-history-of-networking.md)** — Where the Internet came from (ARPANET, the invention of TCP/IP, the web, broadband/mobile/cloud eras) — enough history that later "why was it designed this way" answers make historical sense, not just technical sense.
7. **[Module Summary](07-module-summary.md)** — Consolidated recap.

## Prerequisites

- General computer literacy: you should know what a "computer," a "server," and "the internet" colloquially mean, and have used a web browser.
- No prior networking, protocol, or programming knowledge required.
- No specific software required for this module — it's entirely conceptual. Module 04 (Socket Programming) is where you'll first need a working setup.

## How to Study This Module

Read in order. Topics 1–3 build the physical mental model (what the pieces are, physically). Topic 4 gives you the vocabulary to reason quantitatively about any network, which you'll reuse in every later module. Topic 5 is the single most important topic in this entire course — the layering idea is *the* reason the rest of the course can be organized module-by-module (Module 02 = application layer, Module 03 = transport layer, and so on). Read it slowly, and re-read it after finishing Module 03 if it doesn't fully click the first time. Topic 6 is optional context, but it explains *why* some design decisions you'll meet later feel historically accidental rather than perfectly engineered — because some of them are.

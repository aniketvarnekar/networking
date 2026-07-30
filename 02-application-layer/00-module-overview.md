# Module 02 — Application Layer

## Module Goal

By the end of this module, you will understand **how the applications you use every day — the web, DNS, email, video streaming, file sharing — are actually built on top of the network**, using nothing but the two transport services Module 01 introduced (reliable byte-stream delivery, and best-effort message delivery). This is the layer where almost all visible internet innovation happens, and it's the one you'll interact with most directly as a developer.

## Topics Covered in This Module

1. **[Network Application Architectures and the Socket Interface](01-network-application-architectures-and-the-socket-interface.md)** — Processes (not machines) are what actually communicate; how a process is addressed (IP + port); the socket as the API boundary between an application and the transport layer beneath it; what different applications need from the transport layer (reliability, throughput, timing).
2. **[The Web and HTTP](02-the-web-and-http.md)** — The request/response model, HTTP message format, persistent connections, cookies, caching, and a brief look at how HTTP/2 and HTTP/3 evolved the original design.
3. **[DNS — The Internet's Directory Service](03-dns-the-internets-directory-service.md)** — Why a hostname-to-address lookup service is necessary at all, its hierarchical, distributed design, and how a single lookup actually resolves.
4. **[Email: SMTP and Mail Access Protocols](04-email-smtp-and-mail-access-protocols.md)** — How email is actually pushed between mail servers (SMTP) versus how you retrieve it into a mail client (IMAP/POP3), and why those are two different protocols.
5. **[Video Streaming and Content Distribution Networks](05-video-streaming-and-content-distribution-networks.md)** — Why streaming video is a uniquely demanding application, adaptive bitrate streaming, and how CDNs place content physically closer to users to make streaming at scale possible.
6. **[Peer-to-Peer File Distribution](06-peer-to-peer-file-distribution.md)** — How a P2P architecture (introduced conceptually in Module 01) is actually used to distribute large files efficiently, using BitTorrent as the worked example.
7. **[Module Summary](07-module-summary.md)** — Consolidated recap.

## Prerequisites

- Module 01 in full, especially [Protocol Layers and Encapsulation](../01-foundations-of-networking/05-protocol-layers-and-encapsulation.md) (you need the "message" abstraction) and [Delay, Loss, and Throughput](../01-foundations-of-networking/04-delay-loss-and-throughput.md) (needed for the streaming/CDN discussion).

## How to Study This Module

Read Topic 1 first no matter what — it establishes the socket abstraction that every other topic in this module (and Module 04) assumes. Topics 2–6 can technically be read in any order since each is a self-contained application, but reading in the given order builds intuition progressively: HTTP (topic 2) is the simplest request/response pattern; DNS (topic 3) shows a different problem shape (distributed lookup, not content delivery); email (topic 4) shows *two* cooperating protocols solving one job; streaming and P2P (topics 5–6) are the most demanding, most modern-feeling applications, and both revisit concepts (throughput, bottleneck links, architecture choice) directly from Module 01.

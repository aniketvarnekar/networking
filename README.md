# The Complete Computer Networking Course — From First Principles to Mastery

> A self-contained computer networking learning resource. No prior networking knowledge assumed.
> Structured to follow the topic progression of *Computer Networking: A Top-Down Approach* (Kurose & Ross, 8th edition) — written to replace the book, tutorials, and scattered documentation for learning networking deeply, in your own words and at your own pace.

## Who this is for

- Complete beginners to networking (but you should already be comfortable using a computer and the internet as a user)
- College students studying computer networks for coursework or exams
- Backend/software developers who use HTTP, DNS, and sockets daily but never learned what happens underneath
- Engineers preparing for technical interviews (especially systems/networking-flavored questions)
- Anyone who wants to understand how data actually gets from one machine to another — not just use the internet, but *understand* it

## Philosophy

Most networking resources teach you **protocol trivia** — port numbers, header field names, acronyms. This course teaches you **reasoning**.

For every concept, we don't just name it — we explain:

| Question | Why it matters |
|---|---|
| **Why does this exist?** | Every protocol and mechanism was invented to solve a real, painful problem at internet scale. If you don't know the problem, the solution feels arbitrary and you'll forget it. |
| **What problem does it solve?** | Concepts stick when tied to a concrete pain point (e.g., "how do two strangers' computers agree on anything with no shared prior state?"). |
| **How does it work, step by step?** | Networking hides a lot behind clean APIs (`socket.connect()`, a browser address bar). Understanding the machinery makes debugging, system design, and interviews dramatically easier. |
| **When does it break, and how do you notice?** | Real networks drop packets, reorder them, and go down. A mechanism that isn't understood in terms of its failure modes isn't really understood. |
| **What are the trade-offs?** | Every design decision in networking trades off latency, reliability, complexity, or fairness against something else. Nothing is free. |

We follow this learning loop for every topic:

```
   Problem
      │
      ▼
    Need
      │
      ▼
  Concept
      │
      ▼
How It Works (step-by-step / message exchange)
      │
      ▼
Real-World Analogy
      │
      ▼
 Advantages
      │
      ▼
 Limitations / Failure Modes
      │
      ▼
Best Practices
```

### Top-down, not bottom-up

Most university courses (and the OSI model itself) teach networking bottom-up: physical bits, then links, then routing, then transport, then application — you don't see anything *useful* happen until you're deep into the stack. This course goes **top-down**, the way you actually experience networking: we start with the application layer (the web, DNS, email — things you already use), then peel back one layer at a time (transport → network → link) to explain how each one makes the layer above it possible. By the time we reach the bottom, every "why does this exist" question already has a motivating answer from a layer you've already learned.

## How this course is generated

This course is built **one module at a time**. At the start of a module, every topic it will cover is listed up front. At the end of a module, every topic is checked off, and a summary + interview questions are added. The next module only begins when you ask for it (type **"Continue"**).

This keeps each module focused, complete, and reviewable before moving on — rather than dumping an entire course at once.

## Course Structure (10 Modules)

| # | Module | Status | What you'll learn |
|---|---|---|---|
| 01 | [Foundations of Networking](01-foundations-of-networking/) | ✅ Complete | What a network is, the network edge/core, delay/loss/throughput, protocol layering & encapsulation, brief history |
| 02 | [Application Layer](02-application-layer/) | ✅ Complete | Client-server & P2P architectures, HTTP/HTTPS, DNS, email (SMTP), video streaming & CDNs |
| 03 | [Transport Layer](03-transport-layer/) | ✅ Complete | Multiplexing, UDP, reliable data transfer principles, TCP, congestion control |
| 04 | [Socket Programming & Practical Labs](04-socket-programming/) | ✅ Complete | Hands-on TCP/UDP sockets, building a simple client/server, observing packets with a capture tool |
| 05 | [Network Layer — Data Plane](05-network-layer-data-plane/) | ✅ Complete | Router architecture, IPv4/IPv6 addressing & forwarding, NAT, SDN data plane |
| 06 | [Network Layer — Control Plane](06-network-layer-control-plane/) | ✅ Complete | Routing algorithms, OSPF, BGP, ICMP, SDN control plane |
| 07 | [Link Layer & LANs](07-link-layer-and-lans/) | ✅ Complete | Error detection, multiple access protocols, Ethernet, switches, ARP, VLANs |
| 08 | [Wireless & Mobile Networks](08-wireless-and-mobile-networks/) | ✅ Complete | Wi-Fi (802.11), cellular networks (4G/5G), mobility management |
| 09 | [Network Security](09-network-security/) | ✅ Complete | Cryptography principles, integrity/authentication, TLS, IPsec, firewalls/IDS |
| 10 | [Interview Preparation](10-interview-preparation/) | ✅ Complete | Consolidated interview questions and network-design scenario walkthroughs |

## Companion References (grow with every module)

- **[interview-questions.md](interview-questions.md)** — consolidated interview Q&A across all modules

## How to read this course

1. Go in order. Module 3 assumes Module 2. Module 5 assumes Modules 1–4.
2. Draw the diagrams yourself as you read them — networking is spatial (packets moving between boxes); redrawing a diagram from memory is the fastest way to know if you actually understood it.
3. Attempt exercises *before* checking answers.
4. Every topic includes a "Real-World Analogy" — don't skim it. Networking concepts (multiplexing, handshakes, congestion control) map surprisingly well onto everyday physical-world situations, and the analogy is often what makes the mechanism click.
5. Revisit the "Why" sections even if you already know "How" — most working developers can use HTTP and DNS but can't explain *why* the protocols are built the way they are, and that gap shows up in interviews and in debugging production incidents.

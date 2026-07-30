# Module 09 — Network Security

## Module Goal

By the end of this module, you will understand **the cryptographic building blocks that make secure communication possible, and how they're actually deployed** to secure the web traffic from Module 02, protect networks at their boundary, and defend against several specific threats mentioned in passing throughout this course (DNS spoofing in Module 02, BGP misconfiguration in Module 06, ARP trust issues in Module 07). This module deliberately builds from first-principles cryptography up to real, deployed systems, in that order.

## Topics Covered in This Module

1. **[Principles of Cryptography](01-principles-of-cryptography.md)** — Symmetric vs. asymmetric encryption, and the fundamental key-exchange problem that motivates asymmetric cryptography's existence.
2. **[Message Integrity, Authentication, and Digital Signatures](02-message-integrity-authentication-and-digital-signatures.md)** — How to verify a message hasn't been tampered with and genuinely came from who it claims to, using hash functions, MACs, and digital signatures — plus a first look at the certificate/PKI trust problem.
3. **[Securing Communication: TLS](03-securing-communication-tls.md)** — How Topics 1–2's building blocks combine into TLS, the protocol that actually secures the HTTPS traffic from Module 02.
4. **[Network-Layer Security: IPsec](04-network-layer-security-ipsec.md)** — Securing traffic one layer down from TLS, and the VPN concept built on top of it.
5. **[Firewalls and Intrusion Detection](05-firewalls-and-intrusion-detection.md)** — Protecting a network's boundary: packet-filtering vs. stateful firewalls, and the distinct role of intrusion detection/prevention systems.
6. **[Module Summary](06-module-summary.md)** — Consolidated recap.

## Prerequisites

- Module 02, Topic 2: [The Web and HTTP](../02-application-layer/02-the-web-and-http.md) — Topic 3 of this module directly explains how HTTPS secures what you learned there.
- Module 03 in full — TLS (Topic 3) sits directly on top of TCP.
- Module 02, Topic 3 ([DNS](../02-application-layer/03-dns-the-internets-directory-service.md)) and Module 06, Topic 3 ([BGP](../06-network-layer-control-plane/03-inter-as-routing-bgp.md)) are referenced as motivating examples of trust-related vulnerabilities this module's mechanisms help address.

## How to Study This Module

Topics 1–2 are pure building blocks — resist the urge to skip ahead to "how HTTPS works" before understanding *why* asymmetric cryptography exists (Topic 1) and how integrity/authentication are actually verified (Topic 2). Topic 3 is the payoff: once you've built the vocabulary, TLS will read as a specific, sensible combination of ideas you already understand, not a mysterious protocol. Topics 4–5 broaden the picture beyond just "securing web traffic" to network-layer and network-boundary security respectively.

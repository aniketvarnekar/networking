# Module 09 Summary

## Topic Coverage Verification

Every topic promised in the [Module Overview](00-module-overview.md) has been covered:

- [x] **Principles of Cryptography** — symmetric vs. asymmetric encryption, the key-distribution problem, and why real systems combine both
- [x] **Message Integrity, Authentication, and Digital Signatures** — hash functions, MACs, digital signatures, and the certificate/PKI trust problem
- [x] **Securing Communication: TLS** — where TLS sits in the stack, the handshake mapped to Topics 1–2's building blocks, and precisely what HTTPS is
- [x] **Network-Layer Security: IPsec** — securing at the network layer transparently, and how VPNs apply this
- [x] **Firewalls and Intrusion Detection** — packet-filtering vs. stateful firewalls, and the distinct, complementary role of IDS/IPS

## Practical Connections

- **The padlock icon in a browser's address bar** is now something you can explain mechanically, start to finish: a certificate chain verified back to a trusted CA, an asymmetric key exchange, and a switch to symmetric encryption for the actual page content.
- **A company's remote-work VPN** is now understood precisely as network-layer (IPsec-style) security, structurally different in scope from the HTTPS securing any individual website the employee visits through it.
- **Configuring a home router's firewall settings** is a direct, hands-on application of this module's packet-filtering/stateful firewall distinction.
- **A "certificate error" warning in a browser** is now a specific, diagnosable event (an untrusted CA, expiration, or domain mismatch) rather than an unexplained red flag.

## Frequently Confused Concepts (Recap)

| Confused pair | The distinction |
|---|---|
| Symmetric vs. asymmetric encryption | Symmetric: one shared key, efficient, requires prior key distribution; asymmetric: public/private key pair, solves key distribution, computationally expensive for bulk data |
| A plain hash vs. a digital signature | A plain hash alone doesn't stop an attacker from forging a new matching hash for altered data; a digital signature (using a private key) provides genuine, attacker-resistant integrity and authentication |
| TLS vs. IPsec | TLS: application-layer-adjacent, requires the application to implement it, protects one connection; IPsec: network-layer, transparent to everything above it, protects an entire path's traffic |
| Packet-filtering vs. stateful firewalls | Packet-filtering evaluates each packet in isolation; stateful tracks connection state to distinguish internally-initiated traffic from unsolicited external attempts |
| Firewall vs. IDS/IPS | Firewall: structural allow/block decisions (addresses, ports, connection state); IDS/IPS: deeper content inspection for known attack patterns |

## What's Next

This module completes the course's coverage of the layered protocol stack, from application-layer protocols down through link-layer mechanics, plus the security mechanisms that protect communication across all of it. **Module 10 — Interview Preparation** consolidates everything from Modules 01–09 into a study-ready form: ranked core conceptual questions, network-design scenario questions in the style of a real technical interview, and a worked mock-interview walkthrough — the final module of this course.

Type **"Continue"** when you're ready for Module 10.

# Network-Layer Security: IPsec

## Learning Objectives

By the end of this section you should be able to:
- Explain what it means to secure traffic at the network layer rather than the transport layer
- Explain, at a conceptual level, how IPsec provides confidentiality and integrity for IP datagrams
- Explain what a VPN actually is, mechanically, and why it's built on this kind of network-layer security

## Prerequisites

- [Securing Communication: TLS](03-securing-communication-tls.md) — this topic is best understood as a direct point of comparison
- Module 05, Topic 3: [IPv4 Addressing and the IP Datagram](../05-network-layer-data-plane/03-ipv4-addressing-and-the-ip-datagram.md)

## Motivation

Topic 3's TLS secures things at the transport/application boundary — meaning only applications specifically built to use it (like a browser using HTTPS) actually get its protection. This topic covers securing things one layer further down, at the network layer itself — protecting *any* traffic crossing a given path, regardless of which application generated it, which is precisely what makes VPNs possible.

## Problem Statement

TLS (Topic 3) requires each individual application to be specifically written to use it — an application that doesn't implement TLS gets none of its protections, no matter how sensitive its data might be. Sometimes what's actually needed is protection applied at a lower layer, covering **all** traffic between two points, transparently, regardless of which specific application generated any given packet.

## Concept

### Securing at the network layer instead of the transport/application boundary

**IPsec (IP Security)** provides confidentiality, integrity, and authentication (the same fundamental properties Topics 1–2 introduced) but applies them at the **network layer** — to IP datagrams themselves (Module 05, Topic 3) — rather than requiring any specific application or even any specific transport-layer protocol to opt in.

```
TLS (Topic 3):                              IPsec:

  Application (HTTP) — must be                Application — completely
  specifically written to use TLS              unaware; doesn't need to
       │                                        do anything differently
       ▼                                             │
     TLS                                              ▼
       │                                        Transport layer (TCP/UDP,
       ▼                                        Module 03) — also
  Transport layer (TCP)                          completely unaware
       │                                              │
       ▼                                              ▼
  Network layer (IP)                          Network layer — IPsec
                                                secures the IP datagram
                                                itself, transparently to
                                                everything above it
```

Because IPsec operates at the network layer, it secures **every** datagram crossing a given path — regardless of what transport protocol or application generated it — with zero awareness or cooperation required from anything above it in the stack. This is the direct payoff of Module 01's layering idea, applied in the opposite direction from Topic 3's example: instead of inserting a new layer *between* transport and application (TLS), IPsec modifies the network layer itself, so that everything built on top of it (transport and application layers alike) is protected without any changes to those layers at all.

### How IPsec works, conceptually

IPsec uses the same fundamental cryptographic building blocks from Topics 1–2 (encryption for confidentiality, integrity-checking mechanisms similar in spirit to MACs), applied to IP datagrams: an IPsec-capable device encrypts and/or integrity-protects a datagram's contents before it's sent, and the receiving IPsec-capable device (at the other end of the protected path) decrypts and verifies it before passing the now-ordinary, unprotected datagram up to the network layer's usual processing (Module 05) and beyond.

Two endpoints establishing IPsec protection between them first need to agree on cryptographic keys and parameters — conceptually similar in spirit to Topic 3's TLS handshake, though operating at a different layer and using somewhat different specific mechanisms — establishing what's called a **security association** between them before actual protected data flows.

### VPNs: IPsec's most familiar application

A **VPN (Virtual Private Network)** is, at its core, a practical application of exactly this network-layer security idea: it creates a protected, encrypted path (often built using IPsec, though other underlying mechanisms exist too) between a device and some other point in the network — commonly, between a remote employee's laptop and their company's own internal network — such that **all** traffic between them is protected, transparently, regardless of which specific application on the laptop generated it.

```
Employee's laptop                                    Company's network
      │                                                      │
      │═══ VPN (IPsec-secured) tunnel ══════════════════════▶│
      │                                                      │
      (ALL traffic — web browsing, internal tools, email,
       everything — travels through this one secured path,
       with no individual application needing to know or
       care that this protection exists)
```

This gives a VPN a genuinely different character from Topic 3's TLS/HTTPS: instead of securing one specific application's connection (like a browser's connection to one specific website), a VPN secures **the entire path** between two points, protecting whatever mix of applications and traffic happens to use it — directly leveraging IPsec's network-layer positioning to achieve this without needing every individual application involved to separately implement its own security.

## Real-World Analogy

If TLS (Topic 3) is like sealing one specific letter inside its own tamper-evident, lockable envelope before dropping it into the ordinary postal system, IPsec/VPN is more like building an entirely separate, fully secured private tunnel between two specific buildings — once that tunnel exists, absolutely everything that travels between those two buildings (any letter, any package, regardless of who inside either building sent it or what it contains) automatically goes through the secured tunnel, with no individual sender inside either building needing to specifically request or configure any protection themselves.

## Advantages of Network-Layer Security (IPsec/VPNs)

- **Protects all traffic transparently**, regardless of which specific application generated it — no need for every individual application to separately implement its own security (unlike Topic 3's TLS, which requires each application to specifically use it).
- **A single VPN connection can protect an entire device's (or entire network's) traffic** to a specific remote destination, a genuinely different and often more convenient scope of protection than securing one connection at a time.

## Limitations

- **IPsec/VPN protection only covers the specific secured path itself** — traffic that leaves that protected path (e.g., a request from inside the company network out to some external, unrelated website) isn't automatically protected by the VPN once it exits the tunnel; it's only protected for the portion of its journey that actually traverses the secured path.
- **Establishing and managing security associations across many devices/paths adds real operational complexity**, generally more involved to configure and maintain at scale than TLS's more localized, per-application, per-connection approach.
- **A VPN protects the network path, not the endpoints themselves** — exactly the same limitation Topic 3 flagged for TLS: a compromised device on either end of a VPN connection remains exactly as compromised, VPN or not.

## Best Practices

- Choose network-layer security (IPsec/VPN) specifically when the goal is protecting an entire path's worth of mixed traffic (e.g., a remote employee's full connection to company resources), and application-layer security (TLS, Topic 3) when the goal is protecting one specific application's connection to one specific service — they're complementary tools for different scopes of protection, not competing choices for the identical problem.
- Remember that a VPN's protection ends at the tunnel's boundary — traffic continuing beyond it (e.g., out to the public internet from inside a company's network) needs its own separate protection (like TLS) if it also requires security.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "IPsec and TLS solve the exact same problem, just with different names." | They operate at different layers with different scopes — TLS secures one specific application's connection and requires that application to implement it; IPsec secures traffic at the network layer, transparently protecting everything crossing a given path regardless of which application generated it. |
| "A VPN makes all of a device's internet activity completely anonymous and secure everywhere." | A VPN secures traffic specifically along its own protected path (e.g., to the company network); traffic continuing beyond that path's endpoint (e.g., onward to the public internet) isn't automatically protected by the VPN once it exits the tunnel. |
| "Using a VPN means individual applications no longer need their own security (like HTTPS)." | A VPN secures the network path; it doesn't replace the need for application-layer security for traffic that continues beyond the VPN's own endpoint, nor does it protect against endpoint-level compromises — the two mechanisms address different scopes and are often used together. |

## Interview Questions

1. **Q: What's the key structural difference between how TLS and IPsec provide security?**
   A: TLS operates between the transport and application layers, requiring a specific application to implement it, and protects one connection at a time. IPsec operates at the network layer, transparently securing IP datagrams regardless of which transport protocol or application generated them, protecting all traffic crossing a given path.

2. **Q: What is a VPN, mechanically, and why is it typically built on network-layer security like IPsec rather than application-layer security like TLS?**
   A: A VPN establishes a protected, encrypted path between two points (e.g., a device and a company network) such that all traffic between them is protected transparently. It's built on network-layer security specifically because that layer's positioning secures everything above it (any transport protocol, any application) without requiring each individual application to separately implement its own protection.

3. **Q: If a company's remote employee uses a VPN to connect to the office, is their traffic to an unrelated, external website (outside the company's network) also protected by that VPN?**
   A: Only for the portion of its path that actually travels through the VPN's secured tunnel — once traffic exits the tunnel (e.g., from the company's network out to the broader internet), it isn't automatically protected by the VPN anymore, and would need its own separate protection (like TLS) if security for that portion of the journey is also required.

## Summary

- **IPsec** secures traffic at the **network layer**, protecting IP datagrams transparently regardless of the transport protocol or application involved — a structurally different approach from Topic 3's TLS, which requires specific application-level adoption.
- A **VPN** applies this network-layer security to create a protected path between two points, transparently securing all traffic that travels through it, regardless of which application generated it.
- Both network-layer (IPsec/VPN) and application-layer (TLS) security have their own appropriate scope, and secure the path, not the endpoints — a genuine, real limitation shared by both approaches.

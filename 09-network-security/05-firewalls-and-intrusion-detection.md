# Firewalls and Intrusion Detection

## Learning Objectives

By the end of this section you should be able to:
- Explain what a firewall does and where it typically sits in a network
- Distinguish packet-filtering firewalls from stateful firewalls, and explain why statefulness matters
- Explain the distinct role of intrusion detection/prevention systems, compared to a firewall

## Prerequisites

- Module 05, Topic 6: [Generalized Forwarding and the SDN Data Plane](../05-network-layer-data-plane/06-generalized-forwarding-and-sdn-data-plane.md) — you need match-action forwarding clearly in mind
- Module 03, Topic 5: [TCP Connection Management](../03-transport-layer/05-tcp-connection-management.md) — needed for the stateful-firewall discussion

## Motivation

Topics 1–4 covered securing communication *content* (confidentiality, integrity, authentication) between two willing parties. This closing topic addresses a genuinely different problem: controlling *what traffic is even allowed to reach a network in the first place* — a network's boundary defense, rather than protection for a specific conversation already underway.

## Problem Statement

A network (a home, a company, a data center) is connected to the broader Internet (Module 01) — a vast, decentralized system with no central authority vetting who or what is trying to reach any given network at any moment. Some mechanism is needed at the network's boundary to decide which traffic should be allowed in or out at all, before any of Topics 1–4's content-security mechanisms even become relevant to a specific connection.

## Concept

### Firewalls: controlling traffic at the network's boundary

A **firewall** sits at the boundary between a protected network and the broader, untrusted network beyond it (typically the public Internet), inspecting traffic crossing that boundary and deciding, based on configured rules, whether to allow or block it — a direct, practical application of Module 05, Topic 6's **match-action** forwarding idea, specifically applied to security policy (an example that topic explicitly flagged as a use case).

```
   Protected network                Firewall              Untrusted network
   (e.g., a company's                  │                   (the public Internet)
    internal network)                  │
        │                              │                          │
        │◀────── traffic crossing the boundary, inspected ───────▶│
        │         against configured rules by the firewall         │
```

### Packet-filtering firewalls

The simplest kind of firewall, a **packet-filtering firewall**, examines each individual packet's header fields — source/destination IP address (Module 05), source/destination port number (Module 03), and protocol — against a configured set of rules, deciding allow/block **independently for each packet**, with no memory of any previous packets at all.

```
Packet-filtering rule example:

  Allow: destination port 443 (HTTPS, Topic 3), any source
  Block: destination port 23 (an old, insecure remote-access
         protocol), any source
```

This is fast and simple, but has a genuine limitation: because it has no memory of prior packets, it can't distinguish "this packet is part of a connection *we* legitimately initiated" from "this packet is an entirely new, unsolicited connection attempt from outside" — it can only apply the same fixed rule to every packet matching a given description, regardless of context.

### Stateful firewalls

A **stateful firewall** improves on this by tracking the **state of ongoing connections** — recall Module 03, Topic 5's TCP handshake and connection lifecycle — rather than evaluating each packet in total isolation. It can recognize, for instance, "this incoming packet is a reply to a connection that a device *inside* our network legitimately initiated" (and should generally be allowed, since it's part of a connection our own network started) versus "this incoming packet is attempting to *start* a brand new connection from outside" (which might be blocked by default, depending on policy) — a distinction a plain packet-filtering firewall, with no memory of prior packets, cannot make at all.

```
Stateful firewall tracking a connection:

  Device inside network sends a TCP SYN out to an external
  server (Module 03, Topic 5) ──▶ firewall records: "this
                                    outgoing connection attempt
                                    was legitimately initiated
                                    from inside"

  External server's SYN-ACK reply arrives ──▶ firewall
                                    recognizes this as part of
                                    an already-tracked, internally-
                                    initiated connection ──▶ ALLOWED

  A random, unsolicited SYN arrives from outside, with no
  matching internally-initiated connection on record ──▶
                                    recognized as a new,
                                    unsolicited connection attempt
                                    ──▶ likely BLOCKED, per
                                    typical default policy
```

This directly mirrors, and is a genuinely practical application of, Module 05, Topic 4's NAT discussion: both mechanisms need to track ongoing connection state to correctly handle traffic in relation to connections a device *inside* the network actually initiated, versus traffic arriving unsolicited from outside.

### Intrusion Detection/Prevention Systems (IDS/IPS): a distinct, complementary role

A firewall's decisions are based on relatively simple, structural information (addresses, ports, connection state) — it generally doesn't deeply inspect the actual *content* of allowed traffic for suspicious patterns. An **IDS (Intrusion Detection System)** fills this gap: it inspects traffic (that a firewall may have already allowed through, based on its own separate criteria) for patterns matching **known attack signatures** or unusual, suspicious behavior, and generates alerts when it finds a match. An **IPS (Intrusion Prevention System)** goes a step further, actively blocking traffic it identifies as malicious, rather than only alerting about it after the fact.

| | Firewall | IDS/IPS |
|---|---|---|
| **Decides based on** | Structural information: addresses, ports, connection state | Deeper inspection of traffic *content* for known attack patterns or suspicious behavior |
| **Typical action** | Allow/block based on relatively simple, pre-configured rules | Alert (IDS) or actively block (IPS) based on recognizing specific malicious patterns |
| **Relationship to each other** | Often deployed together — a firewall as the first, broader filter; an IDS/IPS as a deeper inspection layer for traffic the firewall has already let through |

## Real-World Analogy

A packet-filtering firewall is like a building's front desk checking a simple, fixed list — "is this visitor's ID from an approved list of companies? If not, turn them away" — for every single visitor, with no memory of who's already inside or why. A stateful firewall is like that same front desk additionally remembering "Mr. Smith from inside the building stepped out an hour ago and said he was expecting a specific delivery back" — so when that specific delivery arrives, it's recognized and let through as clearly related to something legitimately initiated from inside, while a random, unexpected, unsolicited visitor with no such prior context is treated with more suspicion by default. An IDS is like a separate security team that doesn't decide who gets past the front desk at all, but instead reviews camera footage of everyone who *did* get through, specifically looking for known suspicious behavior patterns, and raising an alert (or, for an IPS, physically intervening) if they spot something matching a known threat pattern, even for someone the front desk had already let inside.

## Advantages

- **Firewalls provide fast, effective boundary control** using relatively simple, structural criteria — an essential first line of defense before any of Topics 1–4's content-level protections are even relevant.
- **Stateful firewalls correctly distinguish internally-initiated traffic from unsolicited external attempts**, a meaningfully more accurate and useful policy than plain packet filtering can achieve alone.
- **IDS/IPS adds a genuinely complementary layer**, catching threats that pass a firewall's structural checks but exhibit recognizable malicious patterns at the content level — a defense-in-depth approach, not a redundant duplication of the firewall's own job.

## Limitations

- **Firewalls, by design, generally don't deeply inspect allowed traffic's actual content** — this is precisely the gap IDS/IPS exists to address, not a firewall failing at its own intended job.
- **IDS/IPS relies substantially on recognizing known attack signatures or patterns** — a genuinely novel attack pattern, not yet recognized by the system, can potentially evade detection, a real, ongoing limitation of signature/pattern-based approaches generally.
- **Neither firewalls nor IDS/IPS protect against a legitimately-authenticated but malicious insider**, or against vulnerabilities in an application that's allowed to communicate entirely normally through the firewall — both are boundary/traffic-pattern-focused mechanisms, not a substitute for securing the applications and endpoints themselves.

## Best Practices

- Deploy firewalls and IDS/IPS as complementary layers, not substitutes for one another — a firewall's fast, structural filtering as a first line, with IDS/IPS providing deeper content-level inspection for what the firewall allows through.
- Prefer stateful firewalls over plain packet filtering for any real, modern deployment — the ability to distinguish internally-initiated traffic from unsolicited external attempts is a significant, practically important improvement.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "A firewall inspects the actual content of allowed traffic for malicious patterns." | A firewall's decisions are typically based on structural information (addresses, ports, connection state) — deep content inspection for known attack patterns is the distinct role of an IDS/IPS, not the firewall itself. |
| "A packet-filtering firewall and a stateful firewall provide the same protection, just implemented differently." | A packet-filtering firewall evaluates each packet in isolation, with no memory of prior packets; a stateful firewall tracks connection state, letting it distinguish internally-initiated traffic from unsolicited external attempts in a way plain packet filtering fundamentally cannot. |
| "Having a firewall and an IDS/IPS means a network's applications and endpoints don't need their own security." | Both are boundary/traffic-pattern-focused defenses — neither protects against a vulnerability in an application that's allowed to communicate normally through the firewall, nor against a compromised or malicious device already legitimately inside the network. |

## Interview Questions

1. **Q: What's the key limitation of a packet-filtering firewall that a stateful firewall addresses?**
   A: A packet-filtering firewall evaluates each packet in isolation, with no memory of prior packets, so it can't distinguish a reply to a connection legitimately initiated from inside the network from a brand new, unsolicited connection attempt from outside. A stateful firewall tracks ongoing connection state (Module 03, Topic 5) specifically to make this distinction.

2. **Q: How does the role of an IDS/IPS differ from the role of a firewall?**
   A: A firewall makes allow/block decisions based on relatively simple, structural information (addresses, ports, connection state); an IDS/IPS performs deeper inspection of traffic content, looking for known attack patterns or suspicious behavior, and either alerts (IDS) or actively blocks (IPS) — a complementary, deeper layer of defense, not a duplicate of the firewall's own function.

3. **Q: Does having a firewall and an IDS/IPS mean individual applications and endpoints no longer need their own security measures?**
   A: No — both are focused on network boundary/traffic-pattern defense; neither protects against vulnerabilities in an application that communicates entirely normally through the firewall, nor against a compromised or malicious device that's already legitimately inside the network.

## Summary

- A **firewall** controls traffic at a network's boundary, deciding allow/block based on structural information — a direct, practical application of Module 05's match-action forwarding idea to security policy.
- **Packet-filtering firewalls** evaluate each packet in isolation; **stateful firewalls** track connection state (Module 03) to correctly distinguish internally-initiated traffic from unsolicited external attempts.
- **IDS/IPS** provides a complementary, deeper layer of defense, inspecting traffic content for known attack patterns — alerting (IDS) or actively blocking (IPS) — rather than duplicating the firewall's own structural filtering role.
- All of these mechanisms defend the network's boundary and traffic patterns, not the security of the endpoints or applications themselves — a real, shared limitation worth remembering.

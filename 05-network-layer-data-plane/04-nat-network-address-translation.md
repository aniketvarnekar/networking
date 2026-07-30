# NAT: Network Address Translation

## Learning Objectives

By the end of this section you should be able to:
- Explain the specific problem NAT solves and why it became so widely deployed
- Trace exactly how a NAT device rewrites a datagram's addressing, in both directions
- Explain what NAT costs — specifically, what it breaks about the Internet's original design

## Prerequisites

- [IPv4 Addressing and the IP Datagram](03-ipv4-addressing-and-the-ip-datagram.md)
- Module 03, Topic 1: [Transport Services, Multiplexing, and Demultiplexing](../03-transport-layer/01-transport-services-multiplexing-and-demultiplexing.md) — you need port numbers clearly in mind

## Motivation

NAT is one of the most consequential, pragmatic patches ever applied to the Internet's design — deployed so widely and successfully that most people use it every single day (almost every home network relies on it) without ever knowing its name. Understanding it precisely also explains a number of real, everyday networking annoyances (why certain peer-to-peer connections or game-hosting setups need special configuration) that otherwise seem mysterious.

## Problem Statement

Topic 3 established that IPv4 has roughly 4.3 billion possible addresses — a number the modern world of billions of individually-connected devices (phones, laptops, smart home devices, all often multiple per household) has comfortably exceeded. Yet most homes are assigned just **one single public IP address** by their ISP. Something has to let an entire household's worth of devices share that one address to reach the wider Internet at all.

## Concept

### The core idea: rewriting addresses at a boundary device

**NAT (Network Address Translation)** solves this by placing a device (commonly a home router) at the boundary between a **private network** (using addresses meaningful only within that local network — reserved private address ranges, per convention, that are never used for public Internet addresses) and the public Internet, and having that device **rewrite** the addressing information of every datagram crossing the boundary in either direction.

```
Private network (behind NAT)                    Public Internet
┌─────────────────────────┐
│  Laptop:  192.168.1.10   │
│  Phone:   192.168.1.11   │──────▶  NAT device  ──────▶  (single public IP,
│  Tablet:  192.168.1.12   │      (rewrites addressing)     e.g., 73.14.55.2)
└─────────────────────────┘
```

### How it works, step by step

When a device on the private network (say, `192.168.1.10`) sends a datagram to some server on the public Internet:

1. The NAT device rewrites the datagram's **source IP address** from the private address (`192.168.1.10`) to its own single public IP address.
2. It also rewrites the **source port number** to a new, NAT-device-chosen port — and records a mapping entry: "public port 40001 corresponds to private device 192.168.1.10's port [whatever it originally was]."
3. The rewritten datagram, now appearing to come from the NAT device's own public IP and the newly-assigned port, is sent onward across the public Internet.

When a reply comes back from that server, addressed to the NAT device's public IP and that specific port (40001):

4. The NAT device looks up its recorded mapping entry for port 40001, finds it corresponds to `192.168.1.10`, and rewrites the datagram's **destination** IP address and port back to the original private device's actual address/port before forwarding it onward into the private network.

```
NAT translation table (simplified):

  Public port  →  Private (IP, port)
  40001        →  (192.168.1.10, 51000)
  40002        →  (192.168.1.11, 51000)
```

This means a single public IP address, combined with the full range of available port numbers, can support many simultaneous private devices' connections to the outside world at once — each one distinguished, from the outside world's perspective, purely by which public port its traffic is currently using, exactly leveraging the port-number vocabulary from Module 03, Topic 1, just applied one layer differently: here it's the NAT device itself, not the original sending process, whose port is what the outside world actually sees.

### Why NAT became so widely deployed

NAT's appeal is almost entirely pragmatic: it lets an ISP hand out a single public IPv4 address per household (dramatically reducing how many public addresses are actually consumed, directly addressing Topic 3's exhaustion problem) while still letting every device in that household reach the Internet normally — with **no changes needed** to the wider Internet's routing infrastructure (Module 06) or to most applications themselves, since the rewriting happens entirely at one local boundary device.

## Real-World Analogy

NAT is like a company's single, published main phone number, with an internal receptionist and extension system behind it. When an employee calls out, the outside recipient's caller ID shows only the company's main published number — never the employee's actual internal extension. If that outside recipient calls back to the main number shortly after, the receptionist (who briefly remembers "extension 214 was just on an outgoing call, and asked to be transferred back if someone calls right back") routes the returning call to the correct employee's desk — but a *cold*, unsolicited incoming call to the main number, with no prior outgoing call establishing that mapping, has no way to know which specific employee it's actually meant for, and the receptionist has no mapping entry to route it by.

## Advantages of NAT

- **Dramatically reduces public IPv4 address consumption** — an entire household or organization can operate behind a single public address, directly mitigating Topic 3's address-exhaustion problem without requiring any wider Internet-scale changes.
- **Deployed entirely at one local boundary device**, requiring no changes to the rest of the Internet's infrastructure or, generally, to applications themselves.
- **Provides a degree of security-by-obscurity as a side effect** — devices behind a NAT are not directly, individually addressable from the public Internet by default, since no public IP address corresponds to them individually at all.

## Disadvantages / Limitations

- **Breaks true end-to-end connectivity** — the Internet's original design (Module 01) assumed any host could, in principle, directly address any other host; NAT means a device behind it has no public address of its own at all, and **cannot be contacted first** by an outside party without additional configuration (this is exactly why hosting a server, or certain peer-to-peer applications like some configurations of Module 02's BitTorrent, can require manual "port forwarding" setup on a home router).
- **NAT mapping table entries are finite and time-limited** — a NAT device can only track a limited number of simultaneous mappings, and unused mappings are eventually expired, which can occasionally disrupt long-lived or infrequently-active connections.
- **Complicates protocols that embed IP addresses inside their own application-layer data** — since NAT only rewrites the network/transport-layer headers, an application that also mentions its own IP address inside its message content (for some legacy or specialized protocols) can end up referencing an address that's no longer correct after NAT rewriting, requiring special-case handling.

## Best Practices

- When designing a service that needs to be reachable from the public Internet (e.g., a self-hosted server), recognize explicitly that it needs either a public IP address of its own or deliberate NAT configuration (port forwarding) — this isn't automatic, precisely because of NAT's end-to-end-breaking limitation above.
- When debugging "why can't two devices connect directly to each other" for a peer-to-peer-style application, consider NAT as a likely contributing factor before assuming an application-level bug — this is a common, real-world source of exactly this kind of connectivity problem.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "NAT is essentially the same thing as a firewall." | NAT's core purpose is address/port translation to conserve public IPv4 addresses; the fact that it incidentally makes devices behind it hard to reach unsolicited from outside is a side effect, not NAT's actual design goal — a firewall is a distinct mechanism (Module 09) explicitly designed to control traffic based on security policy. |
| "Any device behind a NAT can be reached directly from the public Internet, the same as one with its own public IP." | This is precisely what NAT breaks — an outside party has no way to initiate contact with a specific private-network device unless the NAT device has a corresponding mapping already set up (typically only created by that private device's own outgoing traffic, or via manual port-forwarding configuration). |
| "NAT solves IPv4 address exhaustion permanently, the same way IPv6 does." | NAT is a mitigation, not a permanent structural fix — it reduces how many public addresses are consumed but doesn't expand the address space itself; Topic 5 (IPv6) is the actual long-term structural response to exhaustion. |

## Interview Questions

1. **Q: What specific problem does NAT solve, and what real-world deployment fact makes it so significant?**
   A: It lets many devices on a private network share a single public IPv4 address when communicating with the public Internet, directly mitigating IPv4 address exhaustion — significant because it's deployed in the overwhelming majority of home and many enterprise networks, letting IPv4 continue functioning at scale far longer than its raw 4.3-billion-address ceiling would otherwise have allowed.

2. **Q: How does a NAT device know which private device an incoming reply datagram is meant for?**
   A: It maintains a translation table mapping the public port number it assigned for an outgoing connection back to the originating private device's actual IP address and port; an incoming datagram addressed to that public port is looked up in this table and its destination fields rewritten accordingly.

3. **Q: Why does NAT make it harder to host a server on a home network without extra configuration?**
   A: A NAT translation table entry is normally only created in response to an **outgoing** connection from a private device; an unsolicited incoming connection attempt from the public Internet has no existing mapping to be routed by, so it can't reach the intended private device unless the NAT device is manually configured (port forwarding) to route that traffic there by default.

## Summary

- **NAT** lets many private-network devices share one public IPv4 address, by having a boundary device rewrite source addressing (IP + port) on outgoing datagrams and reverse that rewriting on incoming replies, using a tracked translation table.
- It significantly mitigates IPv4 address exhaustion (Topic 3) with no changes required to the wider Internet, but at the cost of breaking true end-to-end connectivity — a device behind NAT can't be contacted unsolicited from outside without extra configuration.
- NAT is a pragmatic mitigation, not a structural fix — Topic 5 (IPv6) addresses the same underlying exhaustion problem in a fundamentally different, more permanent way.

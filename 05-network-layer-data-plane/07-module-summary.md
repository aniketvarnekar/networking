# Module 05 Summary

## Topic Coverage Verification

Every topic promised in the [Module Overview](00-module-overview.md) has been covered:

- [x] **Network Layer Overview: Forwarding vs. Routing** — the data plane/control plane split that organizes this module and Module 06
- [x] **Router Architecture and Packet Forwarding** — input ports, switching fabric, output ports, routing processor, and precisely where queuing delay/loss occurs
- [x] **IPv4 Addressing and the IP Datagram** — address structure, CIDR/subnetting, and the full IP header including TTL and fragmentation
- [x] **NAT** — the address-sharing mechanism, its mapping-table mechanics, and the end-to-end connectivity it breaks
- [x] **IPv6** — the structural fix for address exhaustion, its simplified header, and real-world transition mechanisms
- [x] **Generalized Forwarding and the SDN Data Plane** — match-action forwarding and how it sets up SDN's centralized control-plane architecture

## Practical Connections

- **Configuring a home network's subnet** (setting a router's IP range) is a direct, hands-on application of Topic 3's CIDR notation.
- **"Why can't my friend connect directly to the game server I'm hosting"** is, essentially always, Topic 4's NAT end-to-end-breaking limitation in disguise — solved in practice by port forwarding, a direct, practical application of that topic.
- **Cloud load balancers and firewalls** you'll configure professionally are real-world instances of Topic 6's match-action generalized forwarding, not a separate, unrelated technology.
- **`traceroute`'s output** (Module 01, Topic 4) is directly explained by Topic 3's TTL field — each successive hop's response corresponds to a datagram whose TTL expired at that specific router.

## Frequently Confused Concepts (Recap)

| Confused pair | The distinction |
|---|---|
| Forwarding vs. routing | Forwarding is the fast, per-packet, local table lookup; routing is the slower, network-wide computation of what that table contains |
| NAT vs. a firewall | NAT's purpose is address/port translation to conserve public addresses; making devices hard to reach unsolicited is a side effect, not NAT's design goal |
| IPv6 vs. NAT | NAT is a mitigation that lets IPv4 keep functioning despite exhaustion; IPv6 is the structural fix (a vastly larger address space) for the same underlying problem |
| Traditional forwarding vs. generalized (match-action) forwarding | Traditional forwarding is the special case where matching only considers the destination address and the action is always "forward" — match-action generalizes both dimensions |

## What's Next

Module 05 explained how a packet gets forwarded once a router's forwarding table already has the correct entry — but it deliberately left open exactly how that entry got there in the first place. **Module 06 — Network Layer: Control Plane** answers that question directly: the actual routing algorithms (link-state and distance-vector) that compute paths across a network, the real protocols (OSPF, BGP) that implement them at Internet scale, and the centralized SDN controller architecture that Module 05's final topic set up.

Type **"Continue"** when you're ready for Module 06.

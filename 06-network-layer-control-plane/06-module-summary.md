# Module 06 Summary

## Topic Coverage Verification

Every topic promised in the [Module Overview](00-module-overview.md) has been covered:

- [x] **Routing Algorithms: Link-State vs. Distance-Vector** — global-topology vs. local-exchange approaches, and the count-to-infinity failure mode
- [x] **Intra-AS Routing: OSPF** — Autonomous Systems, why link-state fits within one, and OSPF's area mechanism
- [x] **Inter-AS Routing: BGP** — path-vector routing, and why BGP is fundamentally policy-driven rather than purely shortest-path-driven
- [x] **ICMP and Network Management** — ICMP's role, and the mechanics of `ping` and `traceroute` (the latter finally fully explained after being previewed in Module 01)
- [x] **The SDN Control Plane** — the centralized-controller model, compared directly against OSPF/BGP's fully distributed approach

## Practical Connections

- **A BGP misconfiguration causing a real, wide-scale internet outage** — a category of incident that periodically makes news — is now something you can explain mechanically: an AS incorrectly advertising routes for address space it doesn't control, and other ASes' policy-driven route selection propagating that error.
- **`traceroute`'s output**, now fully explained (Topic 4), is a tool you should feel comfortable both running and correctly interpreting, including recognizing when a "no response" hop is an ICMP-blocking artifact rather than genuine unreachability.
- **A cloud provider's internal network** you might work with professionally very likely uses SDN-style centralized control (Topic 5) rather than traditional per-router OSPF/BGP-style logic, specifically for the global-optimization advantages this module covered.
- **"Why did my traffic take a weird path to a nearby server"** is very often a direct, real consequence of Topic 3's policy-driven BGP route selection — a legitimate business/technical decision, not a bug.

## Frequently Confused Concepts (Recap)

| Confused pair | The distinction |
|---|---|
| Link-state vs. distance-vector | Link-state broadcasts complete topology for local computation; distance-vector exchanges only distance estimates with immediate neighbors |
| Intra-AS (OSPF) vs. inter-AS (BGP) routing | OSPF routes within one administratively-unified network; BGP routes between many independent, self-interested networks with no central authority |
| Distance-vector vs. path-vector | Path-vector (BGP) exchanges full AS-paths, not just cost estimates, directly enabling loop detection that plain distance-vector lacks |
| BGP's actual route selection vs. "shortest path" | BGP selection is policy-driven (business/technical preferences), not purely a shortest-AS-path computation |
| Traditional distributed routing vs. SDN | Traditional: every router runs its own routing logic independently; SDN: a centralized controller computes all decisions, routers only execute match-action rules |

## What's Next

Modules 05–06 completed the network layer: how a packet gets forwarded (data plane) and how the tables guiding that forwarding actually get built (control plane) — a full picture of getting a datagram from any host to any other host on the Internet. But every network layer datagram still has to cross individual physical/wireless links to get anywhere at all, one hop at a time. **Module 07 — Link Layer & LANs** goes one layer further down: how a single hop actually works, how Ethernet and switches move frames within a local network, and how ARP bridges the gap between IP addresses (this module) and the link-layer addresses Module 07 introduces.

Type **"Continue"** when you're ready for Module 07.

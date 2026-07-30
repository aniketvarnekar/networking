# Inter-AS Routing: BGP

## Learning Objectives

By the end of this section you should be able to:
- Explain why inter-AS routing needs a fundamentally different kind of protocol than intra-AS routing
- Describe BGP's path-vector approach and how it differs from pure distance-vector (Topic 1)
- Explain why BGP is fundamentally policy-driven rather than purely shortest-path-driven

## Prerequisites

- [Routing Algorithms: Link-State vs. Distance-Vector](01-routing-algorithms-link-state-vs-distance-vector.md)
- [Intra-AS Routing: OSPF](02-intra-as-routing-ospf.md) — the contrast with this topic is the entire point

## Motivation

This topic is where Module 01's "no central authority, tens of thousands of independently-operated ISPs" description of the Internet becomes directly, mechanically relevant to a specific protocol. BGP is arguably the single protocol most responsible for the Internet actually functioning as one interconnected network despite having no central owner — and its design reflects that decentralized reality in almost every one of its choices.

## Problem Statement

Topic 2 established that OSPF works well *within* a single AS precisely because one administrative authority controls the whole thing. Between different ASes, none of those simplifying assumptions hold: there is no single authority, ASes may not trust each other's internal routing information fully, and — critically — different ASes often have genuinely different, even conflicting, **business reasons** for preferring one route over another, reasons that have nothing to do with which path is technically shortest. A protocol for routing *between* ASes has to work despite all of this.

## Concept

### Why OSPF-style link-state routing doesn't work here

Link-state routing (Topic 1) requires broadcasting complete topology information to every participating router, and implicitly assumes every participant is a trusted, cooperative member of one coordinated system. Neither assumption holds between independent ASes: no ISP wants to (or safely can) broadcast its complete internal topology to every other ISP on Earth, and no ISP can simply trust every other ISP's self-reported information without question. Inter-AS routing needs an approach that works with much less shared trust and much less complete information exchange.

### BGP: path-vector routing

**BGP (Border Gateway Protocol)** is the (essentially singular) protocol used for inter-AS routing across the entire Internet. It uses a **path-vector** approach — closely related in spirit to Topic 1's distance-vector idea, but with one crucial addition: instead of routers exchanging just a *distance estimate* to a destination, BGP routers exchange the **entire sequence of ASes** a route would pass through to reach a given destination.

```
BGP advertisement (simplified):

  "To reach destination network X, the path is:
   AS 65001 → AS 65002 → AS 65003"

  (Not just a cost number — the FULL sequence of ASes
   a packet would traverse.)
```

This single design choice solves a real problem distance-vector's plain cost-number approach has: because the full AS-path is included, a receiving AS can immediately detect (and simply refuse to use) any route whose path includes its own AS already — directly preventing a whole category of routing loop, without needing anything resembling Topic 1's count-to-infinity mitigations at all. It also gives each AS genuine, direct visibility into *which* other networks a given route actually passes through — information a plain distance estimate could never provide, and information that turns out to be essential for the next point.

### BGP is fundamentally policy-driven, not purely shortest-path-driven

This is the single most important, and most commonly under-appreciated, fact about BGP: **it does not simply pick the shortest available AS-path.** Each AS applies its own **routing policy** — a set of business and technical preferences — when choosing among multiple valid routes it's been offered, and when deciding which routes to even advertise onward to its own neighbors in the first place.

Real, concrete reasons an AS might prefer a *longer* path over a shorter one, or refuse to advertise certain routes to certain neighbors at all:

| Policy consideration | Example reasoning |
|---|---|
| **Commercial relationships** | An ISP may prefer routing through a business partner it has a favorable transit agreement with, even if a technically shorter path exists through a non-partner |
| **Cost** | Sending traffic through one particular neighboring AS might be significantly cheaper (per existing contracts) than another, regardless of path length |
| **Traffic engineering** | An AS might deliberately prefer to keep certain traffic on paths it directly controls for performance or capacity-management reasons |
| **Not wanting to act as a "transit" AS for unrelated third parties** | An AS might deliberately refuse to advertise routes that would cause unrelated traffic to flow through its own network, since carrying someone else's traffic for free provides it no business benefit |

This is a genuine, structural difference from Topic 1–2's algorithms, which were framed purely around minimizing some notion of cost/distance. BGP's designers deliberately built it to accommodate policy, precisely because inter-AS routing operates in a world of independent businesses with independent incentives (Module 01's decentralized Internet), not a single organization optimizing one unified objective the way OSPF can within a single AS.

## Real-World Analogy

If OSPF (Topic 2) is like one company's internal shipping department choosing the fastest internal route between its own warehouses (because it fully controls, and only cares about optimizing, its own logistics), BGP is like the actual, real-world business of international freight shipping between competing companies: a shipment's route between two unrelated companies' warehouses isn't chosen purely by "which physical path is shortest" — it's shaped by which shipping partners have existing contracts with each other, which routes a given carrier is contractually or strategically unwilling to offer, and which partnerships are simply more profitable, even if a geometrically shorter route technically exists. Each carrier in this chain reveals to its partners which onward routes it's able to offer (a path-vector-style advertisement) but decides for itself, based on its own business interests, which of the available options to actually use or offer further onward.

## Advantages of BGP's Design

- **Requires no shared trust or complete topology visibility** between independent ASes, unlike link-state routing — each AS only needs to advertise and evaluate AS-paths, not its full internal topology.
- **Directly prevents inter-AS routing loops** by letting an AS immediately recognize and reject any path that already includes itself, using the full AS-path information path-vector routing provides.
- **Accommodates real business and policy considerations**, which is not an unfortunate compromise but a genuine requirement for a protocol operating across tens of thousands of independently-operated, commercially-motivated networks (Module 01).

## Limitations / Failure Modes

- **BGP does not guarantee the globally "best" (e.g., shortest) path is ever chosen** — by design, policy can and often does override pure path-length optimization, which can occasionally produce routes that seem technically suboptimal from a purely "shortest path" perspective, but reflect entirely legitimate real-world business considerations.
- **Misconfiguration by a single AS can have outsized, real-world impact** — because BGP relies substantially on each AS's own self-reported advertisements, an AS mistakenly (or maliciously) advertising incorrect routes for address space it doesn't actually control can, in real, documented internet history, cause significant, wide-reaching traffic misdirection before the error is caught and corrected — a genuine security/robustness consideration touched on further in Module 09.
- **Convergence after a major topology change can be slow** at Internet scale, given the sheer number of independent ASes and policy considerations that may need to be re-evaluated.

## Best Practices

- When explaining why internet traffic between two points sometimes takes a seemingly "roundabout" real-world path, cite BGP's policy-driven nature directly — this is very often the actual explanation, not a routing malfunction.
- When reasoning about internet-scale reliability and security, recognize BGP's reliance on self-reported AS advertisements as a real, structural consideration (Module 09 discusses network security more broadly) — not an obscure edge case.

## Interview Questions

1. **Q: Why can't OSPF (or link-state routing generally) be used for routing between independent Autonomous Systems?**
   A: Link-state routing requires broadcasting complete topology information to every participant and implicitly assumes full mutual trust and cooperation — neither holds between independently-operated, commercially-competing ASes, none of which wants to (or safely can) share its complete internal topology with every other network on the Internet.

2. **Q: What is path-vector routing, and how does it differ from plain distance-vector routing?**
   A: Instead of exchanging just a distance/cost estimate to a destination, path-vector routing (used by BGP) exchanges the entire sequence of ASes a route would traverse — this extra information lets a receiving AS directly detect and reject any path that already includes itself, directly preventing a category of routing loop that plain distance-vector approaches are more vulnerable to.

3. **Q: Why is it inaccurate to describe BGP as "the algorithm that finds the shortest path between two networks on the Internet"?**
   A: BGP route selection is fundamentally policy-driven — each AS applies its own business and technical preferences (commercial relationships, cost, traffic engineering, unwillingness to serve as free transit for unrelated traffic) when choosing among available routes, and these policy considerations frequently override pure path-length minimization.

## Summary

- **BGP** is the protocol used for inter-AS routing across the Internet, using a **path-vector** approach — exchanging full AS-paths rather than plain distance estimates, which directly prevents a class of routing loop that pure distance-vector routing is more vulnerable to.
- BGP is fundamentally **policy-driven**, not purely shortest-path-driven — each independently-operated AS applies its own business and technical preferences when selecting and advertising routes, reflecting the Internet's decentralized, commercially-motivated structure (Module 01).
- This is a genuinely different problem, and a genuinely different kind of protocol, from Topic 2's OSPF — intra-AS routing optimizes one organization's own network; inter-AS routing coordinates many independent, self-interested organizations with no central authority.

# Intra-AS Routing: OSPF

## Learning Objectives

By the end of this section you should be able to:
- Define an Autonomous System (AS) and explain why it's the right unit for organizing Internet-scale routing
- Explain why intra-AS routing can afford to use a link-state approach
- Describe OSPF's core operation and its use of "areas" for scalability

## Prerequisites

- [Routing Algorithms: Link-State vs. Distance-Vector](01-routing-algorithms-link-state-vs-distance-vector.md)

## Motivation

Topic 1 covered link-state routing in the abstract. This topic shows it as a real, deployed protocol, and — just as importantly — introduces the **Autonomous System** concept, which is the organizing idea that lets Internet-scale routing be broken into manageable pieces at all, directly setting up Topic 3's very different approach to routing *between* those pieces.

## Problem Statement

The Internet (Module 01) is not one single network — it's built from many independently-operated networks (ISPs, universities, companies), each with its own internal topology and its own administrative control. A routing algorithm designed to work *within* one such organization's own network can reasonably make assumptions (like "broadcasting complete topology information to everyone is fine") that would be completely impractical applied to the *entire* Internet at once, across every independently-operated network simultaneously.

## Concept

### Autonomous Systems (ASes)

An **Autonomous System (AS)** is a network (or group of routers) under a single administrative authority's control — a single company, university, or ISP's own network, along with whatever internal routing policy that organization chooses to run within it. The Internet, from this perspective, is a large number of interconnected ASes, each independently managed, each internally free to run whatever routing protocol and policy it prefers.

This single organizing idea is precisely what makes it reasonable to have two structurally different kinds of routing:

- **Intra-AS routing** (this topic) — routing *within* a single AS, where the network is of a manageable size, and the whole thing is under one administrative authority that can mandate a single, consistent protocol for everyone inside it.
- **Inter-AS routing** (Topic 3) — routing *between* different, independently-operated ASes, where no single authority controls everything, and each AS may have its own distinct, even conflicting, business/policy priorities about how it wants its traffic routed.

### Why intra-AS routing can use link-state

Because a single AS is (relatively) bounded in size and under one administrative authority, link-state routing's requirement — broadcasting complete topology information to every router — becomes practical: the AS's operator can mandate that every router within it participate in this broadcast, and the total number of routers involved is small enough (compared to the entire Internet) that the broadcast/storage overhead is manageable. This is exactly why link-state routing (Topic 1) is a genuinely reasonable choice for intra-AS routing, in a way it would not be for Internet-scale, inter-AS routing (Topic 3).

### OSPF: a real link-state intra-AS protocol

**OSPF (Open Shortest Path First)** is a widely-deployed, real-world implementation of the link-state approach from Topic 1, used for routing within a single AS:

- Every OSPF router **floods** information about its own directly-connected links to every other router in the AS (Topic 1's link-state broadcast, concretely).
- Every router uses this complete, shared topology information to independently compute shortest paths (classically, using a Dijkstra's-algorithm-style computation, per Topic 1) to every other router/subnet within the AS.
- Routers exchange periodic, small "hello" messages with their direct neighbors to detect failures quickly, and re-flood updated link information whenever a genuine topology change (like a link going down) is detected — triggering every router to recompute its shortest paths from the newly updated complete picture.

### OSPF areas: managing scale within a large AS

Even within a single AS, if the AS itself grows very large (many hundreds or thousands of routers), broadcasting complete topology information to literally every router can still become a real scalability concern. OSPF addresses this by allowing a large AS to be divided into multiple **areas** — each area runs its own internal link-state flooding and computation (as if it were a smaller, self-contained link-state network), and a designated **backbone area** interconnects the different areas, with routers on area boundaries summarizing (rather than fully re-flooding) topology information between areas.

```
              Backbone Area (Area 0)
                    │        │
        ┌───────────┘        └───────────┐
    Area 1                             Area 2
  (its own internal                (its own internal
   link-state flooding,              link-state flooding,
   fully detailed only               fully detailed only
   within this area)                 within this area)
```

This is a direct, practical response to link-state routing's core scalability limitation identified in Topic 1 — hierarchically bounding *how much* complete-topology information any single router actually needs to hold and process, rather than abandoning the link-state approach altogether.

## Real-World Analogy

An Autonomous System is like one company's entire internal organizational structure — the company can mandate exactly one internal communication policy (its choice of intra-AS protocol, like OSPF) for every department, because it has complete administrative authority over its own org chart. OSPF's area structure is like a large multinational company deciding that every regional office keeps a complete, detailed org chart of just its own region (an "area"), while only a summarized, higher-level chart of *other* regions needs to be shared company-wide through a central headquarters (the backbone area) — full detail where it's actually needed locally, summarized information everywhere else, keeping the total amount of information any single office needs to track manageable even as the whole company grows large.

## Advantages of OSPF and the Intra-AS/Inter-AS Split

- **Link-state routing's fast, accurate convergence** (Topic 1) is genuinely achievable within the bounded scope of a single AS, where broadcasting complete topology is administratively and practically feasible.
- **OSPF's area mechanism** extends this approach to large ASes without abandoning link-state's benefits, by hierarchically bounding the scope of full topology detail any one router needs.
- **The AS as an organizing unit** cleanly separates "routing within my own network, where I have full authority and can mandate anything" from "routing between my network and everyone else's, where I have no such authority" (Topic 3) — a genuinely necessary distinction at Internet scale.

## Limitations

- **OSPF (and link-state generally) still doesn't scale to the entire Internet** — even with areas, it remains fundamentally a tool for routing *within* a single administratively-bounded network, not between the tens of thousands of independent ASes that make up the whole Internet (Topic 3's problem).
- **A misconfigured or malfunctioning router flooding incorrect link-state information** can, within its AS, cause every other router to compute incorrect paths from that bad information — a real operational risk inherent to the link-state approach's trust in every participant's broadcast being accurate.

## Best Practices

- When designing or reasoning about a large organization's internal network, consider an OSPF-style area structure specifically when the network has grown large enough that full, flat link-state flooding across the entire organization would become a genuine scalability concern.
- Always be precise about which routing problem is being discussed: "routing within my organization's network" (intra-AS, this topic) and "routing between my organization's network and the rest of the Internet" (inter-AS, Topic 3) are genuinely different problems, solved by genuinely different tools.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "OSPF is used for routing across the whole Internet." | OSPF is an intra-AS protocol, used for routing within a single administratively-bounded network; routing between independent ASes is a fundamentally different problem, solved by BGP (Topic 3). |
| "An Autonomous System is just another name for a subnet (Module 05)." | A subnet (Module 05) is a single, small set of directly-reachable devices; an AS is a much larger administrative unit that can contain many subnets and many routers, all under one organization's routing policy control. |
| "OSPF areas exist to enforce security boundaries between departments." | Areas exist specifically to manage link-state routing's scalability by bounding how much full topology detail any one router needs to process — not as a security or access-control mechanism (that's a separate concern, touched on in Module 09). |

## Interview Questions

1. **Q: What is an Autonomous System, and why does it matter for how Internet routing is organized?**
   A: A network (or group of routers) under a single administrative authority's control. It matters because it's the unit that separates "routing within one organization's network, where a single consistent protocol can be mandated" (intra-AS, this topic) from "routing between independent organizations' networks, where no single authority exists" (inter-AS, Topic 3) — a distinction necessary at Internet scale.

2. **Q: Why is link-state routing (via OSPF) a reasonable choice within a single AS, when Topic 1 noted it doesn't scale to arbitrarily large networks?**
   A: A single AS is bounded in size and under one administrative authority that can mandate every router's participation in complete-topology flooding — practical at that scale, unlike the entire Internet's tens of thousands of independent, uncoordinated ASes.

3. **Q: What problem do OSPF areas solve, and how?**
   A: They address link-state routing's scalability limit even within a single, very large AS, by dividing it into areas that each perform their own internal, full-detail link-state flooding, while only summarized topology information (rather than full detail) is shared between areas via a central backbone area.

## Summary

- An **Autonomous System (AS)** is a network under one administrative authority — the organizing unit that separates intra-AS routing (this topic) from inter-AS routing (Topic 3).
- **OSPF** is a real, widely-deployed link-state protocol (Topic 1) used for intra-AS routing, where broadcasting complete topology information to every router is practical given the AS's bounded size and single administrative authority.
- **OSPF areas** extend link-state routing's viability to very large ASes by hierarchically bounding how much full topology detail any single router needs to process.

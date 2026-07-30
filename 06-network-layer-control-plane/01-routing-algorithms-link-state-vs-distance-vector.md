# Routing Algorithms: Link-State vs. Distance-Vector

## Learning Objectives

By the end of this section you should be able to:
- Explain what a routing algorithm's job actually is, precisely
- Describe the core idea behind link-state algorithms (global topology knowledge)
- Describe the core idea behind distance-vector algorithms (local, iterative information exchange)
- Explain the "count-to-infinity" problem and why it's specific to distance-vector approaches

## Prerequisites

- Module 05, Topic 1: [Network Layer Overview: Forwarding vs. Routing](../05-network-layer-data-plane/01-network-layer-overview-forwarding-vs-routing.md)

## Motivation

This topic is the shared theoretical foundation for both Topic 2 (OSPF, a real link-state protocol) and Topic 3 (BGP, which — while genuinely distinct in important ways — borrows ideas from distance-vector thinking). Understanding both algorithm families abstractly, before meeting any real protocol, makes it far easier to see which specific problem each real protocol is actually solving.

## Problem Statement

Given a network represented as a graph — nodes (routers) connected by edges (links), each edge having some "cost" (which might represent delay, distance, or a policy-based weight) — how does a router figure out the best next hop toward every possible destination? And critically: does every router need to know the entire network's layout to do this, or can it figure out good decisions using only local information exchanged with its immediate neighbors?

## Concept

### Link-state algorithms: global knowledge, centralized-style computation

In a **link-state** approach, every router in the network **broadcasts** information about its own directly-connected links (which neighbors it's connected to, and at what cost) to **every other router** in the network — meaning every router eventually ends up with a complete, identical picture of the entire network's topology.

Once a router has this complete picture, it can run a shortest-path computation (classically, an algorithm like Dijkstra's) **entirely locally**, using only information it already has, to compute the best path from itself to every possible destination — no further communication with other routers is needed once the topology information has been distributed.

```
Every router broadcasts its own link information to ALL other routers:

  Router A: "I connect to B (cost 2) and C (cost 5)"
  Router B: "I connect to A (cost 2) and C (cost 1)"
  Router C: "I connect to A (cost 5) and B (cost 1)"

                    │
                    ▼
  Every router now independently has the SAME complete
  picture of the whole network, and computes its own
  shortest paths from that complete picture, locally.
```

### Distance-vector algorithms: local knowledge, iterative, distributed computation

In a **distance-vector** approach, by contrast, a router **never** gets a complete picture of the network. Instead, each router only knows the cost to reach each destination **as currently estimated by each of its own immediate neighbors**, and iteratively updates its own estimates based on this limited, local information:

A classic distance-vector update rule (closely related to the **Bellman-Ford** algorithm): a router's estimated cost to reach some destination `D` is the minimum, over all its neighbors, of (the cost to reach that neighbor) + (that neighbor's own currently-believed cost to reach `D`). Routers exchange these cost estimates with their immediate neighbors only, repeatedly, and over successive rounds of this exchange, the estimates gradually converge to correct shortest-path values — **without any router ever needing the complete, global topology picture** that link-state routing requires.

```
Router A only ever talks to its immediate neighbors, exchanging
DISTANCE ESTIMATES (not full topology information):

  A asks neighbor B: "what's your current best cost to reach D?"
  B replies: "5"
  A computes: cost(A→B) + 5 = my own new best estimate, IF
              this is better than what I already had.

  This repeats, neighbor by neighbor, round by round, until
  estimates across the whole network stabilize — with NO
  router ever seeing the full topology at once.
```

### The trade-off, compared directly

| | Link-state | Distance-vector |
|---|---|---|
| **Information each router ultimately has** | Complete global topology | Only its neighbors' current distance estimates |
| **Computation** | Each router independently runs a full shortest-path computation over the complete topology it received | Each router performs a small, repeated, local update based only on neighbor exchanges |
| **Communication pattern** | Broadcast (every router's link info reaches every other router) | Only between immediate neighbors |
| **Reaction to a change (e.g., a link cost changing)** | The affected router re-broadcasts updated information; all routers eventually get the update and recompute | The change propagates gradually, hop by hop, through repeated neighbor exchanges — can take longer to fully converge |

### The count-to-infinity problem (a distance-vector-specific failure mode)

Distance-vector's local, iterative nature introduces a genuinely subtle failure mode that link-state (with its complete, directly-computed global picture) doesn't share. Consider three routers in a line, A–B–C, where B's best route to C currently goes directly, and A's best route to C currently goes through B. If the direct link between B and C suddenly fails (B's true cost to reach C should jump to "infinity" — unreachable), but before B has fully updated and informed A of this, A might still believe (based on B's *previous*, now-stale, advertised cost) that going through B is a good way to reach C. If A, still believing this stale information, tells B "I can reach C at some cost," B might briefly (and incorrectly) start believing it can reach C by routing back through A — even though A's own route was itself relying on B in the first place. This can create a cycle of gradually increasing, mutually-reinforced-but-wrong cost estimates between A and B, each slowly "counting up" toward recognizing the destination is actually unreachable, rather than immediately and correctly recognizing this — hence the name **count-to-infinity**.

This problem is specific to distance-vector's design (each router only trusting locally-exchanged, potentially-stale summary information from neighbors, without ever seeing the full picture that would immediately reveal the contradiction) — link-state routing, by broadcasting complete, directly-verifiable topology information to everyone, doesn't have an equivalent failure mode of quite this same shape, since every router can directly see that the B-C link is actually down, rather than relying on a neighbor's potentially-stale summary of it.

(Various practical mitigations for count-to-infinity exist in real distance-vector protocols — this course covers the problem's existence and cause conceptually, which is what matters for understanding *why* real protocols include such mitigations, rather than the mitigations' full mechanical detail.)

## Real-World Analogy

Link-state routing is like every branch of a company receiving a complete, identical, constantly-updated org chart of the entire company from headquarters, and each branch independently figuring out, from that complete chart, the best way to route an internal request to any other branch — nobody needs to ask around; they just consult their own copy of the full picture. Distance-vector routing is like a game of "telephone" played with useful information instead of a fixed message: each person only ever tells their immediate neighbors "here's my current best guess for how far away Bob's office is," and everyone gradually updates their own guess based only on what their immediate neighbors currently believe — usually converging on the right answer over several rounds, but occasionally getting briefly, mutually confused if two neighbors are each unknowingly relying on stale information the other originally provided.

## Advantages and Disadvantages

| | Link-state | Distance-vector |
|---|---|---|
| **Advantage** | Each router computes shortest paths from a complete, accurate picture — generally faster, more reliable convergence, no count-to-infinity-style failure mode | Requires far less information exchange overall — no router ever needs to broadcast to or store the entire network's topology, which scales more gracefully in terms of per-router memory/communication for very large networks |
| **Disadvantage** | Broadcasting complete topology information to every router doesn't scale gracefully to an arbitrarily large network (this is directly relevant to Topic 3's BGP discussion, at Internet scale) | Can suffer from slow convergence and the count-to-infinity problem after certain kinds of link failures |

## Best Practices

- When evaluating (or being asked about) a routing algorithm choice, explicitly ask: does this network's scale favor complete-topology broadcasting (link-state, practical within a single, moderately-sized organization — Topic 2) or does it need the lower per-node overhead of local-only exchange (distance-vector-flavored ideas, relevant to some aspects of Topic 3's Internet-scale problem)?
- When explaining a routing-related network incident, consider whether observed slow convergence or transient inconsistency matches the count-to-infinity pattern before assuming an unrelated cause.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "Distance-vector routers eventually get the same complete topology picture as link-state routers, just more slowly." | They don't — a distance-vector router never receives the full topology at all; it only ever holds distance *estimates* derived from repeated, local neighbor exchanges, which is a structurally different kind of information than link-state's complete, directly-computed picture. |
| "Count-to-infinity can happen in link-state routing too, just less often." | It's a failure mode specifically arising from distance-vector's reliance on potentially-stale, locally-exchanged summary information; link-state's complete, directly-broadcast topology picture doesn't create the same structural blind spot. |
| "Link-state is strictly better, so distance-vector approaches are obsolete." | Link-state's requirement that every router broadcast to and store the complete topology doesn't scale gracefully to arbitrarily large networks — distance-vector-style, local-only exchange remains relevant precisely where that broadcast/storage cost would be prohibitive. |

## Interview Questions

1. **Q: What's the fundamental difference in what information a link-state router vs. a distance-vector router ultimately has?**
   A: A link-state router ends up with a complete picture of the entire network's topology (via broadcast from every other router) and computes shortest paths locally from that complete picture. A distance-vector router never gets the complete picture — it only holds distance estimates derived from repeated, local exchanges with its immediate neighbors.

2. **Q: What causes the count-to-infinity problem, and why is it specific to distance-vector routing?**
   A: It arises when a link failure isn't yet fully known throughout the network, and two neighboring routers each rely on the other's stale, previously-advertised distance estimate, mutually reinforcing an incorrect (and only gradually increasing) cost rather than immediately recognizing the destination has become unreachable. It's specific to distance-vector because routers there only ever see locally-exchanged summaries, not the complete, directly-verifiable topology that link-state routing broadcasts to everyone.

3. **Q: Why doesn't link-state routing scale gracefully to an arbitrarily large network, such as the entire Internet?**
   A: It requires every router to broadcast its link information to, and store the complete topology received from, every other router in the network — for a network with an enormous number of routers (Internet scale), this broadcast and storage cost becomes impractical, which is part of why Topic 3's BGP takes a structurally different approach for routing between independent networks.

## Summary

- **Link-state** routing broadcasts complete topology information to every router, letting each compute shortest paths locally from a full, shared picture.
- **Distance-vector** routing exchanges only distance estimates between immediate neighbors, iteratively converging without any router ever holding the complete topology.
- Distance-vector's reliance on potentially-stale, locally-exchanged information can cause the **count-to-infinity** problem after certain link failures — a failure mode link-state's complete-topology approach doesn't share.
- Neither approach is universally superior — the trade-off (complete-picture broadcast cost vs. slower, more failure-prone local convergence) directly motivates why Topics 2–3 cover two structurally different real-world protocols.

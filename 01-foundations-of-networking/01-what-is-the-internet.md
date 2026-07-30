# What Is a Network? What Is the Internet?

## Learning Objectives

By the end of this section you should be able to:
- Define what a computer network is, in general
- Describe the Internet using its **physical (nuts-and-bolts) view**: hosts, links, routers, ISPs
- Describe the Internet using its **service view**: an infrastructure that application programs are built on top of
- Name the core physical components of the Internet and what each one does

## Prerequisites

None — this is the starting point of the entire course.

## Motivation

Before learning any protocol, you need a mental map of the physical "stuff" a protocol actually runs on and coordinates. If you learn protocol names (HTTP, TCP, IP) before you know what a router or a link even is, those names stay abstract and don't stick. This topic gives you the map; everything else in the course fills in detail on top of it.

## Problem Statement

Suppose you have two computers, on opposite sides of the planet, made by different manufacturers, running different operating systems. You want to send a message from one to the other.

For this to work at all, several completely different problems need solving simultaneously:
- **Physical connection** — there needs to be *some* physical (or wireless) path connecting them, even indirectly through many intermediate machines.
- **Finding a path** — out of the millions of possible routes through those intermediate machines, something has to pick one.
- **Reliability** — the intermediate machines may be overloaded, may drop your data, or may reorder it. Something has to compensate for this.
- **Meaning** — even once bytes arrive intact, the receiving computer has to know how to interpret them as "a web page," "an email," or "a video frame."

A **computer network**, in general, is any collection of computing devices connected in a way that lets them exchange data. The **Internet** is one specific computer network — the largest one that exists — built from an enormous, decentralized collection of smaller networks all agreeing to speak a common set of rules.

## Concept

### Two ways to describe the Internet

The Internet can be described in two complementary ways. Neither is "more correct" — you need both.

#### 1. The physical ("nuts and bolts") view

The Internet is a network of networks, made of these physical pieces:

| Component | What it is |
|---|---|
| **End systems (hosts)** | The devices that actually run applications: your laptop, your phone, a company's web server, a smart thermostat. Everything else in the network exists purely to move data *between* end systems. |
| **Links (communication links)** | The physical (or wireless) medium data travels over: fiber-optic cable, copper cable, radio spectrum (Wi-Fi, cellular), satellite. Every link has a **bandwidth** — the maximum rate, in bits per second, at which it can transmit data. |
| **Packet switches** | Devices that receive data arriving on one link and forward it out on another, moving it one hop closer to its destination. The two main kinds you'll meet are **routers** (used in the network core, forward based on destination address) and **link-layer switches** (used within a single local network — Module 07). |
| **Routes / paths** | The specific sequence of links and packet switches that a piece of data travels through, from source end system to destination end system. |
| **ISPs (Internet Service Providers)** | Organizations that own and operate networks of links and routers, and sell access to them. No single organization owns "the Internet" — it's a voluntary interconnection of tens of thousands of independently-operated ISPs (home/mobile ISPs, regional ISPs, and a small number of enormous **tier-1 ISPs** that form the Internet's global backbone). |

```
   End System                                                    End System
   (your laptop)                                              (a web server)
        │                                                            │
        │ link (e.g., home Wi-Fi)                     link (data center network)
        │                                                            │
   ┌────┴────┐        ┌─────────┐        ┌─────────┐        ┌────────┴───┐
   │  Home   │────────│ Regional│────────│  Tier-1 │────────│  Server's  │
   │  ISP    │  link  │  ISP    │  link  │  ISP    │  link  │    ISP     │
   │ router  │        │ router  │        │ router  │        │  router   │
   └─────────┘        └─────────┘        └─────────┘        └────────────┘

   Every box in the middle is a "packet switch" (a router). Your data hops
   router-to-router until it reaches an ISP that has a direct link to the
   destination end system.
```

All of these pieces — end systems, links, and packet switches — run **protocols** that control the sending and receiving of information. A protocol is simply an agreed-upon set of rules two or more communicating parties follow. You'll meet dozens of specific protocols throughout this course (HTTP, TCP, IP, Ethernet...); every single one of them exists to solve one piece of the "make two arbitrary machines communicate reliably" problem.

#### 2. The service view

Zoom out, and the Internet is also an **infrastructure that provides services to applications**. From this view, you don't care about routers or fiber cables at all — you care about what capability the network gives you as an application developer.

The Internet offers two main kinds of service to the applications running on end systems:
- A **connection-oriented, reliable** service (used by protocols like TCP, Module 03) — "give this exact stream of bytes to the other end, in order, with nothing missing, or tell me it failed."
- A **connectionless, unreliable** service (used by protocols like UDP, Module 03) — "send this individual message toward the other end; no promises about order or delivery, but it's fast and has low overhead."

Every application you use daily — a browser, a video call, a game — is built entirely on top of one of these two services, without needing to know anything about the routers and links underneath. This is the entire point of the **layering** idea you'll learn in Topic 5: the service view is what the layer above sees; the physical view is what actually implements it underneath.

## Real-World Analogy

Think of the Internet like the global postal system.

- **End systems** are houses and offices — the actual senders and recipients of mail.
- **Links** are the roads, rail lines, and flight paths trucks and planes travel on.
- **Packet switches (routers)** are sorting facilities and post offices — a letter arrives, gets read just enough to know which facility to forward it to next, and gets sent on the next leg of its journey.
- **ISPs** are the postal companies and carriers (your local post office, a regional freight company, an international carrier) — no single company owns the entire global mail system; they interconnect and agree to hand off each other's mail.
- The **service view** is what you experience as a customer: you drop a letter in a mailbox (an unreliable, "best-effort" service — no guarantee it arrives) or you pay for tracked, signature-required courier delivery (a reliable service) — either way, you never see the sorting facilities or delivery trucks doing the actual work.

## Advantages of This Model

- **Decentralization** — no single entity owns or controls the whole Internet, which makes it resistant to any single point of failure or control.
- **Heterogeneity is hidden** — a home Wi-Fi link, a fiber backbone link, and a satellite link are all wildly different physically, but a packet switch treats them uniformly as "a link with some bandwidth," which is what makes the whole system composable.
- **Separation of concerns** — because applications only need the *service view*, application developers never need to understand routing, fiber optics, or radio spectrum to build a working app.

## Limitations / Failure Modes

- **No central authority** means coordination (addressing schemes, routing policy, security) has to happen through voluntary standards bodies and business agreements between ISPs, which is slower and messier than if one company controlled everything.
- **Physical view complexity is real, not optional** — even though applications don't need to know about it, someone (network engineers, protocol designers) has to solve the hard problems of routing, congestion, and physical medium limitations, and those problems only get harder as the Internet grows.
- Any single link or router can fail or become congested; the network's resilience comes from having many alternate paths, not from any individual component being unbreakable.

## Best Practices

- When you meet a new protocol later in this course, immediately ask: "is this solving a physical-view problem (routing, framing, error detection) or a service-view problem (what guarantee does this give an application)?" This single question will keep you oriented across all ten modules.
- When debugging a real network issue, mentally separate "is this an end-system problem, a link problem, or a packet-switch problem?" — it's the fastest way to narrow down where to look.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "The Internet is basically one big computer network run by one organization." | It's a voluntary interconnection of tens of thousands of independently-run networks (ISPs), with no central owner. |
| "A router and a switch are the same thing." | Both are packet switches, but routers forward based on network-layer (IP) addresses across networks, while (link-layer) switches forward within a single local network based on link-layer addresses — this distinction is covered in full in Modules 05–07. |
| "Bandwidth and 'speed of light delay' are the same kind of thing." | Bandwidth is a *rate* (bits/second) a link can carry; propagation delay is *time* for a bit to physically travel a link's length. They're independent — Topic 4 covers both precisely. |

## Interview Questions

1. **Q: What is the difference between the physical view and the service view of the Internet?**
   A: The physical view describes the actual hardware: end systems, links, packet switches (routers), and the ISPs that own them. The service view describes what capability the network exposes to applications (e.g., reliable byte-stream delivery vs. best-effort message delivery), independent of how that's physically implemented underneath.

2. **Q: Who owns the Internet?**
   A: No single entity. It's a voluntary interconnection of tens of thousands of independently operated ISPs — from home/mobile providers up to a small number of tier-1 backbone providers — that agree to exchange traffic with each other.

3. **Q: What is a protocol, defined generally?**
   A: An agreed-upon set of rules that two or more communicating parties follow so their exchange of messages has a shared, predictable meaning — covering both the format of messages and the order/timing in which they're sent and responded to.

## Summary

- A computer network is any collection of devices that can exchange data; the Internet is the largest example, built from voluntarily interconnected ISPs.
- The **physical view** breaks it down into end systems, links, and packet switches (routers).
- The **service view** describes what capability (reliable vs. unreliable delivery) the network exposes to applications, hiding the physical complexity underneath.
- Every piece of the network, at every layer, runs **protocols** — agreed-upon rules — to make communication between independently-built machines possible.

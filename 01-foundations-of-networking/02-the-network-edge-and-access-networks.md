# The Network Edge and Access Networks

## Learning Objectives

By the end of this section you should be able to:
- Distinguish clients from servers, and explain the client-server vs. peer-to-peer (P2P) architecture split
- Name and describe the major categories of **access networks** that connect end systems to the rest of the Internet
- Compare access network technologies (cable, DSL, fiber, cellular, Wi-Fi) on realistic trade-offs

## Prerequisites

- [What Is a Network? What Is the Internet?](01-what-is-the-internet.md) — you need the physical view (end systems, links, ISPs) established there.

## Motivation

Every network conversation eventually has to reach an actual end system — your phone, your laptop, a company's server. But how that end system physically joins the network varies enormously: a phone on cellular data, a laptop on office Wi-Fi, a server in a data center with a dedicated fiber line. Understanding these differences matters because they directly explain everyday experienced behavior: why home Wi-Fi feels slower than a wired office connection, why video calls degrade on cellular but not fiber, why "upload speed" and "download speed" are often advertised as different numbers.

## Problem Statement

The "network core" (the interior mesh of routers and backbone links) is enormously high-capacity and, from any single end system's perspective, mostly fixed infrastructure you don't choose. What you *do* choose — or your ISP provisions for you — is the **first (or last) link**: the connection from your specific device to your ISP's nearest router. This is called the **access network**, and it is overwhelmingly the most common performance bottleneck an ordinary user experiences, because it's usually the lowest-bandwidth, highest-delay-variance link in the entire path your data travels.

## Concept

### End systems: clients and servers, and two architectures

End systems that run applications are commonly organized into one of two architectures:

| Architecture | How it works | Examples |
|---|---|---|
| **Client-server** | A always-on **server** with a fixed, known address, serves many **clients** that connect to it, request something, and disconnect. The server does not initiate contact with clients. | Web servers, email servers, most mobile apps talking to a backend |
| **Peer-to-peer (P2P)** | End systems (peers) communicate directly with each other with minimal or no reliance on always-on servers; any peer can act as both a requester and a provider of data. | BitTorrent-style file sharing, some video conferencing architectures |

Most applications you use daily are client-server, or a hybrid (e.g., a messaging app might use a server just to help two peers discover and connect to each other, then send data peer-to-peer).

### Access networks: how an end system joins the network

An **access network** is the link (or small set of links) physically connecting an end system to the first router on the path to everywhere else — called the **edge router**. The major categories:

#### Home access

| Technology | How it works | Typical characteristic |
|---|---|---|
| **DSL (Digital Subscriber Line)** | Reuses existing copper telephone lines; a splitter separates voice-frequency and data-frequency signals so phone and internet can use the same wire simultaneously | Bandwidth strongly depends on distance to the provider's nearest switching office — the further you are, the slower |
| **Cable** | Reuses existing coaxial cable TV infrastructure; multiple homes in a neighborhood share the same physical cable segment back to the provider | Bandwidth is *shared* among neighbors on the same segment — your speed can drop at peak usage times even if your own line is fine |
| **Fiber (FTTH — Fiber to the Home)** | A dedicated fiber-optic line run directly to the home | Highest bandwidth and lowest, most consistent delay of the common home options; expensive to physically install (has to be trenched/run to each building) |

#### Wireless access

| Technology | How it works | Typical characteristic |
|---|---|---|
| **Wi-Fi (802.11, Module 08)** | Devices communicate over radio with a nearby **access point**, which is wired into the rest of the network | Short range (tens of meters), unlicensed shared spectrum — competing devices/routers in range interfere with each other |
| **Cellular (4G/5G, Module 08)** | Devices communicate over radio with a **cell tower/base station** operated by a mobile carrier | Wide-area coverage, licensed spectrum (carrier-controlled, less interference), higher latency variability than wired options, especially on 4G |

#### Enterprise and data center access

| Setting | Typical technology |
|---|---|
| Company/campus network | Ethernet (wired, Module 07) is standard for desks; Wi-Fi for mobility |
| Data center | Extremely high-bandwidth, extremely low-latency wired links between racks of servers — engineered completely differently from home access, since the goal is moving huge volumes of data between machines that are meters apart, not connecting a home to a distant ISP |

### Physical media underlying all of this

Every link, regardless of category above, ultimately uses one of a small number of **physical media**:

- **Guided media** — signal travels along a solid medium: twisted-pair copper (cheap, used in Ethernet and DSL), coaxial cable (used in cable internet), fiber-optic cable (light pulses; highest bandwidth, lowest error rate over long distances, but more expensive to install and terminate).
- **Unguided media** — signal travels through the air as electromagnetic waves: terrestrial radio (Wi-Fi, cellular), satellite links (very high propagation delay due to the physical distance to the satellite, especially geostationary satellites at ~35,700 km altitude).

## Real-World Analogy

Think of the network core as the interstate highway system, and access networks as the specific road connecting *your house* to the nearest highway on-ramp.

- A fiber connection is like living on a private, newly-paved road directly to the on-ramp — fast and exclusively yours.
- Cable internet is like sharing a single-lane road with your whole neighborhood — fine until everyone leaves for work at the same time (peak hours) and the shared road becomes the bottleneck, even though the highway itself has plenty of capacity.
- DSL is like an older, narrower road whose quality degrades the farther your house is from the on-ramp.
- Cellular is like a network of drone-delivery air corridors — wide coverage, no physical road needed, but more affected by "weather" (interference, distance to the tower, number of other users nearby).

No matter which road you're on, once you reach the highway (network core), the interstate system doesn't care which kind of road you came from.

## Advantages of This Categorization

- Explains *why* two users on the same website can have wildly different experiences — the bottleneck is almost always in the access network, not the core.
- Lets you reason about a specific complaint ("my video call keeps freezing") by first asking "what access network is this end system on?" before suspecting the application or the server.

## Limitations / Failure Modes

- **Shared-medium access networks (cable, Wi-Fi, cellular)** degrade under contention — more simultaneous users sharing the same physical/spectrum resource means less capacity per user, and this can happen even when the user's own signal/line is perfectly healthy.
- **Distance-sensitive access networks (DSL, satellite, cellular)** have a "your mileage may vary" characteristic based purely on physical distance from infrastructure, which no amount of software optimization can fix.
- Access network choice affects not just bandwidth but **delay** and **jitter** (variation in delay) — this matters enormously for real-time applications (voice/video calls) even more than it matters for bulk transfers (file downloads), a distinction Module 02 and Module 03 build on.

## Best Practices

- When diagnosing "slow internet" complaints, check the access network technology and time-of-day first (shared-medium congestion) before assuming a server-side or application problem.
- For latency-sensitive applications, design for graceful degradation under access-network jitter (e.g., video call quality auto-adjustment) rather than assuming a fixed, reliable amount of bandwidth is always available — this becomes concrete in Module 02's discussion of video streaming.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "Fiber, cable, and DSL are basically interchangeable — they're all 'broadband'." | They have fundamentally different physical characteristics (shared vs. dedicated medium, distance-sensitivity) that produce very different real-world performance, even at the same advertised speed. |
| "5G/cellular will always be faster than home Wi-Fi." | Cellular has wide coverage but is subject to cell tower load, distance to tower, and licensed spectrum limits; a healthy fiber+Wi-Fi setup at short range routinely beats cellular in both bandwidth and latency consistency. |
| "The bottleneck in a slow connection is usually somewhere in the middle of the network (the core)." | In the overwhelming majority of real cases, the bottleneck is the access network (the first/last link), not the high-capacity backbone core. |

## Interview Questions

1. **Q: What is an access network, and why is it usually the performance bottleneck?**
   A: It's the link connecting an end system to its first router (the ISP's edge router). It's usually the bottleneck because it's typically the lowest-bandwidth, most distance/contention-sensitive link on the entire path — the network core, by contrast, is engineered with very high-capacity backbone links.

2. **Q: Why does cable internet slow down at peak hours while fiber to the home typically doesn't?**
   A: Cable internet shares a physical coaxial segment among multiple homes in a neighborhood — more simultaneous users on that segment reduces each user's available share. Fiber to the home is (in most deployments) a dedicated line per household, so a neighbor's usage doesn't directly reduce your own capacity.

3. **Q: Client-server vs. peer-to-peer — what's the core architectural difference?**
   A: In client-server, an always-on server with a known address serves many clients that connect on demand; the server never initiates contact. In P2P, end systems communicate directly with each other, each acting as both requester and provider, minimizing (or eliminating) reliance on an always-on server.

## Summary

- End systems are commonly organized as **client-server** (an always-on server, on-demand clients) or **peer-to-peer** (direct host-to-host communication).
- The **access network** is the link connecting an end system to its ISP's first router — home options (DSL, cable, fiber), wireless options (Wi-Fi, cellular), and specialized settings (enterprise, data center) each have distinct bandwidth, distance-sensitivity, and contention characteristics.
- The access network, not the network core, is the most common real-world performance bottleneck.
- All access technologies ultimately run over guided media (copper, coax, fiber) or unguided media (radio, satellite), each with its own physical trade-offs.

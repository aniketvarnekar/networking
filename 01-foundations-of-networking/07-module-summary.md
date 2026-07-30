# Module 01 Summary

## Topic Coverage Verification

Every topic promised in the [Module Overview](00-module-overview.md) has been covered:

- [x] **What Is a Network? What Is the Internet?** — physical view (end systems, links, packet switches, ISPs) and service view (reliable vs. unreliable service to applications)
- [x] **The Network Edge and Access Networks** — client-server vs. P2P, home access (DSL/cable/fiber), wireless access (Wi-Fi/cellular), enterprise/data center access, guided vs. unguided media
- [x] **The Network Core: Packet Switching vs. Circuit Switching** — store-and-forward, statistical multiplexing, queuing and packet loss, why the Internet chose packet switching
- [x] **Delay, Loss, and Throughput** — the four nodal delay components, transmission vs. propagation delay, bottleneck-link-limited throughput
- [x] **Protocol Layers and Encapsulation** — the 5-layer Internet model, encapsulation/decapsulation, why layering enables independent evolution and interoperability, OSI comparison
- [x] **A Brief History of Networking** — ARPANET, the internetworking problem that produced layering, TCP/IP standardization, the Web, broadband/mobile/cloud eras

## Practical Connections

Even at this early, conceptual stage, these ideas underpin everything you'll do with networks professionally:

- **Every "why is my connection slow" investigation** you'll ever do as a developer or on-call engineer starts by mentally separating access-network bottlenecks (Topic 2), queuing/propagation delay (Topic 4), and bottleneck-link throughput limits (Topic 4) — rather than guessing.
- **Every protocol you'll learn from Module 02 onward** is a deep dive into exactly one layer from Topic 5's stack — when you see "HTTP" you should already know it's an Application-layer protocol producing "messages," and when you see "TCP" you should already know it's a Transport-layer protocol producing "segments," before you've learned a single detail about how either works.
- **`traceroute`/`tracert`**, a tool available on every operating system, directly measures the per-hop delay concepts from Topic 4 — you can now run it and interpret its output meaningfully.
- **Cloud architecture decisions** (e.g., placing a CDN edge server geographically close to users) are direct, practical applications of minimizing propagation delay (Topic 4) — a decision made by engineers who understand exactly the physics-driven limit this module explained.

## Frequently Confused Concepts (Recap)

| Confused pair | The distinction |
|---|---|
| Physical view vs. service view of the Internet | Physical view = actual hardware (hosts, links, routers, ISPs); service view = what capability the network exposes to applications, independent of implementation |
| Circuit switching vs. packet switching | Circuit switching reserves fixed capacity for a session's whole duration; packet switching shares capacity on demand via statistical multiplexing, with no guarantee |
| Transmission delay vs. propagation delay | Transmission delay = time to push all of a packet's bits onto a link (packet size ÷ bandwidth); propagation delay = time for a bit to physically travel the link's length (distance ÷ signal speed) |
| Bandwidth vs. throughput | Bandwidth = a link's theoretical maximum rate; throughput = the actual achieved end-to-end rate, capped by the bottleneck link |
| Internet (5-layer) model vs. OSI (7-layer) model | They align at layers 1–4; OSI's Session and Presentation layers are folded into the Internet model's single Application layer |
| The Internet vs. the World Wide Web | The Internet is the underlying global network (TCP/IP, standardized 1983); the Web is one application (HTTP/HTML/URLs) built on top of it, invented ~1989–1991 |

## What's Next

Module 01 gave you the conceptual skeleton: what the Internet physically is, how it moves data through its core, how to reason about its performance, and — most importantly — the layered structure that organizes everything else in this course. **Module 02 — Application Layer** starts filling in that skeleton from the top down: how real applications you use every day (the web, DNS, email, video streaming) are built using the "message" abstraction this module introduced, entirely without needing to know how the layers beneath actually move those messages.

Type **"Continue"** when you're ready for Module 02.

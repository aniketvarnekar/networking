# Core Conceptual Questions, Ranked

## How to Use This Topic

These are the questions most likely to appear in a real interview touching on networking fundamentals, ranked roughly by how frequently they come up and how foundational they are. Cover the answer, attempt the question yourself, then check — the goal is retrieval practice, not re-reading. Each answer is a full explanation, not just a one-line fact, matching the "explain the why" philosophy from this course's README.

---

### Rank 1: Explain what happens when you send an HTTP request to a website you've never visited before.

This is effectively a compressed version of Topic 2's classic scenario question, and far and away the single most common networking interview question in some form. A strong answer touches: DNS resolution (Module 02, Topic 3) to get the server's IP; TCP's three-way handshake (Module 03, Topic 5) to establish a connection; TLS's handshake (Module 09, Topic 3) if it's HTTPS, including certificate verification; the actual HTTP request/response exchange (Module 02, Topic 2); and the data's journey through the network and link layers (Modules 05–07) to actually get there. Topic 2 of this module walks through this in full detail — this question is worth being able to answer completely, unprompted, without hesitation.

### Rank 2: What is the difference between TCP and UDP, and when would you choose one over the other?

Cover: TCP is connection-oriented, reliable, ordered, with flow and congestion control (Module 03, Topics 5–7); UDP is connectionless, with no guarantees, minimal overhead (Module 03, Topic 2). Choice depends on the application's actual requirements (Module 02, Topic 1's table): reliability-critical, order-sensitive applications (file transfer, most APIs) want TCP; latency-sensitive applications tolerant of some loss (real-time voice/video, some multiplayer games) often prefer UDP, sometimes building minimal custom reliability on top rather than accepting TCP's retransmission-induced delay.

### Rank 3: Explain the TCP three-way handshake, and why it's three steps rather than two.

Covered in full in Module 03, Topic 5. The key insight interviewers are checking for: two steps would leave the server without confirmation that the client received and acknowledged the server's own initial sequence number — the third step closes that gap, ensuring mutual confirmation before data exchange begins.

### Rank 4: What's the difference between a switch and a router?

Covered in full in Module 07, Topic 4. Key distinguishing points: layer (link vs. network), addressing used for forwarding decisions (MAC vs. IP), how the forwarding table is populated (self-learning vs. routing algorithms), and scope (single local network vs. connecting separate networks).

### Rank 5: What is DNS, and how does a DNS lookup actually work?

Covered in full in Module 02, Topic 3. Key points: DNS's distributed, hierarchical structure (root → TLD → authoritative servers); the recursive query from a device to its local resolver, versus the iterative queries the resolver performs against the hierarchy; and caching governed by TTL as what makes the whole system fast enough for everyday use.

### Rank 6: What happens during TCP congestion control — explain slow start and congestion avoidance.

Covered in full in Module 03, Topic 7. Key points: congestion is inferred from packet loss, not signaled explicitly by routers; slow start grows the congestion window exponentially from a small initial value; congestion avoidance grows it linearly once some capacity estimate exists; the overall AIMD pattern (additive increase, multiplicative decrease) produces the characteristic sawtooth throughput graph and emergent fairness among competing connections.

### Rank 7: What is NAT, and what problem does it solve?

Covered in full in Module 05, Topic 4. Key points: it lets many devices on a private network share one public IPv4 address, directly mitigating address exhaustion, by rewriting source IP/port on outgoing traffic and reversing that rewriting on replies, via a tracked translation table — at the cost of breaking true end-to-end connectivity (an outside party can't reach a device behind NAT unsolicited without extra configuration like port forwarding).

### Rank 8: How does HTTPS actually secure a connection? Walk through what's happening.

Covered in full in Module 09, Topic 3. Key points: TLS sits between TCP and HTTP; the server presents a certificate (verified against a trusted CA) proving its identity; asymmetric encryption is used briefly to establish a shared symmetric key; the rest of the connection uses efficient symmetric encryption for bulk data — HTTP's own message format is completely unchanged underneath all of this.

### Rank 9: Explain the OSI model and how it maps to the Internet's actual protocol stack.

Covered in full in Module 01, Topic 5. Key points: the Internet uses a 5-layer model (Application, Transport, Network, Link, Physical); OSI's 7 layers align with it at layers 1–4, with OSI's Session and Presentation layers folded into the Internet model's single Application layer. Be ready to also explain *why* layering exists at all (independent evolution, reuse, interoperability) — interviewers often follow up on this specifically.

### Rank 10: What is the difference between flow control and congestion control in TCP?

Covered in full in Module 03, Topic 6 (flow control) and Topic 7 (congestion control). Key point, worth stating precisely: flow control protects the *receiver* (via the receive window, preventing a fast sender from overwhelming a slow receiver's buffer); congestion control protects the *network* (via the congestion window, inferring congestion from loss) — a commonly confused pair, and getting this distinction exactly right is a strong signal in an interview.

### Rank 11: What is BGP, and why isn't it just "find the shortest path"?

Covered in full in Module 06, Topic 3. Key point: BGP is fundamentally policy-driven — each Autonomous System applies its own business/technical preferences when selecting and advertising routes, which frequently overrides pure path-length minimization; this reflects the Internet's decentralized, commercially-motivated structure (Module 01), with no single authority optimizing one unified objective.

### Rank 12: Explain subnetting and CIDR notation with a concrete example.

Covered in full in Module 05, Topic 3. Be ready to actually work through an example: given an address and a `/N` prefix, state how many bits are network vs. host portion, and how many total addresses that represents.

### Rank 13: What is the difference between symmetric and asymmetric encryption, and why do real systems use both?

Covered in full in Module 09, Topic 1. Key point: symmetric is efficient but requires pre-shared keys; asymmetric solves key distribution but is computationally expensive; real systems (like TLS) use asymmetric encryption briefly to establish a shared symmetric key, then symmetric encryption for the efficient bulk of communication.

### Rank 14: What is ARP, and why is it necessary?

Covered in full in Module 07, Topic 4. Key point: it resolves a known IP address to the MAC address needed to actually construct an Ethernet frame — the essential glue between Module 05's network-layer addressing and Module 07's link-layer addressing.

### Rank 15: How does `traceroute` actually work?

Covered in full in Module 06, Topic 4. Key point: it sends datagrams with successively incrementing TTL values, deliberately causing each one to expire one hop further along the path than the last, and reads the resulting ICMP Time Exceeded messages as hop-by-hop discovery — a clever reuse of ordinary TTL-expiration behavior, requiring no special router support.

---

## A Note on How These Are Scored in Real Interviews

Notice that every answer above references *why*, not just *what* — this mirrors the course's own philosophy (README.md) deliberately. An interviewer asking "what's the difference between TCP and UDP" is rarely satisfied with a bare feature list; the strongest answers connect the feature to the underlying trade-off and give a concrete example of when it matters. Topic 3 of this module demonstrates exactly this kind of answer, live, in mock-interview form.

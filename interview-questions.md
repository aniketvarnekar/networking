# Interview Questions — Consolidated

All interview questions from every module, collected here for quick revision before an interview. Each entry links back to the module section that explains the full reasoning — don't just memorize the short answer, understand the "why" behind it.

---

## Module 01 — Foundations of Networking

**Q1. What is the difference between the physical view and the service view of the Internet?**
> The physical view describes the actual hardware: end systems, links, packet switches (routers), and the ISPs that own them. The service view describes what capability the network exposes to applications (e.g., reliable byte-stream delivery vs. best-effort message delivery), independent of how that's physically implemented underneath.

**Q2. Who owns the Internet?**
> No single entity. It's a voluntary interconnection of tens of thousands of independently operated ISPs — from home/mobile providers up to a small number of tier-1 backbone providers — that agree to exchange traffic with each other.

**Q3. What is a protocol, defined generally?**
> An agreed-upon set of rules that two or more communicating parties follow so their exchange of messages has a shared, predictable meaning — covering both the format of messages and the order/timing in which they're sent and responded to.

**Q4. What is an access network, and why is it usually the performance bottleneck?**
> It's the link connecting an end system to its first router (the ISP's edge router). It's usually the bottleneck because it's typically the lowest-bandwidth, most distance/contention-sensitive link on the entire path — the network core, by contrast, is engineered with very high-capacity backbone links.

**Q5. Why does cable internet slow down at peak hours while fiber to the home typically doesn't?**
> Cable internet shares a physical coaxial segment among multiple homes in a neighborhood — more simultaneous users on that segment reduces each user's available share. Fiber to the home is (in most deployments) a dedicated line per household, so a neighbor's usage doesn't directly reduce your own capacity.

**Q6. Client-server vs. peer-to-peer — what's the core architectural difference?**
> In client-server, an always-on server with a known address serves many clients that connect on demand; the server never initiates contact. In P2P, end systems communicate directly with each other, each acting as both requester and provider, minimizing (or eliminating) reliance on an always-on server.

**Q7. What is statistical multiplexing, and why is it more efficient than circuit switching for internet traffic?**
> It's sharing a link's capacity among many sessions on demand, with nothing pre-reserved — an idle session consumes zero capacity, freeing it for others. This suits bursty traffic (like web browsing) far better than circuit switching, which reserves fixed capacity for a session's entire duration, wasting it during idle periods.

**Q8. What is store-and-forward transmission?**
> A packet switch (router) must fully receive an entire packet on its incoming link before it begins transmitting any part of it out on the next link — used to allow error checking and to read the destination address in the packet's header before deciding where to forward it.

**Q9. Why can a router drop a packet, and is that a bug?**
> A router queues excess packets in a finite buffer when an outgoing link is momentarily oversubscribed; if the buffer is already full when a new packet arrives, it's dropped. This is a normal, expected consequence of statistical multiplexing over finite resources — not a malfunction.

**Q10. What are the four components of nodal delay, and which one is most variable in practice?**
> Processing, queuing, transmission, and propagation delay. Queuing delay is the most variable — it depends on real-time contention for the outgoing link and can range from zero to (when the buffer overflows) packet loss.

**Q11. Why does a satellite internet connection have high latency even with high bandwidth?**
> Latency here is dominated by propagation delay, which depends only on physical distance and signal speed — a geostationary satellite's ~35,700 km altitude adds hundreds of milliseconds of round-trip propagation delay regardless of how much bandwidth the link offers.

**Q12. If a connection crosses five links with bandwidths 100, 50, 200, 10, and 500 Mbps, what's the maximum possible end-to-end throughput?**
> 10 Mbps — throughput is capped by the bottleneck (slowest) link on the path, regardless of how fast the other links are.

**Q13. What problem does protocol layering solve, in general software-engineering terms?**
> It breaks an intractably complex problem (arbitrary machines reliably exchanging meaningful data across an unreliable, global network) into independent components, each with a narrow, well-defined job and a stable interface to its neighboring layers — enabling independent evolution, reuse, and interoperability between different vendors' implementations.

**Q14. What is encapsulation, and what gets stripped at each layer on the receiving end?**
> Each sending layer wraps the data from the layer above it with its own header (application message → segment via a transport header → datagram via a network header → frame via a link header/trailer). On receipt, each layer strips off exactly its own header, reads only what's relevant to it, and passes the remaining payload up — decapsulation is the exact mirror of encapsulation.

**Q15. Does a router need to inspect the transport-layer header (like TCP port numbers) to forward a packet?**
> No — ordinary IP forwarding only requires the network-layer header (destination IP address). It only inspects up through layer 3. (Note: some specialized middleboxes, like firewalls or NAT devices, do inspect transport-layer headers for their own purposes — but that's an additional function layered on top, not a requirement of basic forwarding.)

**Q16. How does the Internet's 5-layer model relate to the OSI 7-layer model?**
> They align at layers 1–4 (Physical, Link/Data Link, Network, Transport) exactly. OSI's Session and Presentation layers (5 and 6) don't exist as separate standardized layers in the Internet model — those concerns are handled inside the Application layer instead. OSI's layer 7 (Application) corresponds to the Internet model's Application layer.

**Q17. Why was ARPANET built as a packet-switched network rather than using existing circuit-switched telephone technology?**
> Packet switching offered resilience against the loss of individual links or nodes — a design goal that mattered for the research funders — as well as better efficiency for the bursty, non-continuous data traffic patterns expected from a network of computers, rather than continuous voice calls.

**Q18. What real historical problem led to the layering idea, specifically the design of an internetworking protocol like IP?**
> Multiple independently-built packet-switched networks (ARPANET and others) needed to interconnect despite having no shared internal design. Rather than redesigning them all to be identical, an internetworking protocol was designed to run on top of any underlying network capable of moving packets — the direct ancestor of the network layer being deliberately independent of the link layer beneath it.

**Q19. Is the Internet the same thing as the World Wide Web?**
> No. The Internet is the underlying global network (dating to ARPANET and standardized on TCP/IP in 1983); the Web is one specific application-layer system (HTTP, HTML, URLs), invented around 1989–1991 and layered on top of the already-existing Internet.

---

## Module 02 — Application Layer

**Q1. What two pieces of information uniquely identify a destination process on the Internet?**
> The destination host's IP address (which machine) and the destination process's port number (which process on that machine).

**Q2. What is a socket, and why is it a useful abstraction boundary?**
> A socket is the operating system's API through which a process sends and receives network data — the exact boundary between the application layer and the transport layer. It's useful because it lets an application developer ignore everything below it (reliability mechanisms, routing, physical transmission).

**Q3. Is HTTP a stateful or stateless protocol, and how do websites maintain login sessions despite this?**
> HTTP is stateless. Login sessions work via cookies: the server sends a `Set-Cookie` header once, the browser resends it on every subsequent request, and the server looks up session state keyed by that cookie value.

**Q4. What problem do persistent HTTP connections solve?**
> They avoid re-establishing a new TCP connection (costing at least one added round-trip time) for every request on a page with many resources, significantly reducing total page-load time.

**Q5. What does a conditional GET request accomplish?**
> It lets a client ask a server to send a resource only if it has changed since a given time/version; if unchanged, the server responds with a lightweight `304 Not Modified`, letting a cache confirm its stored copy is still valid without re-downloading.

**Q6. What specific problem does HTTP/2's multiplexing solve, and what does HTTP/3 (QUIC) solve beyond that?**
> HTTP/2 lets multiple requests/responses share one TCP connection concurrently. HTTP/3 additionally removes TCP-layer head-of-line blocking (a single lost segment stalling all multiplexed streams) by replacing TCP with QUIC, built on UDP.

**Q7. Why isn't DNS implemented as a single centralized database?**
> A single database would be both a scalability bottleneck and a single point of failure. DNS's hierarchical, distributed design (root, TLD, authoritative servers) spreads responsibility so no single server needs to know the entire namespace.

**Q8. What's the difference between a recursive and an iterative DNS query?**
> A recursive query expects a complete final answer from the server asked (typical of an end-user device to its resolver). An iterative query may return a referral to another server instead, requiring the querier to follow up itself (typical of a resolver against root/TLD/authoritative servers).

**Q9. What does a DNS record's TTL control?**
> How long a cached copy may be reused before requiring a fresh lookup — a trade-off between faster average lookups (longer TTL) and quicker propagation of changes (shorter TTL).

**Q10. Why does email need more than one protocol?**
> Pushing a message toward a recipient's mail server (tolerant of the recipient being offline) and retrieving stored messages into a client (needing multi-device consistency) are different problems — SMTP solves the first, IMAP/POP3 solve the second.

**Q11. What's the key practical difference between IMAP and POP3?**
> POP3 traditionally downloads and removes messages from the server, fitting poorly with multi-device access. IMAP keeps the server as the source of truth, supporting consistent multi-device synchronization.

**Q12. How does adaptive bitrate streaming (DASH) decide what quality to request?**
> The client measures its own recent download throughput and requests whichever pre-encoded quality level's segments fit comfortably within it — entirely client-side logic over ordinary HTTP, no special server-side streaming support required.

**Q13. What problem does a CDN solve that adaptive streaming alone does not?**
> Adaptive streaming adjusts to available throughput on a given path; a CDN shortens that path itself, serving content from a location physically/topologically closer to the viewer and avoiding a single origin server's bottleneck link.

**Q14. Why does client-server file distribution scale poorly as the number of simultaneous requesters grows?**
> The server's upload capacity is fixed; more simultaneous requesters divide that same capacity among more clients, worsening per-client throughput as demand grows.

**Q15. What structurally changes in P2P distribution that lets it scale better?**
> Every peer that has downloaded part of a file can simultaneously upload that part to others, so total available upload capacity grows with the number of participants rather than staying fixed at one server's capacity.

---

## Module 03 — Transport Layer

**Q1. What specific gap does the transport layer fill that the network layer alone doesn't cover?**
> The network layer provides host-to-host delivery; the transport layer extends this to process-to-process delivery via multiplexing/demultiplexing, using port numbers.

**Q2. Why can a web server handle many simultaneous connections all on port 443?**
> TCP demultiplexes using the full 4-tuple (source IP, source port, destination IP, destination port), not just the destination port — different clients almost always differ in source IP/port.

**Q3. What does UDP's header contain, and why is it so much smaller than TCP's?**
> Source port, destination port, length, and checksum (8 bytes) — small because UDP maintains no connection state, sequence numbers, acknowledgments, or congestion control information.

**Q4. Why would a real-time video call choose UDP over TCP?**
> TCP's in-order delivery guarantee means a lost packet stalls delivery of everything after it until retransmitted — worse for real-time media than simply skipping the lost data and continuing.

**Q5. Why aren't acknowledgments alone sufficient for reliable data transfer over a lossy channel?**
> If the data (or its ACK) is lost entirely, nothing arrives for either side to react to — a timer is needed so the sender can notice the absence of an expected ACK and retransmit on its own initiative.

**Q6. Why are sequence numbers necessary even though ACKs already confirm receipt?**
> If an ACK itself is lost, the sender will retransmit data the receiver already has; sequence numbers let the receiver recognize this as a duplicate rather than new data.

**Q7. Why is stop-and-wait inefficient on high-propagation-delay links?**
> The sender idles for roughly one full round-trip time after each send waiting for an ACK — on a high-delay link, that idle time dominates and the link's actual bandwidth goes largely unused.

**Q8. When a packet is lost, what does Go-Back-N do differently from Selective Repeat?**
> Go-Back-N retransmits everything unacknowledged from the lost packet onward (since the receiver discards out-of-order arrivals); Selective Repeat retransmits only the specific lost packet (since the receiver buffers out-of-order arrivals).

**Q9. Why does TCP's handshake require exactly three steps?**
> Two steps would leave the server without confirmation that the client received and acknowledged the server's own initial sequence number — the third step closes that gap.

**Q10. In what sense is TCP "connection-oriented" if the network layer has no concept of connections?**
> TCP's connection is purely transport-layer state at the two end systems; the network layer forwards every packet independently with no awareness of it.

**Q11. What triggers TCP's fast retransmit?**
> Three duplicate ACKs in a row for the same byte number — a strong signal of loss, letting the sender retransmit without waiting for the (typically longer) timeout.

**Q12. What problem does TCP flow control solve?**
> Preventing a fast sender from overwhelming a slow-to-consume receiver's buffer, via the receiver-advertised receive window.

**Q13. How do flow control and congestion control differ in what they protect?**
> Flow control protects the specific receiver's buffer; congestion control protects the shared network from being overwhelmed by aggregate traffic.

**Q14. How does TCP detect network congestion, given that routers don't explicitly signal it?**
> It infers congestion from observed packet loss, requiring no explicit cooperation from routers.

**Q15. What's the difference between slow start and congestion avoidance?**
> Slow start grows the congestion window exponentially at connection start; congestion avoidance grows it linearly once some capacity estimate exists.

**Q16. What does AIMD stand for, and why does it produce fair sharing with no central coordination?**
> Additive Increase, Multiplicative Decrease — a multiplicative decrease removes more from a faster-sending connection than a slower one, while additive increase adds the same fixed amount to everyone, causing independent connections to converge toward comparable shares of a bottleneck link.

---

## Module 04 — Socket Programming & Practical Labs

**Q1. What determines whether a socket uses UDP or TCP underneath?**
> The socket type at creation — `SOCK_DGRAM` selects UDP, `SOCK_STREAM` selects TCP.

**Q2. Why does a TCP server's `accept` call return a different socket than the one it called `listen` on?**
> The listening socket only accepts new connections; each accepted connection gets its own dedicated socket, letting the server manage many simultaneous clients.

**Q3. If a sender calls `send` twice in quick succession, can the receiver be certain one `recv` call returns exactly one of those messages?**
> No — TCP provides no message-boundary guarantee; a single `recv` might return a partial message, a merged combination, or any other split.

**Q4. Name two strategies for recovering message boundaries over TCP.**
> Length-prefixing (send the message's length before the message itself) and delimiter-based framing (mark message ends with a special character/sequence) — HTTP uses a related strategy via `Content-Length`.

**Q5. If you captured traffic for a UDP exchange and a TCP exchange side by side, what's the most obvious structural difference?**
> The UDP capture shows only the data packets with nothing before them; the TCP capture shows a three-way handshake before any data and a full-duplex teardown after it.

---

## Module 05 — Network Layer: Data Plane

**Q1. What is the precise difference between forwarding and routing?**
> Forwarding is the fast, local, per-packet lookup a router performs; routing is the slower, network-wide process of computing what the forwarding table should contain.

**Q2. Where does queuing delay actually occur inside a router?**
> At output ports, due to contention among packets from multiple input ports for one link's finite outbound capacity.

**Q3. What is longest prefix matching?**
> When a destination address matches multiple forwarding-table entries, the router selects the entry with the longest (most specific) matching prefix.

**Q4. What does the `/24` in `192.168.1.0/24` mean?**
> The first 24 bits make up the network portion, leaving 8 bits for the host portion — representing 256 addresses as one compact forwarding-table entry.

**Q5. What is the TTL field for?**
> A hop-count, decremented by 1 at each router, causing a datagram to be discarded at zero — preventing infinite circulation due to a routing loop.

**Q6. Why is IP fragmentation generally avoided where possible?**
> A fragmented datagram requires the destination to hold and reassemble all fragments, and losing even one fragment invalidates the entire original datagram.

**Q7. What specific problem does NAT solve?**
> It lets many devices share one public IPv4 address by rewriting source IP/port on outgoing traffic and reversing it on replies, via a tracked translation table — directly mitigating address exhaustion.

**Q8. Why does NAT make it harder to host a server without extra configuration?**
> A NAT mapping is normally created only in response to an outgoing connection; an unsolicited incoming connection has no existing mapping to be routed by.

**Q9. Why does IPv6 use 128-bit addresses?**
> To provide an address space so large that exhaustion isn't expected to be a practical concern at any foreseeable future scale of device deployment.

**Q10. Why was the header checksum removed in IPv6?**
> Transport and link layers already provide error checking, making a separate network-layer checksum redundant — removing it also avoids recomputing it at every hop.

**Q11. What do dual stack and tunneling both address?**
> IPv6's lack of backward compatibility with IPv4 during a long, uncoordinated global transition.

**Q12. What does generalized (match-action) forwarding generalize?**
> Both what can be matched (any header field combination, not just destination IP) and what action follows (drop, rewrite, duplicate — not just forward).

---

## Module 06 — Network Layer: Control Plane

**Q1. What's the fundamental difference between link-state and distance-vector routing?**
> Link-state routers broadcast complete topology to everyone and compute shortest paths locally from that complete picture; distance-vector routers only exchange distance estimates with immediate neighbors, never seeing the complete topology.

**Q2. What causes the count-to-infinity problem?**
> Two neighboring routers each relying on the other's stale, previously-advertised distance estimate after a link failure, mutually reinforcing an incorrect, only gradually increasing cost instead of immediately recognizing unreachability.

**Q3. What is an Autonomous System, and why does it matter for Internet routing?**
> A network under one administrative authority; it separates intra-AS routing (one consistent protocol can be mandated) from inter-AS routing (no single authority exists).

**Q4. Why is link-state routing reasonable within a single AS but not across the whole Internet?**
> A single AS is bounded and under one authority that can mandate complete-topology flooding — impractical across tens of thousands of independent, uncoordinated ASes.

**Q5. What is path-vector routing, and how does it differ from plain distance-vector?**
> It exchanges the full AS-path, not just a cost estimate — letting a receiving AS directly detect and reject any path already including itself, preventing a class of routing loop.

**Q6. Why is it inaccurate to call BGP "the shortest-path algorithm for the Internet"?**
> BGP route selection is fundamentally policy-driven — business and technical preferences frequently override pure path-length minimization.

**Q7. How does `traceroute` discover every router along a path?**
> By sending datagrams with successively incrementing TTL values, causing each to expire one hop further, and reading the resulting ICMP Time Exceeded messages as hop-by-hop discovery.

**Q8. What's the fundamental architectural difference between SDN and OSPF/BGP?**
> In OSPF/BGP every router independently runs its own routing logic; in SDN that logic is centralized in a (logically unified) controller, and routers only execute match-action rules.

---

## Module 07 — Link Layer & LANs

**Q1. What does framing solve?**
> It groups a continuous stream of raw bits into discrete units with clear boundaries, since nothing below the link layer has any concept of where one meaningful unit of data ends and another begins.

**Q2. What is CRC, and what's its advantage over a simple checksum?**
> A polynomial-division-based error-detection calculation, notably better than simple checksums at catching burst errors (clusters of consecutive corrupted bits).

**Q3. What are the three families of multiple access protocol?**
> Channel partitioning (fixed, collision-free, wasteful under bursty traffic), random access (efficient for bursty traffic, real collision cost), and taking turns (no collisions or waste, coordination overhead).

**Q4. How does CSMA/CD minimize the cost of a collision?**
> A transmitting device continues listening while transmitting, so it can detect a collision and stop immediately rather than transmitting an entire frame uselessly.

**Q5. How does a MAC address differ from an IP address?**
> MAC: hardware-assigned, flat, meaningful only within a single local hop. IP: hierarchically assigned based on topology, globally routable.

**Q6. Why did the shift to switched Ethernet reduce the practical importance of CSMA/CD?**
> Each device has its own dedicated link to a switch rather than sharing one physical medium, so there's no shared-medium collision scenario for CSMA/CD to manage.

**Q7. How does a switch learn which port a MAC address is reachable through?**
> It observes the source MAC address of every arriving frame and records the mapping — no manual configuration required.

**Q8. What is the precise difference between a switch and a router?**
> A switch forwards on MAC addresses, self-learns its table, and stays within one local network; a router forwards on IP addresses, uses routing algorithms, decrements TTL, and connects separate networks.

**Q9. What problem does ARP solve?**
> Resolving a known IP address to the MAC address needed to actually construct an Ethernet frame, via a broadcast request/reply exchange.

**Q10. What problem do VLANs solve that ordinary switching does not?**
> Structural, enforced logical isolation of groups of devices on the same shared physical switch hardware.

---

## Module 08 — Wireless & Mobile Networks

**Q1. What are the three main physical causes of wireless signal degradation?**
> Attenuation (distance-based weakening), interference (unwanted external signals), and multipath propagation (self-interference from reflected copies of the same signal arriving at different times).

**Q2. What is the hidden terminal problem?**
> Two devices that can each reach a shared access point but can't hear each other directly may transmit simultaneously, colliding only at the access point — a collision neither device's own listening can detect.

**Q3. Why is Wi-Fi's protocol called CSMA/CA rather than CSMA/CD?**
> It focuses on avoiding collisions (via randomized backoff) rather than detecting them during transmission, since wireless collision detection is unreliable.

**Q4. How does RTS/CTS solve the hidden terminal problem?**
> Both devices can hear the access point even if not each other; its broadcast CTS reaches both, telling any device other than the one granted clearance to stay quiet.

**Q5. What's the key difference between Wi-Fi's and cellular's spectrum?**
> Wi-Fi uses unlicensed, shared, uncoordinated spectrum; cellular uses licensed, exclusive, carrier-controlled spectrum, giving cellular stronger interference protection at a real financial cost.

**Q6. What is the core difference in design goals between 4G and 5G?**
> 4G focused on throughput/latency within an all-IP architecture; 5G further broadens to include extremely low-latency scenarios and massive numbers of simultaneously-connected low-power devices.

**Q7. Why is a physically moving device a genuinely new problem for networking?**
> Its IP address is topologically tied to a location it's leaving mid-communication — normal, expected behavior the network must actively support, not a failure condition.

**Q8. What is handoff, and why is it difficult?**
> The real-time transition of active communication between points of attachment as a device moves, ideally with no perceptible interruption — difficult because it requires continuous signal evaluation and fast coordination.

---

## Module 09 — Network Security

**Q1. What's the core limitation of symmetric encryption, and how does asymmetric encryption solve it?**
> Symmetric encryption requires both parties to already share a secret key. Asymmetric encryption uses a public/private key pair — anyone can encrypt with the freely-shareable public key, but only the private-key holder can decrypt — requiring no prior secret exchange.

**Q2. Why do real systems use both symmetric and asymmetric encryption together?**
> Asymmetric encryption solves key distribution but is computationally expensive; using it briefly to establish a shared symmetric key, then switching to efficient symmetric encryption for bulk data, gets the advantages of both.

**Q3. Why isn't a plain hash sufficient to protect a message's integrity against an attacker?**
> The hash function is public; an attacker who modifies the message can simply recompute a new, matching hash for the altered version.

**Q4. How does a digital signature provide both integrity and authentication?**
> The sender encrypts a hash of the message with their own private key; a verifier recomputes the hash and decrypts the signature with the sender's public key — a match confirms both that the message wasn't altered and that it was genuinely signed by that private key's holder.

**Q5. What problem do certificates/PKI solve that digital signatures alone do not?**
> They verify that a public key genuinely belongs to its claimed owner, via a trusted Certificate Authority's own digital signature over that claim.

**Q6. Where does TLS sit in the protocol stack?**
> Between the transport layer (TCP) and the application layer (HTTP) — HTTPS is precisely HTTP running on top of TLS instead of plain TCP.

**Q7. What specific attack does TLS certificate verification prevent?**
> A man-in-the-middle attacker impersonating the real server, since the attacker can't produce a certificate genuinely signed by a trusted CA for that identity.

**Q8. What's the key structural difference between TLS and IPsec?**
> TLS requires a specific application to implement it and protects one connection; IPsec operates at the network layer, transparently securing all traffic crossing a given path regardless of application.

**Q9. What is a VPN, mechanically?**
> A protected, encrypted path (often via IPsec) between two points, such that all traffic between them is protected transparently, regardless of which application generated it.

**Q10. What's the key limitation of a packet-filtering firewall that a stateful firewall addresses?**
> Packet-filtering evaluates each packet in isolation; stateful firewalls track connection state, letting them distinguish internally-initiated traffic from unsolicited external attempts.

**Q11. How does the role of an IDS/IPS differ from a firewall?**
> A firewall makes allow/block decisions from structural information (addresses, ports, connection state); an IDS/IPS inspects traffic content for known attack patterns, alerting (IDS) or actively blocking (IPS).

---

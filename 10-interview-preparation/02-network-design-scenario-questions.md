# Network Design Scenario Questions

## How to Use This Topic

These questions go beyond simple recall — they require combining knowledge from several modules and reasoning through a scenario, the way a real interview question often works. Attempt each one yourself, out loud, under a rough time limit (5–10 minutes is realistic for most of these), before reading the discussion.

---

### Scenario 1: "Walk me through everything that happens when you type a URL into a browser's address bar and press Enter."

This is the single most classic networking interview question, precisely because a complete answer requires touching nearly every module in this course. A strong answer, roughly in order:

1. **DNS resolution** (Module 02, Topic 3): the browser needs the server's IP address. If not cached, a recursive query goes to a local resolver, which performs iterative queries against root → TLD → authoritative servers.
2. **TCP connection setup** (Module 03, Topic 5): a three-way handshake establishes a connection to the resolved IP, typically on port 443.
3. **TLS handshake** (Module 09, Topic 3), if HTTPS: the server presents a certificate, the client verifies it against a trusted CA, and a shared symmetric key is established.
4. **The HTTP request** (Module 02, Topic 2): the browser sends a GET request; the server responds with a status code, headers, and the page content.
5. **Underneath all of this**, every step actually crossing the network involves the network layer determining a path (Modules 05–06) and the link layer actually moving frames across each hop (Module 07), with NAT (Module 05, Topic 4) potentially rewriting addressing along the way if the client is behind one.
6. (Often, but sometimes considered slightly beyond networking scope) the browser then parses the HTML and issues further requests for embedded resources, potentially reusing the persistent connection (Module 02, Topic 2) or opening additional ones.

A strong candidate narrates this fluidly, in the correct order, explicitly naming the module-level concept at each step (not just the protocol name) — this is exactly the skill Topic 3 of this module demonstrates being executed well.

### Scenario 2: "You're designing a real-time multiplayer game. Would you use TCP or UDP for player position updates, and why?"

Expected reasoning: player position updates are sent very frequently, and each new update quickly makes the previous one obsolete — if an update is lost, you'd generally rather receive the *next, more current* one immediately than wait for the *lost, now-stale* one to be retransmitted (Module 03, Topic 3–4's reliability principles, and Module 03, Topic 2's discussion of why real-time applications prefer UDP). TCP's guaranteed, in-order delivery would mean a lost update blocks delivery of newer updates until the old one is retransmitted — the opposite of what this application actually wants. Strong answers also note that some other parts of the same game (e.g., chat messages, matchmaking, purchases) might legitimately still want TCP, since those genuinely need reliable, ordered delivery — the choice is per-data-type, not a single blanket decision for the whole application.

### Scenario 3: "A user reports that your web app is slow specifically when accessed from another country, but fast domestically. How would you investigate, and what might explain it?"

Expected reasoning: start with Module 01, Topic 4's delay vocabulary — is this a propagation delay problem (physical distance to your servers, which no bandwidth upgrade fixes) or a bottleneck-link/throughput problem? Check whether a CDN (Module 02, Topic 5) is in use and whether it has a point of presence near the affected region — if not, that's the most likely, most directly actionable explanation. Also worth checking: DNS-based server selection (Module 02, Topic 5) directing the user to a suboptimal server, or a BGP routing policy (Module 06, Topic 3) sending their traffic on an unexpectedly long real-world path. A strong answer explicitly rules out application-code-level causes first, by reasoning about whether the symptom (geography-correlated slowness) matches a network-layer/CDN explanation better than an application explanation.

### Scenario 4: "Design a global DNS-based load-balancing strategy for a service with data centers in three continents."

Expected reasoning: directly extends Module 02, Topic 5's CDN server-selection discussion — configure DNS so that when different users resolve the service's hostname, the response returned depends on the requester's apparent location (or current load at each data center), directing each user toward a nearby or otherwise appropriate data center. Worth discussing trade-offs: DNS caching/TTL (Module 02, Topic 3) means this can't react instantly to a data center going down (a shorter TTL trades faster reaction for less caching efficiency); and the resolver's location isn't always a perfect proxy for the actual user's location (a real, known limitation of DNS-based geo-routing).

### Scenario 5: "Explain why a company's remote employees using a VPN might still need HTTPS for the websites they visit."

Expected reasoning: directly tests the Module 09, Topic 4 distinction between network-layer security (the VPN/IPsec, protecting the path between the employee's laptop and the company network) and application-layer security (TLS/HTTPS, protecting one specific connection all the way to its actual destination). The VPN's protection ends at the tunnel's boundary — once traffic exits toward an external website beyond the company's own network, it's no longer covered by the VPN's protection, so HTTPS remains necessary for that portion of the journey.

### Scenario 6: "A company's internal BGP configuration mistake caused their traffic to briefly route through an unintended network. How is this possible, and what does it reveal about how the Internet works?"

Expected reasoning: directly tests Module 06, Topic 3 and Module 01's decentralization theme. BGP relies substantially on each Autonomous System's own self-reported route advertisements, with no single central authority verifying every claim in real time; an AS incorrectly (even accidentally) advertising routes for address space it doesn't control can cause other ASes' policy-driven route selection to send traffic through it. This reveals that Internet routing at the inter-AS level operates on a foundation of mutual, largely un-verified trust between independent organizations — a direct, structural consequence of there being no central Internet authority (Module 01).

---

## What Distinguishes a Strong Answer From a Weak One Here

In every scenario above, the strong answer explicitly names which module/layer/concept is doing the explanatory work, rather than describing symptoms alone ("it's slow because of the network" is weak; "this is likely a propagation-delay problem specifically, since Module 01's bottleneck-link concept would predict X" is strong). This is deliberately the same discipline this course's README asked you to build from Module 01 onward — these scenarios are where that discipline actually gets tested.

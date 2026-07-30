# Module 02 Summary

## Topic Coverage Verification

Every topic promised in the [Module Overview](00-module-overview.md) has been covered:

- [x] **Network Application Architectures and the Socket Interface** — processes as the true endpoints, IP+port addressing, the socket boundary, transport requirements by application type
- [x] **The Web and HTTP** — request/response format, status codes, persistent connections, statelessness and cookies, caching and conditional GET, HTTP/2 and HTTP/3
- [x] **DNS** — hierarchical distributed design, recursive vs. iterative queries, resource record types, caching and TTL
- [x] **Email: SMTP and Mail Access Protocols** — SMTP as a push protocol with store-and-relay, IMAP vs. POP3, the full sender-to-inbox path
- [x] **Video Streaming and CDNs** — adaptive bitrate streaming (DASH), CDN placement strategies (enter deep vs. bring home), DNS-based server selection
- [x] **Peer-to-Peer File Distribution** — why client-server scaling breaks down at scale, how P2P upload capacity scales with demand, BitTorrent's chunking and tit-for-tat

## Practical Connections

- **Every REST API you'll ever call** as a developer is, underneath, exactly the HTTP request/response exchange from Topic 2 — same status codes, same persistent-connection behavior, same caching headers, just with JSON bodies instead of HTML.
- **"Why is my site slow for users overseas but fast for me"** is very often a Topic 5 (CDN placement) or Topic 3 (DNS-based server selection) question in disguise — propagation delay to a distant origin server, not application code, is frequently the actual cause.
- **Debugging "email never arrived"** professionally means checking exactly the pipeline from Topic 4: did SMTP relay succeed (check for a bounce message), or did it arrive but fail to sync via IMAP to the specific client being checked?
- **Streaming platforms' adaptive quality changes mid-video** (Topic 5) are a direct, visible manifestation of DASH's client-side throughput measurement reacting to your real, changing network conditions — not a platform malfunction.

## Frequently Confused Concepts (Recap)

| Confused pair | The distinction |
|---|---|
| IP address vs. port number | IP address identifies the host (machine); port number identifies the specific process on that host |
| HTTP's pull model vs. SMTP's push model | HTTP clients always initiate by *asking* for something (`GET`); SMTP senders *push* a message toward the recipient's server without being asked |
| Recursive vs. iterative DNS queries | Recursive expects a complete final answer from the one server asked; iterative may return a referral, requiring the querier to follow up itself |
| IMAP vs. POP3 | IMAP keeps the server as the source of truth for multi-device consistency; POP3 traditionally downloads and removes messages from the server |
| CDN vs. adaptive bitrate streaming | A CDN shortens the physical/topological path to content; adaptive streaming adjusts quality to whatever throughput is currently available on that path — they solve different problems and are used together |
| Client-server vs. P2P scaling | Client-server throughput is capped by one server's fixed upload capacity; P2P's total available upload capacity grows as more peers join |

## What's Next

Module 02 showed you *what* applications send each other — messages, in specific formats, for specific purposes — while treating "the network reliably/best-effort delivers it" as a black box, exactly as layering (Module 01) intends. **Module 03 — Transport Layer** opens that black box: how does a reliable byte-stream service (which HTTP, SMTP, and IMAP all depend on) actually get built on top of an unreliable, packet-switched network core that can lose, reorder, and corrupt data? And what does UDP's much simpler, unreliable alternative actually look like underneath?

Type **"Continue"** when you're ready for Module 03.

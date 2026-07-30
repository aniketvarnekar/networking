# DNS — The Internet's Directory Service

## Learning Objectives

By the end of this section you should be able to:
- Explain why a name-to-address lookup service is necessary at all
- Describe DNS's hierarchical namespace and why a single centralized database wouldn't scale
- Trace exactly what happens, step by step, when a hostname is resolved
- Explain the difference between iterative and recursive queries, and the role of caching

## Prerequisites

- [Network Application Architectures and the Socket Interface](01-network-application-architectures-and-the-socket-interface.md)
- Module 01: [What Is a Network? What Is the Internet?](../01-foundations-of-networking/01-what-is-the-internet.md) (you need the concept of an IP address identifying a host)

## Motivation

You never type an IP address into a browser — you type `www.example.com`. Something has to bridge that gap, at the scale of billions of lookups per day, across a namespace with hundreds of millions of registered names, without any single point of failure or bottleneck. That "something" is DNS, and its design (a distributed, hierarchical, heavily-cached database) is a genuinely elegant solution worth understanding in its own right — not just as a fact to memorize.

## Problem Statement

Computers route data using numeric IP addresses (Module 05) — humans are bad at remembering and typing numbers, and worse, the IP address behind a given name can legitimately change over time (a server migrates, a site adds more servers, a company changes hosting providers) without the human-facing name needing to change at all. There needs to be a lookup system: given a name, return the current, correct IP address — and this system needs to handle a namespace with hundreds of millions of entries, be enormously fast (near-instant, for every single web request), and have no single point of failure that could take down name resolution for the entire Internet.

## Concept

### DNS as a distributed, hierarchical database

**DNS (Domain Name System)** is not a single server or database — it is deliberately implemented as a **distributed system**, structured as a hierarchy, so that no single machine holds (or needs to answer queries about) the entire namespace.

```
                              . (root)
                    ┌───────────┼───────────┐
                  .com        .org         .net      ... (Top-Level Domains, TLDs)
                    │
          ┌─────────┼─────────┐
      example.com  google.com  ...   (authoritative for their own domain)
          │
    www.example.com   mail.example.com   ...
```

| Server type | Job |
|---|---|
| **Root DNS servers** | Know how to find the authoritative servers for every Top-Level Domain (`.com`, `.org`, `.net`, country codes, etc.) — the very top of the hierarchy |
| **TLD DNS servers** | Know how to find the authoritative servers for every domain registered under that TLD (e.g., every `.com` domain) |
| **Authoritative DNS servers** | Hold the actual, definitive records for a specific domain (e.g., `example.com`'s authoritative server knows exactly what IP address `www.example.com` currently points to) — typically run by the organization itself or its hosting/DNS provider |
| **Local DNS resolver (recursive resolver)** | Usually run by your ISP or a public resolver service; the first server your device actually asks — it does the work of tracking down the answer across the hierarchy on your behalf |

No single server needs to know the entire namespace — each layer only needs to know how to point toward the *next* layer down, which is exactly what makes this design scale to hundreds of millions of names without any single machine being a bottleneck.

### The resolution process: iterative and recursive queries

When you visit `www.example.com` for the first time, here's what actually happens (assuming nothing is cached yet):

```
Your device
    │
    │ 1. "What's the IP for www.example.com?"
    ▼
Local DNS Resolver ────2──▶ Root Server: "Who handles .com?" ──▶ (gets TLD server address)
    │
    │────3──▶ .com TLD Server: "Who handles example.com?" ──▶ (gets authoritative server address)
    │
    │────4──▶ example.com's Authoritative Server: "What's the IP for www.example.com?"
    │                                              ──▶ (gets the actual IP address)
    │
    ▼ 5. returns final IP address to your device
Your device now has the IP and can begin, e.g., an HTTP request (Topic 2) to that address
```

- Steps 2–4 (the local resolver querying root, then TLD, then authoritative servers, one at a time, each response pointing it to the next place to ask) are **iterative queries** — each server gives back either the final answer or a referral to ask someone else; the querier itself keeps re-asking, hop by hop.
- Step 1 (your device asking the local resolver, expecting the resolver to fully handle everything and hand back a final answer) is a **recursive query** — your device makes exactly one request and expects a complete answer, not a referral.

In practice, this is exactly the split you'll see: end-user devices almost always issue a recursive query to their local resolver, and that resolver then performs iterative queries against the rest of the hierarchy on the user's behalf.

### DNS records

Each authoritative server stores **resource records**, each mapping a name to some piece of information:

| Record type | Maps | Example use |
|---|---|---|
| **A** | Hostname → IPv4 address | The most common lookup — "what's the IP for this name" |
| **AAAA** | Hostname → IPv6 address | Same purpose, for IPv6 (Module 05) |
| **CNAME** | Alias hostname → canonical hostname | Letting `www.example.com` point to `example.com` (or a CDN-provided hostname) without duplicating the actual IP mapping |
| **MX** | Domain → mail server hostname | Tells other mail servers where to deliver email for this domain (Topic 4) |
| **NS** | Domain → authoritative name server hostname | How one level of the hierarchy points to the next |

### Caching: why DNS is fast in practice

If every single lookup required walking the entire hierarchy from the root, DNS would be far too slow for real-world use. In practice, **caching** at every level — your device, your local resolver, even intermediate servers — means the vast majority of lookups are answered from a nearby cache, not a fresh walk through the hierarchy. Records include a **TTL (Time To Live)** value specifying how long a cached copy may be reused before it should be re-fetched, letting domain owners control the trade-off between lookup speed (longer TTL, more caching) and how quickly a change (e.g., migrating to a new server) propagates to all users (shorter TTL, less stale caching).

## Real-World Analogy

DNS is like a global, hierarchical phone-book system rather than one impossibly large phone book. Instead of one book listing every phone number on Earth, you have: a top-level directory that tells you which regional phone-book office handles "everyone whose last name starts with a company name ending in `.com`," that regional office tells you which specific company's own internal directory to check, and that company's own directory finally gives you the exact extension you were looking for. Once you've looked something up, you jot it in your personal notebook (cache) so you don't repeat the whole lookup chain next time you need the same number — at least until enough time passes that you decide to double check it's still correct (TTL expiry).

## Advantages of DNS's Design

- **Scales to hundreds of millions of names** with no single database or server needing to hold the entire namespace.
- **No single point of failure** — root and TLD server responsibilities are replicated across many physical servers worldwide.
- **Decouples names from addresses**, letting the IP address behind a name change freely (server migrations, load balancing, failover) without requiring any change to the human-facing name.

## Limitations / Failure Modes

- **Cache staleness** — if a domain's IP changes before cached records expire (via TTL), some users may briefly be directed to the old address until their cache refreshes.
- **A single point of attack risk historically** — DNS's trust model (before security extensions like DNSSEC) allows an attacker who can intercept or spoof responses to redirect users to a malicious address; this is one of the concrete motivations behind the security mechanisms discussed in Module 09.
- **Added latency on a cache miss** — a full, uncached resolution chain (root → TLD → authoritative) adds real, noticeable delay before an application's *actual* work (like an HTTP request) can even begin, which is why aggressive caching is so important in practice.

## Best Practices

- Set DNS TTLs deliberately based on how often you expect the underlying IP to change — a long TTL for stable infrastructure (faster lookups, less server load), a short TTL if you anticipate needing to redirect traffic quickly (e.g., during a migration or failover).
- When diagnosing "the site works for some people but not others" issues, consider DNS caching/propagation delay as a likely cause before assuming a server-side or network problem.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "DNS is a single global database somewhere." | It's a distributed hierarchy of many independently-operated servers (root, TLD, authoritative), each responsible for only part of the namespace — no single database holds everything. |
| "Changing a domain's DNS record takes effect everywhere instantly." | Cached copies of the old record persist at resolvers and devices worldwide until their TTL expires — propagation can take anywhere from seconds to the full TTL duration, commonly up to 24-48 hours for conservatively-configured records. |
| "A recursive query and an iterative query are the same thing, just different names." | A recursive query expects the resolver to return a complete final answer in one exchange; an iterative query may return a referral ("ask this other server instead"), requiring the querier to follow up itself. |

## Interview Questions

1. **Q: Why isn't DNS implemented as a single centralized database?**
   A: A single database would be both a scalability bottleneck (every one of billions of daily lookups hitting one place) and a single point of failure. The hierarchical, distributed design spreads responsibility across root, TLD, and authoritative servers, none of which needs to know the entire namespace.

2. **Q: What's the difference between a recursive and an iterative DNS query?**
   A: In a recursive query, the querier expects a complete final answer from the server it asked (typically what an end-user device sends to its local resolver). In an iterative query, the server may respond with a referral to another server rather than a final answer, and the querier must follow up itself (typically what a local resolver does against root/TLD/authoritative servers).

3. **Q: What does a DNS record's TTL control, and what's the trade-off in setting it?**
   A: TTL controls how long a cached copy of a record may be reused before requiring a fresh lookup. A longer TTL means faster average lookups and less load on authoritative servers, but slower propagation if the underlying IP address changes; a shorter TTL means the opposite trade-off.

## Summary

- DNS solves the problem of mapping human-friendly hostnames to numeric IP addresses, at global scale, with no single point of failure.
- It's structured as a **hierarchy**: root servers → TLD servers → authoritative servers, each responsible for only part of the namespace.
- End-user devices issue **recursive** queries to a local resolver, which performs **iterative** queries against the hierarchy on their behalf.
- **Caching**, governed by each record's **TTL**, is what makes DNS fast enough for everyday use despite its distributed structure.

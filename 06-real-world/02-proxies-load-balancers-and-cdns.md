# Proxies, load balancers and CDNs

[Home](../README.md) › [Part 6: Real world](README.md) › Chapter 2

**In this chapter you'll learn:**

- the difference between a forward and a reverse proxy
- how one website can be served by hundreds of machines
- what happens when one of them breaks
- how a CDN brings websites closer to you

**Helpful to know first:** headers, status codes and caching from [HTTP](../05-application/02-http.md), and why distance causes delay, from [Networks and packets](../01-foundations/02-networks-and-packets.md).

## The problem

You build a website, and it runs on one server. Then it becomes popular:

1. **Too much work.** One machine can't answer everyone.
2. **A single point of failure.** If it breaks, the whole site is down.
3. **Distance.** For visitors on another continent, every round trip is slow.

The solution to all three is to put something **in between** the visitor and the server.

## An everyday analogy

Think of a popular restaurant chain:

- The **host at the door** greets everyone and leads them to a free table. Guests don't choose their waiter. That's a **load balancer**.
- If a waiter is ill, the host simply stops sending guests to them. That's a **health check**.
- Rather than having everyone travel to one restaurant, the chain opens **branches in every city**, serving the same dishes. That's a **CDN**.

**Where the analogy breaks down:** a branch has to cook every meal. A CDN can make as many copies of a file as it likes, almost for free.

## Proxies: someone in the middle

A **proxy** receives a request and passes it on for someone else. There are two kinds, and the difference is **whose side they're on**:

![A forward proxy sits in a company network between laptops and any website. A reverse proxy sits in a website's network between any visitor and the servers.](images/02-proxies-load-balancers-and-cdns-proxies.svg)

| | Forward proxy | Reverse proxy |
|---|---|---|
| **Works for** | The clients | The servers |
| **Who sets it up** | Your company or school | The website's owner |
| **Hides** | Which client is asking | Which server is answering |
| **Used for** | Blocking sites, keeping records, saving copies | Sharing the load, handling TLS, caching, protection |

You use reverse proxies all the time without knowing it. Popular software for this includes **nginx**, **HAProxy** and **Envoy**.

## Load balancers: sharing the work

A **load balancer** is a reverse proxy, or similar device, that spreads requests across several servers. It can choose in different ways:

| Method | How it picks | Good for |
|---|---|---|
| **Round robin** | Each server in turn | Requests that all take about the same time |
| **Least connections** | The server with the fewest open connections | Requests of very different lengths |
| **Weighted** | Stronger servers get a larger share | A mixture of old and new machines |
| **Hash** | The same visitor always goes to the same server | Servers that keep something about you in memory |

### Health checks

Every few seconds, the load balancer asks each server, "Are you OK?", often with a simple request such as `GET /health`. If a server fails several times in a row, it gets no more visitors until it recovers.

```mermaid
sequenceDiagram
    participant L as Load<br/>balancer
    participant A as Server 1
    participant B as Server 2
    L->>A: GET /health
    A->>L: 200 OK
    L-xB: GET /health
    Note over B: Crashed
    Note over L: Server 2 failed:<br/>stop using it
    L->>A: All requests go to server 1
    Note over B: Restarted
    L->>B: GET /health
    B->>L: 200 OK
    Note over L: Server 2 is back:<br/>share again
```

### Layer 4 and layer 7

You'll often hear these two terms, which come from the [OSI model](../01-foundations/03-layers-and-encapsulation.md):

| | Layer 4 | Layer 7 |
|---|---|---|
| **Sees** | IP addresses and ports | The whole HTTP request |
| **Can do** | Pass on connections very quickly | Send `/images` to one group of servers and `/api` to another |
| **Encryption** | Can pass it through untouched | Has to decrypt HTTPS first |

### Errors from the middle

Now some of the status codes from the HTTP chapter make more sense. They usually come from the **proxy or load balancer**, not from the application:

| Code | What it's telling you |
|---|---|
| `502 Bad Gateway` | "I got a broken answer, or no connection, from the server behind me" |
| `503 Service Unavailable` | Often "I have no healthy servers left" |
| `504 Gateway Timeout` | "The server behind me took too long" |

## CDNs: closer to everyone

A **CDN** (content delivery network) is a large group of servers in many cities. They keep copies of a website's files, and answer visitors nearby:

![An origin server in London feeds CDN edge servers in Mumbai, Tokyo and New York. Each region's visitors use the nearest one.](images/02-proxies-load-balancers-and-cdns-cdn.svg)

- The website's own server is called the **origin**.
- The CDN's servers are called **edge servers**.
- If the edge has a fresh copy, that's a **cache hit**. If not, it's a **cache miss**, and the edge fetches the file from the origin, keeps a copy and passes it on.

Only the **first** visitor in each area has to wait for the long trip.

CDNs also help to absorb attacks, because the traffic is spread over a huge network. Well-known ones include Cloudflare, Akamai, Fastly and Amazon CloudFront.

### What can be copied?

| Content | Can it be cached? |
|---|---|
| Images, styles, scripts, video | Yes, often for a long time |
| News pages | Yes, perhaps for a minute |
| Your basket or bank balance | No, it's different for each person |

The website controls this with the `Cache-Control` header. Getting it wrong can be serious: if a private page is cached, the next visitor might see **your** data.

## Worked examples

### 1. How much faster is a CDN?

A visitor is 200 ms away from the origin, there and back, but only 20 ms from an edge server. **90%** of requests are cache hits. We'll count only one round trip for each request.

- A hit takes 20 ms.
- A miss takes 20 + 200 = 220 ms, because the edge has to ask the origin.
- Average: (0.9 × 20) + (0.1 × 220) = 18 + 22 = **40 ms**

That's five times faster than the 200 ms it would take without a CDN. Notice that the misses make up more than half of the average. Raising the hit rate to 99% would bring it down to 22 ms.

### 2. How much safer are two servers?

One server works **99%** of the time. It's down for about 3.7 days a year.

With two servers behind a load balancer, the site is only down if **both** fail at once:

> 0.01 × 0.01 = 0.0001, so it's down 0.01% of the time and up **99.99%**

That's less than an hour a year. But this assumes that the two fail **independently**. If they share a power supply, a network cable or the same software bug, they can easily go down together. The load balancer must not be a single point of failure either, so those usually come in pairs too.

## Try it yourself

### 1. Spot a CDN

```bash
curl -4 -sI https://example.com
```

Look for headers that give it away. This is a shortened sample:

```text
server: cloudflare
age: 10288
cf-cache-status: HIT
cf-ray: 1234567890abcdef-LHR
```

- `HIT` means it came from the cache.
- `age` is how long the copy has been kept, in seconds.
- With Cloudflare, the letters at the end of `cf-ray` are an airport code for the city that answered you. `LHR` is London Heathrow.

Other CDNs use different headers. Try this with a few websites, and look for `x-cache`, `via` or `x-served-by`. Some sites show nothing.

### 2. See several servers behind one name

```bash
nslookup google.com
nslookup example.com
```

Some names return several addresses, which is a simple way to spread visitors. Others return just one, with a load balancer behind it.

### 3. Be the load balancer

You have servers A, B and C, and use round robin. Requests 1 to 6 arrive, but B fails its health check after request 3. Which server gets each request?

<details>
<summary>Show answer</summary>

<br/>

| Request | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| Server | A | B | C | A | C | A |

After B is removed, the turns go between A and C.

</details>

## Common misconceptions

**"A proxy and a VPN are the same."**
A proxy usually handles certain kinds of traffic, such as web requests. A VPN carries all of a device's packets, and encrypts them as far as the VPN server.

**"A load balancer makes each request faster."**
It lets you serve **more** requests at once. One request on a quiet site takes just as long, or very slightly longer.

**"A CDN is a replacement for my server."**
The origin still has to create the pages, and handle everything that can't be cached.

**"With a CDN, changes appear immediately."**
Old copies stay until they expire, unless you tell the CDN to delete them. This is called **purging**.

## Going deeper (optional)

<details>
<summary><b>How does the server know the visitor's real address?</b></summary>

<br/>

Behind a proxy, every connection seems to come from the proxy. So it adds a header:

```text
X-Forwarded-For: 198.51.100.7
```

There's a trap here: a visitor can send this header too, with a false address in it. The server should only believe it if the request came from a proxy that it knows.

</details>

<details>
<summary><b>How are you sent to the nearest edge server?</b></summary>

<br/>

There are two common ways:

- **DNS:** the CDN's DNS servers give different answers, depending on where the question comes from.
- **Anycast:** many servers around the world share **the same IP address**. [BGP](../03-internet-layer/03-routing.md) then leads each visitor to a nearby one. The public DNS service `1.1.1.1` works like this too.

"Nearest" means nearest in network terms, which isn't always the closest on a map.

</details>

<details>
<summary><b>What if the server remembers me, and I'm sent to a different one?</b></summary>

<br/>

Suppose your basket is stored in server 1's memory, and your next request goes to server 2. The basket seems to be empty.

One answer is **sticky sessions**, where the load balancer always sends you to the same server. But if that server breaks, your basket is gone. A better answer is to keep nothing important on the web servers, and store sessions in a shared database instead. Then any server can handle any request.

</details>

## Key terms

| Term | Meaning |
|---|---|
| **Proxy** | Something that passes on requests for someone else |
| **Forward proxy** | Works for clients |
| **Reverse proxy** | Works for servers |
| **Load balancer** | Shares requests between several servers |
| **Health check** | A regular test of whether a server is working |
| **CDN** | Servers in many places that keep copies close to visitors |
| **Origin** | The website's own server |
| **Edge server** | One of the CDN's servers, near visitors |
| **Cache hit** and **cache miss** | Whether a saved copy was available or not |

## Summary

- A **forward proxy** acts for clients, and a **reverse proxy** for servers.
- A **load balancer** shares the work, and **health checks** keep visitors away from broken servers.
- `502`, `503` and `504` often mean that something **behind** the proxy is in trouble.
- A **CDN** answers from a nearby copy, which reduces both delay and the load on the origin.
- Copies help only while content can safely be **shared**. Never cache private pages publicly.

## Quiz

**1. A school blocks social media with a proxy that all its computers must use. Is it a forward or a reverse proxy?**

<details>
<summary>Show answer</summary>

<br/>

A **forward proxy.** It sits on the clients' side and controls what they can reach.

</details>

**2. A site shows `504 Gateway Timeout`. Which part answered you, and which part was slow?**

<details>
<summary>Show answer</summary>

<br/>

The **proxy or load balancer** answered. The **server behind it** took too long.

</details>

**3. Some requests take a second, and others take a minute. Which method suits this better: round robin or least connections?**

<details>
<summary>Show answer</summary>

<br/>

**Least connections.** Round robin could give several long requests to the same server while others are idle.

</details>

**4. The first visitor to a page in Tokyo waits 220 ms, and the second only 20 ms. Why?**

<details>
<summary>Show answer</summary>

<br/>

The first was a **cache miss**, so the edge server had to fetch the page from the origin. The second was a **hit**, answered from the saved copy.

</details>

---

**Previous:** [Firewalls and VPNs](01-firewalls-and-vpns.md) · [Contents](../README.md#contents) · **Next:** [Common attacks](03-common-attacks.md)

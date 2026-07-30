# The Web and HTTP

## Learning Objectives

By the end of this section you should be able to:
- Explain the request/response model that HTTP is built on
- Read and interpret a raw HTTP request and response message
- Explain the difference between non-persistent and persistent connections, and why persistence matters
- Explain how cookies and caching work, and what problem each solves
- Describe, at a high level, what changed in HTTP/2 and HTTP/3 and why

## Prerequisites

- [Network Application Architectures and the Socket Interface](01-network-application-architectures-and-the-socket-interface.md)

## Motivation

HTTP is the protocol underlying the World Wide Web, and it's the cleanest possible first example of an application-layer protocol: a simple request/response exchange, with a human-readable message format, that you can genuinely read line-by-line and fully understand. Everything you learn here (persistent connections, statelessness, caching) reappears, in more complex form, in nearly every other application-layer protocol you'll meet.

## Problem Statement

A web browser needs to fetch a document (an HTML page, an image, a script) from a server it may have never contacted before, potentially thousands of miles away, running unknown server software. There needs to be an agreed-upon way to: ask for a specific resource, tell the server what kind of response is acceptable, and let the server respond with either the resource or a clear explanation of why it can't provide it.

## Concept

### The request/response model

**HTTP (HyperText Transfer Protocol)** defines exactly this exchange. It uses a **client-server architecture**: a browser (the client) sends an HTTP **request** message; a web server (a permanently-running process, listening on a well-known port — typically 80 for HTTP, 443 for HTTPS) sends back an HTTP **response** message.

```
   Browser (client)                          Web server
        │                                          │
        │──────── HTTP Request ──────────────────▶│   "GET /index.html — please send it to me"
        │                                          │
        │◀─────── HTTP Response ───────────────────│   "200 OK, here's the content"
        │                                          │
```

HTTP itself doesn't establish the underlying connection — it relies entirely on the transport layer (specifically TCP, Module 03) to reliably deliver its request and response messages. This is a direct, concrete example of layering (Module 01): HTTP is defined purely in terms of message content and exchange order, and simply assumes "a reliable byte-stream service exists," without needing to know how TCP achieves that reliability underneath.

### Anatomy of an HTTP request

```
GET /index.html HTTP/1.1
Host: www.example.com
User-Agent: Mozilla/5.0
Accept-Language: en-US
Connection: keep-alive

(optional body — used by methods like POST)
```

| Line/field | Meaning |
|---|---|
| **Method** (`GET`) | What action to perform. `GET` retrieves a resource; `POST` submits data (e.g., a form) to the server; `PUT`/`DELETE` are used for updating/removing a resource (common in APIs) |
| **URL/path** (`/index.html`) | Which resource, at this server, is being requested |
| **Version** (`HTTP/1.1`) | Which version of the protocol the client speaks |
| **Header lines** | Metadata about the request — `Host` (which website, since one server can host many), `User-Agent` (what software is asking), `Accept-Language`, and many others |

### Anatomy of an HTTP response

```
HTTP/1.1 200 OK
Date: Tue, 01 Jul 2025 10:00:00 GMT
Server: Apache/2.4
Content-Type: text/html
Content-Length: 1274

<html>...the actual page content...</html>
```

| Line/field | Meaning |
|---|---|
| **Status line** (`HTTP/1.1 200 OK`) | Protocol version, a numeric status code, and a short human-readable phrase |
| **Header lines** | Metadata about the response — `Content-Type` (how to interpret the body — HTML, an image, JSON), `Content-Length` (how many bytes to expect) |
| **Body** | The actual requested content |

### Status codes — the vocabulary of "what happened"

| Range | Meaning | Common example |
|---|---|---|
| 2xx | Success | `200 OK` — request succeeded, here's the content |
| 3xx | Redirection | `301 Moved Permanently` — the resource is now at a different URL |
| 4xx | Client error | `404 Not Found` — the requested resource doesn't exist; `403 Forbidden` — you're not allowed to access it |
| 5xx | Server error | `500 Internal Server Error` — the server itself failed while trying to handle a valid request |

### Persistent vs. non-persistent connections

Early HTTP (1.0) used **non-persistent connections**: a separate underlying TCP connection was opened, used for exactly one request/response pair, then closed — meaning a page with 20 embedded images required (in the least efficient case) 20 separate connection setups. Since establishing a TCP connection itself costs at least one round-trip time (Module 03) before any actual data can even be requested, this overhead compounds badly for pages with many resources.

**Persistent connections** (the default since HTTP/1.1) keep the same underlying TCP connection open across multiple sequential requests/responses, avoiding repeated connection-setup overhead. This is a direct, practical payoff of understanding Module 03's transport-layer connection cost.

### Statelessness and cookies

HTTP itself is **stateless** — the server, by design, keeps no memory of previous requests from the same client. This is deliberately simple and scalable (a server doesn't need to track per-client state for every request), but it creates a real problem: how does a website "remember" that you're logged in, or what's in your shopping cart, across multiple requests?

**Cookies** solve this: on a response, a server can include a `Set-Cookie` header containing a small piece of data; the browser stores it and automatically includes it (via a `Cookie` header) on every subsequent request to that same site. The server can then look up state associated with that cookie value (e.g., "this cookie value corresponds to a logged-in user") — effectively layering statefulness on top of an inherently stateless protocol, entirely through data the client carries back and forth.

### Web caching

A **web cache (proxy server)** sits between clients and origin servers, storing copies of previously-requested content. When a client requests something the cache already has a fresh copy of, the cache can respond directly, without contacting the origin server at all — reducing both response time for the client and load on the origin server and the network path to it.

To avoid serving stale content forever, HTTP supports a **conditional GET**: the client asks the server "send me this resource only if it's changed since [a given date/version]." If nothing has changed, the server can reply with a lightweight `304 Not Modified` response (no body at all) instead of resending the full content — the cache then knows its stored copy is still valid.

### A brief evolution: HTTP/2 and HTTP/3

The request/response model described above is the conceptual core of HTTP and hasn't changed — but its underlying performance mechanics have evolved:

- **HTTP/2** allows multiple requests/responses to be interleaved (multiplexed) over a *single* underlying TCP connection, instead of needing multiple connections or serializing requests one at a time — addressing a real limitation of HTTP/1.1 called head-of-line blocking, where one slow response could delay unrelated ones behind it on the same connection.
- **HTTP/3** goes further by replacing TCP itself with **QUIC** (built on top of UDP, briefly mentioned in Module 01's history topic) as the underlying transport, which removes a subtler form of head-of-line blocking that exists at the TCP layer itself (a single lost TCP segment stalls *all* multiplexed streams on that connection, since TCP guarantees strict in-order byte delivery — Module 03 covers exactly why).

## Real-World Analogy

HTTP's request/response model is like ordering at a counter-service restaurant: you walk up (a connection is available), state exactly one clear request ("one burger, no onions" — a GET request with headers specifying preferences), and the counter staff responds with either your order (`200 OK` + body) or a clear reason they can't fulfill it ("we're out of that" — a 4xx/5xx style response). A non-persistent connection is like leaving the building and re-entering the line for every single item you want, even from the same restaurant; a persistent connection is like staying at the counter and placing several orders in a row without leaving.

## Advantages of HTTP's Design

- **Human-readable text format** (in HTTP/1.1) makes it easy to debug by simply reading raw messages.
- **Statelessness** keeps the core protocol and servers simple and scalable, with statefulness added only where genuinely needed, via cookies.
- **Caching support** built into the protocol (conditional GET, cache-control headers) meaningfully reduces both latency and network load at internet scale.

## Disadvantages / Limitations

- **Statelessness pushes complexity onto cookies/sessions**, which introduces real privacy and tracking concerns (third-party cookies tracking users across unrelated sites is a direct consequence of this mechanism being reused for purposes beyond its original "remember this one site's session" intent).
- **HTTP/1.1's persistent connections still serialize head-of-line** at the application level under certain conditions, which HTTP/2 was specifically built to address.
- **Plain HTTP has no security** (no encryption, no integrity protection) — this is why HTTPS (HTTP layered over TLS, Module 09) is the deployed default today.

## Best Practices

- When debugging a "slow website" complaint, check whether persistent connections/HTTP-2 multiplexing are actually in effect and whether caching headers are configured correctly — these are frequently the actual cause, not server compute capacity.
- Never rely on cookies alone for security-sensitive session data without proper protections (Module 09) — cookie values are visible to and can be manipulated by anything with access to the client.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "HTTP is a stateful protocol because websites remember my login." | HTTP itself is stateless by design; statefulness is layered on top entirely via cookies (client-carried data) and server-side session lookups keyed by that cookie value — not a native feature of the protocol's request/response exchange. |
| "A 404 means the server is broken." | A 404 (`Not Found`) is a normal, well-formed response indicating the *client* requested a resource that doesn't exist — it's a successful HTTP exchange reporting an expected outcome, not a server malfunction (that would be a 5xx code). |
| "HTTP/2 and HTTP/3 changed what a request/response looks like conceptually." | Both preserve HTTP's core request/response semantics; they change the underlying transport mechanics (multiplexing over one TCP connection for HTTP/2; replacing TCP with QUIC for HTTP/3) to remove performance limitations, not the request/response model itself. |

## Interview Questions

1. **Q: Is HTTP a stateful or stateless protocol, and how do websites maintain login sessions despite this?**
   A: HTTP is stateless — the server keeps no memory of prior requests from a client. Login sessions work via cookies: the server sends a `Set-Cookie` header once, the browser automatically resends that cookie on every subsequent request, and the server looks up session state keyed by that cookie value.

2. **Q: What problem do persistent HTTP connections solve, and why does it matter?**
   A: They avoid re-establishing a new TCP connection (which costs at least one added round-trip time) for every single request on a page with many resources, significantly reducing the total time to load a page with multiple embedded objects.

3. **Q: What does a conditional GET request accomplish, and what response indicates the cache's copy is still valid?**
   A: It lets a client ask a server to send a resource only if it has changed since a given time/version; if unchanged, the server responds with a lightweight `304 Not Modified` (no body), letting the client's cache confirm its stored copy is still good without re-downloading the full content.

4. **Q: What specific problem does HTTP/2's multiplexing solve, and what problem does HTTP/3 (QUIC) solve beyond that?**
   A: HTTP/2 lets multiple requests/responses share a single TCP connection concurrently, avoiding the need for multiple connections or strict serialization at the application level. HTTP/3 additionally removes TCP-layer head-of-line blocking (where a single lost segment stalls all multiplexed streams on that connection, due to TCP's strict in-order delivery guarantee) by replacing TCP with QUIC, built on UDP.

## Summary

- HTTP is a **client-server, request/response** protocol; the client sends a request (method, path, headers), the server sends a response (status code, headers, body).
- It relies on the transport layer (TCP) for reliable delivery, and doesn't manage connections itself beyond that.
- **Persistent connections** (default since HTTP/1.1) avoid re-establishing a TCP connection per request.
- HTTP is **stateless**; **cookies** layer statefulness (sessions, logins, carts) on top.
- **Web caching** and **conditional GET** reduce latency and load by avoiding redundant transfers of unchanged content.
- **HTTP/2** (multiplexing over one connection) and **HTTP/3** (QUIC over UDP) preserve HTTP's request/response model while fixing underlying performance limitations.

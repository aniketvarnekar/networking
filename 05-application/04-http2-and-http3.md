# HTTP/2 and HTTP/3

[Home](../README.md) › [Part 5: Application](README.md) › Chapter 4

**In this chapter you'll learn:**

- why HTTP/1.1 struggles with modern web pages
- how HTTP/2 sends many things at once over one connection
- why HTTP/3 left TCP behind
- how to see which version a website uses

**Helpful to know first:** requests and responses, from [HTTP](02-http.md), head-of-line blocking, from [UDP](../04-transport/02-udp.md), and what each handshake costs, from [TLS and HTTPS](03-tls-and-https.md).

## The problem

In the 1990s, a web page was some text and a few pictures. Today, it can easily need a hundred files or more. HTTP/1.1 has three weaknesses here:

1. **One at a time.** On each connection, a response has to finish before the next can begin.
2. **Repetition.** Every request sends nearly the same headers again, including long cookies.
3. **Slow starts.** Each extra connection needs its own TCP and TLS handshakes, and starts slowly.

Browsers work around the first by opening about **six connections** to each site. That helps, but makes the third worse.

## An everyday analogy

Imagine a supermarket with one checkout:

- **HTTP/1.1:** if the person in front has a full trolley, you wait, even with a single item. Opening six checkouts helps, but there are still queues.
- **HTTP/2:** one very fast cashier takes a few items from each customer in turn. Small shops are finished quickly, whoever is in front.
- **HTTP/3:** the same, except that if one customer drops something, only **they** have to stop. With HTTP/2, the whole belt stops.

**Where the analogy breaks down:** real items can't be taken in turn without mixing up the bags. HTTP/2 labels every piece with the request it belongs to, so nothing gets confused.

## HTTP/2: many things at once

HTTP/2 (2015) keeps the methods, headers and status codes you already know. What changes is **how they're sent**. Each message is cut into small labelled pieces called **frames**, and frames from different files can share one connection:

![With HTTP/1.1, files wait behind slow file B. With HTTP/2, B is split into pieces and the other files are sent in between.](images/04-http2-and-http3-multiplexing.svg)

This is called **multiplexing**. Each request and its response form a **stream**, and each frame carries its stream's number.

HTTP/2 also **compresses headers**. Both sides remember what was sent before, so a repeated header shrinks to a byte or two.

### What still goes wrong

HTTP/2 uses a single TCP connection. TCP doesn't know about streams. It only sees one long line of bytes that must be delivered in order.

If one packet is lost, TCP holds back **everything** behind it until it has been sent again, including pieces of files that arrived perfectly. It's head-of-line blocking again, one layer further down. On networks that lose a lot of packets, HTTP/2 can even be slower than six separate connections.

## HTTP/3: a new foundation

The problem was in TCP itself. So HTTP/3 (2022) doesn't use it. It runs on **QUIC**, a newer protocol built on top of UDP:

![HTTP/1.1 and HTTP/2 run over TLS, TCP and IP. HTTP/3 runs over QUIC with TLS built in, then UDP and IP.](images/04-http2-and-http3-stacks.svg)

QUIC does TCP's job, resending lost data and controlling its speed, with three improvements:

| Improvement | Why it matters |
|---|---|
| **Independent streams** | A lost packet only delays the file it belongs to |
| **One handshake instead of two** | Connecting and encrypting happen at the same time |
| **Connections that can move** | Your download survives a change from Wi-Fi to mobile data |

The last one works because a QUIC connection has its own **connection ID**. A TCP connection is tied to the [addresses and ports at both ends](../04-transport/01-ports-and-sockets.md#sockets), so it breaks when your IP address changes.

### Fewer round trips

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    Note over B,S: HTTP/2: TCP, then TLS
    B->>S: SYN
    S->>B: SYN-ACK
    B->>S: TLS hello
    S->>B: TLS hello, certificate
    B->>S: GET /page (after 2 round trips)
    Note over B,S: HTTP/3: QUIC does both
    B->>S: QUIC and TLS hello
    S->>B: QUIC and TLS hello, certificate
    B->>S: GET /page (after 1 round trip)
```

## A worked example: loading 30 small files

A page needs 30 small files from a server that is 50 ms away and back. Each is small enough to arrive as soon as it's asked for, so round trips are all that matter. To keep it simple, nothing is lost and all connections open at the same time.

**HTTP/1.1, with 6 connections**

- TCP and TLS handshakes: 2 round trips = 100 ms
- 6 files at a time: 30 ÷ 6 = 5 rounds = 250 ms
- Total: **350 ms**

**HTTP/2, with 1 connection**

- TCP and TLS handshakes: 2 round trips = 100 ms
- All 30 requests at once: 1 round = 50 ms
- Total: **150 ms**

**HTTP/3, with 1 connection**

- One QUIC handshake: 1 round trip = 50 ms
- All 30 requests at once: 1 round = 50 ms
- Total: **100 ms**

Real pages show smaller differences, because files have different sizes, and speed limits and server time matter too. The further away the server is, the more the round trips count.

## All three side by side

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Became a standard | 1997 | 2015 | 2022 |
| Built on | TCP | TCP | QUIC, over UDP |
| Format | Text | Binary frames | Binary frames |
| Many files at once on one connection | No | Yes | Yes |
| One lost packet delays | That connection | Every file | Only the file affected |
| Round trips before the first request | 2 with TLS 1.3 | 2 with TLS 1.3 | 1 |
| Encryption | Optional | Always, in browsers | Always |

All three are in use today, and most websites support several. Your browser picks the best one that both sides understand.

## How does a browser choose?

- **HTTP/2:** agreed during the TLS handshake. The browser lists the versions it supports, and the server picks one. No extra time is needed.
- **HTTP/3:** the browser usually connects with HTTP/2 first. The server's reply can include a header saying that HTTP/3 is available, and the browser uses it from then on:

```text
alt-svc: h3=":443"; ma=86400
```

This says "I also speak HTTP/3 (`h3`) on port 443, and you can remember that for 86,400 seconds". Some sites announce it in DNS instead, so it can be used on the very first visit. If UDP is blocked, the browser goes back to HTTP/2.

## Try it yourself

### 1. Ask for a particular version

```bash
curl -s --http1.1 -o /dev/null -w '%{http_version}\n' https://example.com
curl -s --http2 -o /dev/null -w '%{http_version}\n' https://example.com
```

You should see `1.1`, then `2`. Many copies of curl don't include HTTP/3 yet. To check yours, run `curl --version` and look for `HTTP3` in the list of features. The curl that comes with Windows may not include HTTP/2 either.

### 2. Does this site offer HTTP/3?

```bash
curl -sI https://www.google.com | grep -i alt-svc
```

If you see `h3`, it does. Try a few of your favourite websites. On Windows, run `curl.exe -sI https://www.google.com` and look for the line yourself.

### 3. See what your browser uses

1. Open the developer tools (`F12`, or `Cmd+Option+I` on a Mac) and choose **Network**.
2. Right-click the column headings and turn on **Protocol**.
3. Load a large website.

You'll see `http/1.1`, `h2` or `h3` beside each file. Often there's a mixture, because one page uses files from several servers. Reload the page, and some `h2` entries may change to `h3`.

## Common misconceptions

**"HTTP/3 is unreliable because it uses UDP."**
QUIC adds its own reliability on top. Nothing goes missing.

**"HTTP/2 replaced HTTP/1.1."**
HTTP/1.1 is still widely used, especially between servers, and will be for a long time.

**"Websites have to be rewritten for HTTP/2 or HTTP/3."**
The methods, status codes and headers mean the same. Usually only the server's settings change.

**"HTTP/3 is always much faster."**
On a good connection to a nearby server, you may not notice. It helps most on mobile networks and over long distances.

## Going deeper (optional)

<details>
<summary><b>Can a browser send a request with no waiting at all?</b></summary>

<br/>

Yes, if it has visited recently. It can use a key left over from last time to send the request **in its very first message**. This is called **0-RTT**, for zero round trip time.

There's a catch: an attacker who records that message could send it again. So servers should only accept requests that are safe to repeat, such as opening a page, and not "pay £50".

</details>

<details>
<summary><b>What happened to old speed tricks?</b></summary>

<br/>

Web developers used to work around HTTP/1.1 by joining many small images into one, combining scripts into huge files, and spreading files over several domain names to get more connections.

With HTTP/2 and HTTP/3, these matter much less, and spreading files over several domains can actually slow things down, because each one needs its own connection.

</details>

<details>
<summary><b>Why not just improve TCP?</b></summary>

<br/>

People tried. But TCP is built into operating systems, and routers and firewalls make assumptions about how it looks. A changed TCP would be blocked in many places, and updates would take years to reach everyone.

QUIC avoids both problems. It looks like ordinary UDP from the outside, its details are encrypted so that equipment can't depend on them, and it's updated along with the browser.

</details>

## Key terms

| Term | Meaning |
|---|---|
| **Multiplexing** | Sending many things at once over one connection |
| **Stream** | One request and its response, within a shared connection |
| **Frame** (in HTTP) | A small labelled piece of a stream. Not the same as an Ethernet frame |
| **Header compression** | Not repeating headers that were already sent |
| **QUIC** | The protocol underneath HTTP/3, built on UDP |
| **Connection ID** | Lets a QUIC connection survive a change of address |
| **0-RTT** | Sending a request without waiting for a handshake |

## Summary

- HTTP/1.1 handles **one request at a time** on each connection.
- HTTP/2 **multiplexes** many requests over one TCP connection, but one lost packet delays them all.
- HTTP/3 uses **QUIC** over UDP, so a lost packet delays only one stream, and connecting takes fewer round trips.
- Methods, headers and status codes **stay the same** in all three.
- Browsers choose the version automatically, and fall back if needed.

## Quiz

**1. What does multiplexing mean in HTTP/2?**

<details>
<summary>Show answer</summary>

<br/>

Sending pieces of **many requests and responses at the same time** over one connection.

</details>

**2. One packet is lost while ten files are loading over HTTP/2. Why do all ten have to wait?**

<details>
<summary>Show answer</summary>

<br/>

They share one **TCP** connection, and TCP delivers every byte in order. It doesn't know that the bytes belong to different files.

</details>

**3. You walk out of your house during a download and your phone changes from Wi-Fi to mobile data. Which version can carry on without reconnecting?**

<details>
<summary>Show answer</summary>

<br/>

**HTTP/3.** QUIC recognises the connection by its connection ID, not by your IP address.

</details>

**4. In the worked example, how long would HTTP/1.1 take if the server were 200 ms away and back?**

<details>
<summary>Show answer</summary>

<br/>

**1,400 ms:** 2 round trips for the handshakes and 5 for the files makes 7, and 7 × 200 = 1,400. HTTP/3 would need 2 × 200 = 400 ms.

</details>

---

**Previous:** [TLS and HTTPS](03-tls-and-https.md) · [Contents](../README.md#contents) · **Next:** [WebSockets, SSH and email](05-websockets-ssh-and-email.md)

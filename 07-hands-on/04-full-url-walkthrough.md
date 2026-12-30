# The full URL walkthrough

[Home](../README.md) › [Part 7: Hands-on](README.md) › Chapter 4

**In this chapter you'll learn:**

- nothing new. That's the point

Everything here comes from an earlier chapter. This time, you'll see it all work together, and answer the question that these notes began with:

> **What really happens when you type a URL and press Enter?**

If a step feels unfamiliar, follow its link and come back.

## The scene

You open your laptop at home and join the Wi-Fi. You type this address and press Enter:

```text
https://www.example.com/notes/page.html
```

| Who | Address |
|---|---|
| Your laptop | `192.168.1.20`, MAC `3c:22:fb:00:00:20` |
| Your router, inside | `192.168.1.1`, MAC `a4:b1:c1:00:00:01` |
| Your router, outside | `198.51.100.7` |
| The web server | `203.0.113.80` |

![A laptop, home router, internet routers, a firewall and the web server. Link frames change at every hop. IP, TCP, and TLS with HTTP span the whole way.](images/04-full-url-walkthrough-journey.svg)

## Step 0: Before you press Enter

Your laptop has already been busy. When you opened it, it:

1. found the access point's beacon and [joined the Wi-Fi](../02-local-network/04-wifi.md#joining-a-network), proving that it knows the password without sending it
2. asked for an address with [DHCP](../03-internet-layer/04-dhcp.md): Discover, Offer, Request, ACK

It now has four settings: the address `192.168.1.20`, the mask `255.255.255.0`, the gateway `192.168.1.1`, and a DNS server, which is also `192.168.1.1`.

## Step 1: The browser reads the URL

It splits the address into [its parts](../01-foundations/01-what-happens-when-you-press-enter.md#first-read-the-address):

- **Scheme:** `https`, so it needs TLS, and port **443**
- **Host:** `www.example.com`
- **Path:** `/notes/page.html`

Then it checks whether it can avoid some work. Does it have a [fresh copy](../05-application/02-http.md#not-downloading-twice-caching) of this page? Is there already an open connection to this site? This time, the answer to both is no.

## Step 2: Who is www.example.com?

The browser needs an IP address. It looks in its own cache, then asks the operating system, which checks its cache and the hosts file. Nothing.

So the laptop has to ask its DNS server, `192.168.1.1`. That's on the local network, so it can deliver the question directly, but only if it knows the router's **MAC address**. If it doesn't, it first has to use [ARP](../02-local-network/03-arp.md):

> "Who has `192.168.1.1`?" "I do. I'm at `a4:b1:c1:00:00:01`."

Now it can send the [DNS](../05-application/01-dns.md) question, in a [UDP](../04-transport/02-udp.md) datagram to port 53. The router passes it on to a resolver. If the resolver doesn't have the answer either, it asks the root, then the `com` servers, then the servers for `example.com`.

The answer comes back: **`203.0.113.80`**, valid for 300 seconds.

## Step 3: Which way?

Is `203.0.113.80` on the local network? The laptop [compares it with its mask](../03-internet-layer/02-subnetting-and-cidr.md): its own network is `192.168.1.0/24`, and `203.0.113.80` isn't in it.

It looks in its [routing table](../03-internet-layer/03-routing.md). The only match is the **default route**, `0.0.0.0/0`, so the packet goes to the router. Its MAC address is already in the ARP cache.

## Step 4: Opening the connection (TCP)

The operating system picks a free [port](../04-transport/01-ports-and-sockets.md), 52814, and starts the [handshake](../04-transport/03-tcp-handshake.md):

> SYN → SYN-ACK → ACK

Let's follow that first SYN packet, because every later packet makes the same trip.

### Down through the layers

[Each layer wraps](../01-foundations/03-layers-and-encapsulation.md) what it gets from the layer above:

| Layer | Adds |
|---|---|
| Transport | From port 52814 to port 443, SYN |
| Internet | From `192.168.1.20` to `203.0.113.80`, TTL 64 |
| Link | From the laptop's MAC address to the **router's** MAC address |

### Through your home router

The router removes the frame, takes 1 away from the TTL, and does [NAT](../03-internet-layer/05-nat.md). It replaces `192.168.1.20:52814` with its public address and a free port, `198.51.100.7:40001`, and writes this in its table.

### Across the internet

Router after router reads the destination, finds the most specific route, takes 1 from the TTL, and puts the packet in a new frame. Between the networks of different companies, the routes come from [BGP](../03-internet-layer/03-routing.md#bgp-joining-the-internet-together).

### Into the data centre

A [firewall](../06-real-world/01-firewalls-and-vpns.md) checks its rules. TCP port 443 is allowed from anywhere, so the packet passes. For a large site, `203.0.113.80` would really be a [load balancer or a CDN's edge server](../06-real-world/02-proxies-load-balancers-and-cdns.md).

Here's what the addresses look like along the way:

![MAC addresses differ at each point. The source IP and port change once, at the router. The destination IP and port stay the same.](images/04-full-url-walkthrough-addresses.svg)

### And back

The SYN-ACK is sent to `198.51.100.7` port 40001. Your router finds that in its table, changes it back to `192.168.1.20:52814`, and passes it to your laptop. The laptop sends the final ACK, and the connection is open.

## Step 5: Making it private (TLS)

The browser and server do the [TLS handshake](../05-application/03-tls-and-https.md#the-tls-handshake):

1. The browser says hello, names the site it wants, and sends its half of the key exchange. It also lists the versions of HTTP it can use.
2. The server answers with its half, its **certificate**, and proof that it holds the private key.
3. The browser checks the name, the dates and the chain of signatures.

From here on, your ISP and everyone else in between see only scrambled data.

## Step 6: Asking for the page (HTTP)

Both sides have agreed on [HTTP/2](../05-application/04-http2-and-http3.md). The browser finally sends what you wanted all along. Written in the older, more readable style, it says:

```http
GET /notes/page.html HTTP/1.1
Host: www.example.com
Accept: text/html
```

The server works out the answer, perhaps with the help of a database in a [private subnet](../06-real-world/04-cloud-networking.md), and replies:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Cache-Control: max-age=3600
```

The page follows. It's larger than one packet, so [TCP](../04-transport/04-tcp-reliability-and-flow.md) splits it into segments. It starts with a few and sends more each round trip. If one goes missing, it's sent again, and you never notice.

## Step 7: Building the page

The browser reads the HTML and finds that it also needs a style sheet, a script and some images. It requests them all over the **same connection**, at the same time.

As they arrive, it works out the layout and draws the page. You see it appear.

## Step 8: Afterwards

- The connection stays open for a while, in case you click a link.
- The page and images stay in the cache.
- When nobody needs the connection any more, both sides send **FIN**. The side that closed first stays in `TIME_WAIT` for a little while.
- Your router eventually removes the entry from its NAT table.

## The whole thing in one picture

```mermaid
sequenceDiagram
    participant L as Laptop
    participant R as Router
    participant D as DNS<br/>resolver
    participant S as Web<br/>server
    Note over L,R: ARP
    L->>R: Who has 192.168.1.1?
    R->>L: I do
    Note over L,D: DNS
    L->>R: www.example.com?
    R->>D: www.example.com?
    D->>R: 203.0.113.80
    R->>L: 203.0.113.80
    Note over L,S: TCP (NAT at the router from here on)
    L->>S: SYN
    S->>L: SYN-ACK
    L->>S: ACK
    Note over L,S: TLS
    L->>S: Hello, half of the key
    S->>L: Hello, other half, certificate
    Note over L,S: HTTP, encrypted
    L->>S: GET /notes/page.html
    S->>L: 200 OK, and the page
    L->>S: GET style, script, images
    S->>L: 200 OK, and the files
```

## How long did it take?

Here are the same example numbers as in [Chapter 1](../01-foundations/01-what-happens-when-you-press-enter.md#a-worked-example-where-does-the-time-go), with a server 50 ms away and back:

| Step | Time | Running total | How it could be faster |
|---|---|---|---|
| DNS | 20 ms | 20 ms | A cached answer |
| TCP | 50 ms | 70 ms | A CDN close by, or reusing a connection |
| TLS | 50 ms | 120 ms | HTTP/3, which combines this with connecting |
| Request and reply travelling | 50 ms | 170 ms | A CDN close by |
| Server working | 30 ms | 200 ms | Faster code, or caching |

ARP takes only a millisecond or two, so it isn't listed. **About a fifth of a second**, for everything in this chapter to happen.

## What if a step goes wrong?

| Step | If it fails, you see | Check with |
|---|---|---|
| Wi-Fi or DHCP | No connection, or an address starting with `169.254` | `ifconfig`, `ip addr` or `ipconfig` |
| ARP | Nothing outside your computer can be reached | `arp -a` or `ip neigh` |
| DNS | "Server not found" | `nslookup` |
| Routing | "No route to host", or a timeout | `traceroute` |
| TCP | "Connection refused" or "timed out" | `nc -vz` |
| TLS | A certificate warning | `curl -v` |
| HTTP | 4xx or 5xx | `curl -I` |

The [troubleshooting chapter](03-troubleshooting.md) shows how to work through these.

## Try it yourself

### 1. Watch it all happen

Open [`web-visit.pcap`](samples/web-visit.pcap) once more, using `tcpdump` or Wireshark, and match each packet to a step in this chapter. Which step is missing?

<details>
<summary>Show answer</summary>

<br/>

**TLS** (step 5). The visit uses plain HTTP on port 80, which is why you can read the page in the capture. Step 0 isn't there either, because the laptop had already joined the network.

</details>

### 2. Explain it to someone

Tell a friend what happens when they press Enter, in about two minutes, without notes. The parts where you get stuck are the chapters to read again. Explaining something is the best test of whether you've understood it.

### 3. Tell it your own way

Choose something else you do every day, and trace it through the layers:

- sending a chat message
- joining a video call
- opening an app on mobile data

What stays the same? What's different? Which protocols would you expect to see?

## The big ideas

If you remember only a few things from these notes, choose these:

1. **Layers.** Each one does a single job and trusts the one below.
2. **Packets.** Everything is cut into small pieces that find their own way.
3. **Names, addresses and ports.** Names are for people, IP addresses find the computer, and ports find the program.
4. **Nobody is in charge.** No single router or server knows everything. Each one just knows the next step.
5. **The network may fail, so the ends must cope.** Reliability and security come from the two ends, not from the middle.
6. **Distance costs time.** Many clever ideas, such as caching, CDNs and HTTP/3, exist to avoid round trips.

## Final quiz

**1. Your laptop sends the very first packet to `203.0.113.80`. Whose MAC address is the destination?**

<details>
<summary>Show answer</summary>

<br/>

Your **router's**. A MAC address only reaches the next hop.

</details>

**2. Which address does the web server see as the sender?**

<details>
<summary>Show answer</summary>

<br/>

`198.51.100.7`, your router's **public address**, because of NAT.

</details>

**3. Why does DNS come before TCP?**

<details>
<summary>Show answer</summary>

<br/>

TCP needs an **IP address** to connect to, and all you typed was a name.

</details>

**4. Which happens first: checking the certificate, or sending the HTTP request? Why?**

<details>
<summary>Show answer</summary>

<br/>

**Checking the certificate.** Otherwise, the browser might send your cookies and data to an impostor.

</details>

**5. You reload the page ten seconds later. Which steps can probably be skipped?**

<details>
<summary>Show answer</summary>

<br/>

**DNS** (the answer is cached), and the **TCP and TLS handshakes** (the connection is still open). Many files can come from the browser's cache too.

</details>

**6. The page loads at home, but at work you get "connection timed out". `nslookup` gives the same address in both places. What do you suspect?**

<details>
<summary>Show answer</summary>

<br/>

A **firewall** at work is dropping the traffic. DNS works, and the site is clearly up.

</details>

**7. During the download, one packet is lost. Who notices, and who fixes it?**

<details>
<summary>Show answer</summary>

<br/>

The two **ends**. Your laptop's TCP keeps asking for the missing byte number, and the server's TCP sends it again. The routers in between do nothing.

</details>

**8. In one sentence: what really happens when you type a URL and press Enter?**

<details>
<summary>Show one possible answer</summary>

<br/>

Your computer finds the server's address with DNS, opens a TCP connection to it across many routers, uses TLS to make that connection private and check who it's talking to, and then asks for the page with HTTP.

If your version is different but covers the same ground, well done. You've got it.

</details>

## Where to go next

- **Practise.** Capture your own traffic, and read what you find.
- **Build something.** Set up a small web server, put it behind a reverse proxy, and add a certificate.
- **Go deeper.** The official documents behind these protocols, called **RFCs**, are free to read at [rfc-editor.org](https://www.rfc-editor.org/). Good ones to begin with are RFC 9293 (TCP), RFC 9110 (HTTP) and RFC 9846 (TLS 1.3).
- **Teach.** Explain a chapter to someone else.

---

**Previous:** [Troubleshooting](03-troubleshooting.md) · [Contents](../README.md#contents)

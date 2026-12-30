# Networking

Beginner-friendly notes on how computer networks work, with diagrams, worked examples and commands you can run yourself.

One question runs through all of them:

> **What really happens when you type a URL and press Enter?**

The first chapter gives a rough answer. Each chapter after that explains one piece of it properly, and the last chapter replays the whole journey in full detail.

```mermaid
flowchart LR
    A["You press Enter"] --> B["<b>DNS</b><br/>Find the server's<br/>IP address"]
    B --> C["<b>TCP</b><br/>Open a<br/>connection"]
    C --> D["<b>TLS</b><br/>Make it<br/>private"]
    D --> E["<b>HTTP</b><br/>Ask for<br/>the page"]
    E --> F["The page<br/>appears"]
```

Underneath every one of those steps, your local network and the internet are carrying the packets back and forth.

## Who this is for

You can use a computer and type commands into a terminal. That's all you need. No networking knowledge is assumed, and every new term is explained where it first appears.

## How to read these notes

- **New to networking?** Read the parts in order. Each one builds on the one before.
- **Looking for one topic?** Jump straight to its chapter from the tables below.
- **Need to look something up?** Go straight to the [CIDR table](03-internet-layer/02-subnetting-and-cidr.md#cidr-table), the [list of common ports](04-transport/01-ports-and-sockets.md#common-ports) or the [table of commands for each system](07-hands-on/01-command-line-tools.md#the-same-job-on-each-system).
- **Something not working?** Start with [Troubleshooting](07-hands-on/03-troubleshooting.md).
- **Short on time?** Skip anything marked **Going deeper**. Nothing later depends on it.

Almost every chapter has the same shape: the problem being solved, an everyday analogy, how it works, a worked example, something to try, common misconceptions, key terms, a summary and a short quiz.

The commands are written for macOS and Linux, with a note where Windows is different.

## Contents

There are 30 chapters in seven parts.

### [Part 1: Foundations](01-foundations/README.md)

What a network is, and the ideas everything else is built on.

| # | Chapter |
|---|---|
| 1 | [What happens when you press Enter](01-foundations/01-what-happens-when-you-press-enter.md) |
| 2 | [Networks and packets](01-foundations/02-networks-and-packets.md) |
| 3 | [Layers and encapsulation](01-foundations/03-layers-and-encapsulation.md) |

### [Part 2: Local network](02-local-network/README.md)

How devices in the same home or office talk to each other.

| # | Chapter |
|---|---|
| 1 | [Ethernet and MAC addresses](02-local-network/01-ethernet-and-mac-addresses.md) |
| 2 | [Switches and VLANs](02-local-network/02-switches-and-vlans.md) |
| 3 | [ARP](02-local-network/03-arp.md) |
| 4 | [Wi-Fi](02-local-network/04-wifi.md) |

### [Part 3: Internet layer](03-internet-layer/README.md)

How packets find their way across the world.

| # | Chapter |
|---|---|
| 1 | [IPv4 addresses](03-internet-layer/01-ipv4-addresses.md) |
| 2 | [Subnetting and CIDR](03-internet-layer/02-subnetting-and-cidr.md) |
| 3 | [Routing](03-internet-layer/03-routing.md) |
| 4 | [DHCP](03-internet-layer/04-dhcp.md) |
| 5 | [NAT](03-internet-layer/05-nat.md) |
| 6 | [IPv6](03-internet-layer/06-ipv6.md) |

### [Part 4: Transport](04-transport/README.md)

How data reaches the right program, complete and in order.

| # | Chapter |
|---|---|
| 1 | [Ports and sockets](04-transport/01-ports-and-sockets.md) |
| 2 | [UDP](04-transport/02-udp.md) |
| 3 | [The TCP handshake](04-transport/03-tcp-handshake.md) |
| 4 | [TCP reliability and flow](04-transport/04-tcp-reliability-and-flow.md) |

### [Part 5: Application](05-application/README.md)

The protocols that programs use to talk to each other.

| # | Chapter |
|---|---|
| 1 | [DNS](05-application/01-dns.md) |
| 2 | [HTTP](05-application/02-http.md) |
| 3 | [TLS and HTTPS](05-application/03-tls-and-https.md) |
| 4 | [HTTP/2 and HTTP/3](05-application/04-http2-and-http3.md) |
| 5 | [WebSockets, SSH and email](05-application/05-websockets-ssh-and-email.md) |

### [Part 6: Real world](06-real-world/README.md)

What sits between you and the servers you use every day.

| # | Chapter |
|---|---|
| 1 | [Firewalls and VPNs](06-real-world/01-firewalls-and-vpns.md) |
| 2 | [Proxies, load balancers and CDNs](06-real-world/02-proxies-load-balancers-and-cdns.md) |
| 3 | [Common attacks](06-real-world/03-common-attacks.md) |
| 4 | [Cloud networking](06-real-world/04-cloud-networking.md) |

### [Part 7: Hands-on](07-hands-on/README.md)

Use the tools, find faults, and follow one request from start to finish.

| # | Chapter |
|---|---|
| 1 | [Command-line tools](07-hands-on/01-command-line-tools.md) |
| 2 | [tcpdump and Wireshark](07-hands-on/02-tcpdump-and-wireshark.md) |
| 3 | [Troubleshooting](07-hands-on/03-troubleshooting.md) |
| 4 | [The full URL walkthrough](07-hands-on/04-full-url-walkthrough.md) |

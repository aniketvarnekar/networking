# Firewalls and VPNs

[Home](../README.md) › [Part 6: Real world](README.md) › Chapter 1

**In this chapter you'll learn:**

- how a firewall decides what to let through
- why replies get in, although strangers don't
- how a VPN protects traffic, and what it doesn't protect
- how to check the firewall on your own computer

**Helpful to know first:** [ports](../04-transport/01-ports-and-sockets.md), slash notation such as `/24` from [Subnetting and CIDR](../03-internet-layer/02-subnetting-and-cidr.md), and [encryption](../05-application/03-tls-and-https.md).

## The problem

The internet lets any computer send packets to any other. That's what makes it useful, but it causes two problems:

1. **Unwanted visitors.** Your database should talk to your web server, not to everyone on Earth.
2. **Untrusted paths.** You may need to reach your company's private network from a hotel, over equipment you know nothing about.

A **firewall** deals with the first, and a **VPN** with the second.

## An everyday analogy

- A **firewall** is the security desk of an office building. A guard has a list of rules: visitors for the shop may enter, deliveries go round the back, and everyone else is turned away. People who work there and just went out for lunch are let back in.
- A **VPN** is a private, covered walkway from your home to the office. You're crossing public ground, but nobody outside can see you, and you arrive as if you'd been inside all along.

**Where the analogy breaks down:** a guard can judge whether someone looks suspicious. A basic firewall only looks at the label on each packet. If the label fits a rule, the packet passes, whatever it contains.

## How a firewall works

A firewall compares each packet with a list of rules:

![A firewall allows port 443 and replies, and denies everything else. Web visitors reach the web server, and nobody outside reaches the database.](images/01-firewalls-and-vpns-firewall.svg)

A rule usually looks at:

- the **source** address: where is it from?
- the **destination** address and **port**: what does it want to reach?
- the **protocol**: TCP, UDP or ICMP?
- the **direction**: coming in, or going out?

The safest approach is **default deny**: block everything, then allow only what you need. If you forget a rule, something stops working and you notice. With the opposite approach, a forgotten rule leaves a hole that you **don't** notice.

### Letting replies back in

When you open a website, its reply comes from outside. Why isn't it blocked?

Because modern firewalls are **stateful**: they remember the connections that you started.

```mermaid
flowchart TD
    A["A packet arrives<br/>from outside"] --> B{"Is it part of a<br/>connection that<br/>I remember?"}
    B -->|"Yes"| C["Let it in"]
    B -->|"No"| D{"Does a rule<br/>allow it?"}
    D -->|"Yes"| E["Let it in, and<br/>remember the<br/>connection"]
    D -->|"No"| F["Block it"]
```

An older kind, called **stateless**, looks at each packet alone. With those, you have to write rules for the replies as well.

### Drop or reject?

A firewall can block in two ways, and you already know [how each one looks](../04-transport/03-tcp-handshake.md#when-the-handshake-fails):

| Way | What the sender sees |
|---|---|
| **Drop:** say nothing | "Connection timed out", after a long wait |
| **Reject:** send a refusal | An error straight away, such as "Connection refused" |

### Where firewalls live

| Kind | Protects |
|---|---|
| **On your computer** | That one device, even on an untrusted network |
| **In your router** | Everything in your home |
| **At the edge of a company** | The whole network |
| **Web application firewall** (WAF) | A website. It reads the HTTP requests and looks for signs of attack |

Using more than one is a good idea. If one fails, the next may still stop an attacker. This is called **defence in depth**.

## A worked example: reading a rule table

Here are the incoming rules for a small web server. They're checked **from top to bottom, and the first match wins**:

| # | Source | Port | Action |
|---|---|---|---|
| 1 | Anywhere (`0.0.0.0/0`) | TCP 443 | Allow |
| 2 | `198.51.100.0/24` (the office) | TCP 22 | Allow |
| 3 | Anywhere | Anything | Deny |

What happens to each of these?

| Packet | Matches rule | Result |
|---|---|---|
| From `203.0.113.9` to port 443 | 1 | **Allowed:** a normal visitor |
| From `198.51.100.20` to port 22 | 2 | **Allowed:** somebody in the office |
| From `203.0.113.9` to port 22 | 3 | **Denied:** not from the office |
| From `198.51.100.20` to port 5432 | 3 | **Denied:** not even the office can reach the database directly |

**The order matters.** If rule 3 were at the top, it would match everything, and nobody could get in at all.

Not every firewall works like this. Some look at all the rules together, so check how yours does it.

## How a VPN works

A **VPN** (virtual private network) creates an encrypted **tunnel** between your device and a VPN server. Your packets are placed whole inside other packets:

![A laptop sends an encrypted tunnel to a VPN server, which contacts the website. The original packet, with its own IP header, is encrypted inside another packet.](images/01-firewalls-and-vpns-tunnel.svg)

This is [encapsulation](../01-foundations/03-layers-and-encapsulation.md) again, with one extra trip around. The outer packet goes to the VPN server. The server unwraps it, and sends the inner one on to its destination.

There are two main uses at work, and one at home:

| Use | What it connects |
|---|---|
| **Remote access** | One person's device to a company network |
| **Site to site** | Two whole networks, such as two offices |
| **Commercial VPN** | Your device to a VPN company's server, and from there to the internet |

Common VPN protocols are **WireGuard**, **IPsec** and **OpenVPN**.

### What a commercial VPN does and doesn't do

| It does | It doesn't |
|---|---|
| Hide the sites you visit from your ISP and the local Wi-Fi | Hide them from the **VPN company**, which now sees what your ISP used to see |
| Show websites the VPN's address instead of yours | Stop sites from recognising you by your account or cookies |
| Protect apps that don't encrypt their traffic, as far as the VPN server | Protect you from scam websites or harmful downloads |

You aren't removing the need to trust someone. You're **choosing** who to trust.

### The cost of wrapping

Every tunnelled packet carries extra headers. For WireGuard over IPv4, that's 20 (IP) + 8 (UDP) + 32 (WireGuard) = **60 bytes**. If the network carries at most 1500 bytes, only 1500 − 60 = **1440** are left for the packet inside. If this is set up wrongly, small messages work but large ones get stuck, which can be very confusing.

A VPN also adds distance. If you're in Mumbai, your VPN server is in New York and the website is in Mumbai, every request crosses the world twice.

## Try it yourself

### 1. Is your firewall on?

```bash
# macOS
/usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate

# Linux (Ubuntu and similar)
sudo ufw status verbose
```

On Windows, run `Get-NetFirewallProfile | Select-Object Name, Enabled` in PowerShell. If it's off, consider turning it on, especially on a laptop that you use on other people's networks.

### 2. See the difference between allowed and dropped

```bash
# Allowed: a web server should answer
curl -4 -sI --connect-timeout 5 https://example.com

# Dropped: nothing answers on port 81
curl -4 -sS --connect-timeout 5 http://example.com:81
```

The first returns headers quickly. The second waits for 5 seconds, then gives up.

### 3. Look at what a VPN changes

If you have a VPN, run each of these with it off, then on:

```bash
curl -4 https://icanhazip.com
```

```bash
# macOS
netstat -rn -f inet

# Linux
ip route
```

On Windows, use `route print -4`. Your public address may change, and new routes usually appear, sending some or all of your traffic to a new interface with a name such as `utun4`, `tun0` or `wg0`. If your public address **doesn't** change, your VPN is probably using **split tunnelling**, explained below.

### 4. Write your own rules

You run a small server. Everyone should see its website (port 443). Only you, at `203.0.113.25`, may use SSH (port 22). Write the rule table.

<details>
<summary>Show answer</summary>

<br/>

| # | Source | Port | Action |
|---|---|---|---|
| 1 | `0.0.0.0/0` | TCP 443 | Allow |
| 2 | `203.0.113.25/32` | TCP 22 | Allow |
| 3 | Anywhere | Anything | Deny |

`/32` means exactly one address. If you also have IPv6, remember that it needs its own rules.

</details>

## Common misconceptions

**"A firewall stops viruses."**
A basic one looks at addresses and ports. If you download something harmful through an allowed connection, it won't notice.

**"I'm behind NAT, so I don't need a firewall."**
NAT blocks unexpected connections as a side effect, but it's no help against other devices on your own network, or on public Wi-Fi.

**"A VPN makes me anonymous."**
The VPN company knows your address, and websites still recognise you when you sign in.

**"A VPN is essential on public Wi-Fi."**
HTTPS already protects most of what you do. A VPN adds a layer, by also hiding which sites you visit and covering apps that don't encrypt.

## Going deeper (optional)

<details>
<summary><b>What is split tunnelling?</b></summary>

<br/>

With a **full tunnel**, all your traffic goes through the VPN. With a **split tunnel**, only some of it does, such as company addresses, and everything else goes straight to the internet.

Split tunnelling is faster and doesn't send your video streaming through the office. The disadvantage is that the company's security tools don't see the rest of your traffic. It works through [routing](../03-internet-layer/03-routing.md): more specific routes point to the tunnel, and the default route stays as it was.

</details>

<details>
<summary><b>What is zero trust?</b></summary>

<br/>

The traditional idea is that everything inside the company network is trusted, and everything outside isn't. The trouble is that an attacker who gets in, perhaps through one infected laptop, can then move around freely.

**Zero trust** means that being on the network proves nothing. Every request to every application is checked: who is this, is their device healthy, and should they have access to this? Some companies use it in place of a traditional VPN.

</details>

<details>
<summary><b>Should outgoing traffic be filtered too?</b></summary>

<br/>

Homes rarely do it, but it's valuable for servers. Harmful software usually needs to contact its owner for instructions, or to send out stolen data. If a database server is only allowed to talk to a few known addresses, that becomes much harder.

This is called **egress filtering**.

</details>

## Key terms

| Term | Meaning |
|---|---|
| **Firewall** | Allows or blocks traffic according to rules |
| **Default deny** | Block everything that isn't specifically allowed |
| **Stateful** | Remembers connections, so replies are let back in |
| **WAF** | A firewall that understands web requests |
| **Defence in depth** | Using several layers of protection |
| **VPN** | An encrypted tunnel across an untrusted network |
| **Tunnel** | Carrying whole packets inside other packets |
| **Split tunnelling** | Sending only some traffic through the VPN |

## Summary

- A firewall checks packets against **rules**, based on addresses, ports, protocol and direction.
- **Default deny** is the safest starting point.
- **Stateful** firewalls let replies in, because they remember who you contacted.
- A **VPN** wraps and encrypts your packets as far as the VPN server.
- A VPN moves trust from your ISP to the VPN provider. It doesn't make you anonymous.

## Quiz

**1. Why is default deny safer than blocking a list of known bad things?**

<details>
<summary>Show answer</summary>

<br/>

You can never list everything bad. With default deny, anything you **didn't think of** is blocked.

</details>

**2. You didn't create a rule for replies from websites, but browsing works. Why?**

<details>
<summary>Show answer</summary>

<br/>

The firewall is **stateful**. It remembers that you opened the connection, so it lets the replies in.

</details>

**3. Connecting to a server on port 5432 times out, but port 443 on the same server works. What's a likely reason?**

<details>
<summary>Show answer</summary>

<br/>

A **firewall is dropping** traffic to port 5432. The server is clearly up, and a closed port without a firewall would normally be refused straight away.

</details>

**4. With a commercial VPN on, who can still see which websites you connect to?**

<details>
<summary>Show answer</summary>

<br/>

The **VPN company**, and of course the websites themselves.

</details>

---

**Previous:** [WebSockets, SSH and email](../05-application/05-websockets-ssh-and-email.md) · [Contents](../README.md#contents) · **Next:** [Proxies, load balancers and CDNs](02-proxies-load-balancers-and-cdns.md)

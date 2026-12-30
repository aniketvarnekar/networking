# NAT

[Home](../README.md) › [Part 3: Internet layer](README.md) › Chapter 5

**In this chapter you'll learn:**

- how all the devices in a home can share one public address
- how your router knows which device a reply is for
- why connections from outside don't get in by default
- what port forwarding does

**Helpful to know first:** private and public addresses, from [IPv4 addresses](01-ipv4-addresses.md). It also helps to know that a **port** number identifies a program or conversation on a computer. Part 4 explains ports properly.

## The problem

There are about 4.3 billion IPv4 addresses, and many more devices than that. Your home might have 15 devices, but your ISP gives you **one** public address, if that.

Inside your home, each device has a private address such as `192.168.1.20`. But the internet doesn't deliver to private addresses. If your laptop sent a packet with that as the sender, no reply could ever find its way back.

**NAT** (network address translation) solves this. Your router rewrites the addresses in packets as they pass through.

## An everyday analogy

Think of an office with one public phone number and many internal extensions.

When someone calls out, the person who answers sees only the main number. The operator keeps a note: "the call on line 1 belongs to extension 20". When the other side speaks on line 1, the operator knows where to connect it.

If a stranger calls the main number without being expected, the operator has no note about them and doesn't know who should get the call.

**Where the analogy breaks down:** an operator could ask the stranger who they're looking for. A router can't. With no matching note, it normally just drops the packet.

## How it works

The trick is to use **port numbers** as the notes. Every connection has a port at each end. The router gives each outgoing conversation its own outside port, and writes it in a **translation table**:

![A laptop and a phone share the public address 198.51.100.7. The router's table maps each inside address and port to a different outside port.](images/05-nat-translation-table.svg)

Both devices happen to be using port 52814, but that's no problem. The router gives them different outside ports, 40001 and 40002, so it can always tell them apart.

Follow one request and its reply:

```mermaid
sequenceDiagram
    participant L as Laptop<br/>192.168.1.20
    participant R as Router<br/>198.51.100.7
    participant S as Web server<br/>203.0.113.80
    L->>R: From 192.168.1.20 port 52814
    Note over R: Change the sender,<br/>note it in the table
    R->>S: From 198.51.100.7 port 40001
    S->>R: To 198.51.100.7 port 40001
    Note over R: Look up 40001,<br/>change it back
    R->>L: To 192.168.1.20 port 52814
```

The laptop doesn't know this is happening. Neither does the server, which thinks it's talking to `198.51.100.7`.

Strictly speaking, this is called **PAT** (port address translation) or **NAT overload**, because it changes ports as well as addresses. In everyday use, everyone just says NAT.

## A worked example: what changes on the way?

This is the packet from the laptop to the web server, before and after the router:

| Field | Before (inside) | After (outside) | Changed? |
|---|---|---|---|
| Source address | `192.168.1.20` | `198.51.100.7` | **Yes** |
| Source port | 52814 | 40001 | **Yes** |
| Destination address | `203.0.113.80` | `203.0.113.80` | No |
| Destination port | 443 | 443 | No |

And the reply:

| Field | Before (outside) | After (inside) | Changed? |
|---|---|---|---|
| Source address | `203.0.113.80` | `203.0.113.80` | No |
| Source port | 443 | 443 | No |
| Destination address | `198.51.100.7` | `192.168.1.20` | **Yes** |
| Destination port | 40001 | 52814 | **Yes** |

NAT always changes **your** side of the conversation, never the server's.

**How many connections can share one address?** A port is a 16-bit number, so there are 65,536 of them. A home rarely comes close to using them all. An ISP sharing one address between hundreds of customers does have to be careful.

## What about connections from outside?

Suppose a stranger on the internet sends a packet to `198.51.100.7`, port 5000. The router looks in its table, finds nothing, and drops it.

So devices behind NAT aren't reachable from outside unless they start the conversation. That's a useful side effect, but a problem if you **want** to be reachable, perhaps to run a game server at home.

### Port forwarding

With **port forwarding**, you add a permanent note to the router yourself:

> Anything arriving on outside port 25565 goes to `192.168.1.50`, port 25565.

> [!WARNING]
> Port forwarding opens a device to the entire internet, and automated scanners will find it. Only forward ports you need, keep the software up to date, and remove the rule when you've finished. Never forward to a device that still has its default password.

## Try it yourself

### 1. Compare your two addresses

Find your private address with `ifconfig` (macOS), `ip -4 addr` (Linux) or `ipconfig` (Windows). Then find your public one:

```bash
curl -4 https://icanhazip.com
```

If they're different, NAT is happening somewhere in between. Try the second command on two devices on the same Wi-Fi. You'll probably get the same public address on both. A VPN on either one will change its result.

### 2. Check whether your ISP also uses NAT

Sign in to your router's settings and find its **WAN** or **internet** address. Compare it with your public address from step 1, with any VPN turned off:

| Result | Meaning |
|---|---|
| They're the same | Your router has a real public address |
| They're different, and the router's is in `100.64.0.0` to `100.127.255.255`, or another private range | Your ISP is doing NAT too. This is called **CGNAT** |

With CGNAT, port forwarding on your own router isn't enough to make a device reachable, because the ISP's NAT still blocks the way.

### 3. Fill in the table

Two devices, `192.168.1.30` and `192.168.1.31`, both open a connection to `203.0.113.80` port 443, and both use source port 60000. The router's public address is `198.51.100.7`. Write down a translation table that would work.

<details>
<summary>Show answer</summary>

<br/>

| Inside | Outside | Talking to |
|---|---|---|
| `192.168.1.30:60000` | `198.51.100.7:60000` | `203.0.113.80:443` |
| `192.168.1.31:60000` | `198.51.100.7:60001` | `203.0.113.80:443` |

Any outside ports will do, as long as they're **different** from each other. Many routers keep the original port if it's free.

</details>

## Common misconceptions

**"NAT is a firewall."**
It blocks unexpected connections as a side effect, but it wasn't designed for security. It does nothing about harmful traffic that you invite in, such as a bad download. Most home routers have a real firewall as well.

**"NAT hides who I am."**
Websites see your public address, and your ISP knows it's yours. Websites also have other ways to recognise you, such as cookies.

**"Each device has its own public address."**
At home, they normally all share one, at least for IPv4.

**"NAT is part of how the internet was designed."**
It was added in the 1990s to make addresses last longer. IPv6 has enough addresses not to need it.

## Going deeper (optional)

<details>
<summary><b>How do video calls work between two people behind NAT?</b></summary>

<br/>

Neither side can call the other directly, because both routers drop unexpected packets. So both apps first contact a server on the internet, which tells each one its public address and port as seen from outside.

Then both sides send to each other at about the same time. Each outgoing packet creates an entry in its own router's table, so the other side's packets now look like expected replies. It's called **hole punching**. If it fails, the call goes through a **relay server** instead.

You may see the names **STUN** (finding your outside address) and **TURN** (the relay).

</details>

<details>
<summary><b>How long does a table entry last?</b></summary>

<br/>

Until the connection closes, or until nothing has passed for a while. For TCP that's often minutes to hours, but for UDP it can be as short as 30 seconds.

That's why apps that wait for messages send a tiny "keep-alive" now and then. Without it, the router would forget them and incoming messages would be dropped.

</details>

<details>
<summary><b>Are there other kinds of NAT?</b></summary>

<br/>

- **Source NAT** changes the sender, as in this chapter.
- **Destination NAT** changes the receiver. Port forwarding is one example, and some load balancers use it.
- **Static NAT** permanently pairs one private address with one public address. Cloud providers often do this for virtual servers.

</details>

## Key terms

| Term | Meaning |
|---|---|
| **NAT** | Rewriting addresses in packets as they pass through a router |
| **PAT** | NAT that also changes ports, so many devices can share one address |
| **Translation table** | The router's notes on which outside port belongs to which device |
| **Port forwarding** | A permanent rule that lets outside connections in |
| **CGNAT** | NAT done by the ISP, sharing one address between customers |
| **Hole punching** | A way for two devices behind NAT to connect directly |

## Summary

- NAT lets many devices with **private** addresses share one **public** address.
- The router tells conversations apart by giving each one its own **outside port**.
- On the way out it changes the **source**. On the way back it changes the **destination**.
- Unexpected connections from outside are dropped, unless you set up **port forwarding**.
- NAT is not a replacement for a **firewall**.

## Quiz

**1. Three phones in one home visit the same website. How many different IPv4 addresses does the website see?**

<details>
<summary>Show answer</summary>

<br/>

**One:** the router's public address. The connections differ only in their port numbers.

</details>

**2. How does the router know which device a reply is for?**

<details>
<summary>Show answer</summary>

<br/>

It looks up the reply's **destination port** in its translation table.

</details>

**3. You run a web server on your laptop at home. A friend in another city can't open it at your public address. Why?**

<details>
<summary>Show answer</summary>

<br/>

Your router has **no table entry** for their connection, so it drops it. You'd need port forwarding, and that won't be enough if your ISP uses CGNAT.

</details>

**4. On the way out, which address does NAT change: the source or the destination?**

<details>
<summary>Show answer</summary>

<br/>

The **source**. The destination has to stay the same, or the packet would go to the wrong place.

</details>

---

**Previous:** [DHCP](04-dhcp.md) · [Contents](../README.md#contents) · **Next:** [IPv6](06-ipv6.md)

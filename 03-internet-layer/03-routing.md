# Routing

[Home](../README.md) › [Part 3: Internet layer](README.md) › Chapter 3

**In this chapter you'll learn:**

- how a router decides where to send a packet
- how to read a routing table
- how `ping` and `traceroute` work
- how the separate networks of the internet find each other

**Helpful to know first:** what `/24` means, from [Subnetting and CIDR](02-subnetting-and-cidr.md), and what a hop is, from [Networks and packets](../01-foundations/02-networks-and-packets.md).

## The problem

You send a packet to a server on another continent. There may be a dozen or more routers in between, owned by several different companies. Nobody has a complete map, and links fail every day.

How does each packet still find its way?

## An everyday analogy

Imagine driving across a country with no map, using only road signs. At each junction, you look for your destination:

- if there's a sign for your exact **town**, follow it
- if not, follow the sign for its **region**
- if there's nothing useful, follow the sign that says **"all other directions"**

You never need the whole route. You only need the best next turn, and the next junction will have signs of its own.

**Where the analogy breaks down:** road signs are fixed. Routers update their "signs" by themselves when links fail or better paths appear, sometimes within seconds.

## The routing table

Every router, and every computer, has a **routing table**: a list of networks and where to send packets for each one. Here's a simple example:

| Destination | Send it to | Meaning |
|---|---|---|
| `192.168.1.0/24` | Directly connected | My own network: deliver it myself |
| `10.0.0.0/8` | `192.168.1.2` | The company network |
| `10.5.0.0/16` | `192.168.1.3` | One particular branch office |
| `0.0.0.0/0` | `192.168.1.1` | Everything else |

The address in the second column is the **next hop**: the next router on the way.

The last row is the **default route**. `0.0.0.0/0` matches every address, so it's used when nothing better does. The router it points to is your **default gateway**. Most home computers need little more than this one route.

### The most specific route wins

An address can match several rows. The rule is called **longest prefix match**: choose the row with the **biggest slash number**, because it describes the smallest and most precise group.

It's the same as preferring the sign for your town over the sign for its region.

## A worked example: looking up a route

Using the table above, where does each packet go?

| Destination | Which rows match? | Most specific | Sent to |
|---|---|---|---|
| `192.168.1.30` | `/24` and `/0` | `/24` | Delivered directly |
| `10.9.1.1` | `/8` and `/0` | `/8` | `192.168.1.2` |
| `10.5.20.1` | `/16`, `/8` and `/0` | `/16` | `192.168.1.3` |
| `203.0.113.80` | Only `/0` | `/0` | `192.168.1.1` |

If there's no match at all, not even a default route, the packet is dropped and you see an error such as "No route to host" or "Network is unreachable".

## What a router does with each packet

```mermaid
flowchart TD
    A["A packet arrives"] --> B["Take 1 away<br/>from its TTL"]
    B --> C{"Is the TTL<br/>now 0?"}
    C -->|"Yes"| D["Drop it, and tell<br/>the sender"]
    C -->|"No"| E{"Is there a<br/>matching route?"}
    E -->|"No"| D
    E -->|"Yes"| F["Choose the most<br/>specific one"]
    F --> G["Put it in a new<br/>frame and send it<br/>to the next hop"]
```

### Time to live

If two routers each believe the other is the best next hop, a packet could bounce between them for ever. **Time to live** (TTL) prevents this. Despite its name, it counts **routers**, not seconds.

![A packet leaves a laptop with a TTL of 64. Three routers each subtract one, so it arrives with 61.](images/03-routing-ttl.svg)

Most systems start at 64 or 128. As few paths are longer than about 30 hops, normal traffic never gets close to 0.

## ICMP: how the network reports problems

When a router drops a packet, it can send a short message back to explain why. These messages use **ICMP** (Internet Control Message Protocol):

| Message | Meaning | Used by |
|---|---|---|
| **Echo request** and **echo reply** | "Are you there?" and "Yes" | `ping` |
| **Destination unreachable** | "I can't deliver this" | Error messages |
| **Time exceeded** | "The TTL reached 0 here" | `traceroute` |

ICMP carries messages about the network, not your data. It has no port numbers.

### How traceroute works

`traceroute` uses TTL in a clever way. It sends packets that are **meant** to fail, each one getting a little further:

```mermaid
sequenceDiagram
    participant L as Laptop
    participant R1 as Router 1
    participant R2 as Router 2
    participant S as Server
    L->>R1: TTL 1
    R1->>L: Time exceeded
    Note over L: Hop 1 is Router 1
    L->>R2: TTL 2
    R2->>L: Time exceeded
    Note over L: Hop 2 is Router 2
    L->>S: TTL 3
    S->>L: You've reached me
```

Each router that drops a packet reveals its own address. Put them together, and you have the path.

## How do routers learn their routes?

There are three ways:

| Way | How it works | Where it's used |
|---|---|---|
| **Connected** | The router knows about networks it's plugged into | Everywhere |
| **Static** | A person types in the route | Small or simple networks |
| **Dynamic** | Routers tell each other what they can reach | Companies and ISPs |

Dynamic routing has two levels:

- **Inside one organisation**, protocols such as **OSPF** look for the fastest path.
- **Between organisations**, the whole internet uses **BGP**.

### BGP: joining the internet together

The internet is made of tens of thousands of networks, each run by its own organisation: ISPs, universities, cloud providers. Each is called an **autonomous system** (AS) and has its own number.

![Six networks with AS numbers. The path in use goes from your ISP through networks A and C to the website. Another path goes through B and D.](images/03-routing-autonomous-systems.svg)

With **BGP** (Border Gateway Protocol), neighbouring networks tell each other which addresses they can reach, and through whom:

> "I can reach `203.0.113.0/24`, by way of AS 64503 and AS 64505."

Each network passes this on to its neighbours, adding its own number to the path. If a link breaks, the news spreads and other paths are chosen.

BGP doesn't simply pick the fastest path. **Business agreements** matter too, such as which neighbours are cheaper to use. That's why your traffic sometimes takes a surprising route.

## Try it yourself

### 1. Read your own routing table

```bash
# macOS
netstat -rn -f inet

# Linux
ip route

# Windows
route print -4
```

Find the **default** route (Windows shows it as `0.0.0.0`). Its gateway is your router. If you use a VPN, you'll probably see extra routes.

### 2. Ask which route an address would use

```bash
# macOS
route -n get 1.1.1.1

# Linux
ip route get 1.1.1.1
```

In PowerShell on Windows, use `Find-NetRoute -RemoteIPAddress 1.1.1.1`. Try it with an address on your own network too, and compare.

### 3. Trace a path

```bash
# macOS and Linux
traceroute 1.1.1.1

# Windows
tracert 1.1.1.1
```

Look for the first hop (your router), jumps in time between two hops (perhaps a long distance), and `*` where a router didn't answer.

### 4. Make a packet run out of TTL

Send a ping with a TTL of just 1:

```bash
# macOS
ping -c 1 -m 1 1.1.1.1

# Linux
ping -c 1 -t 1 1.1.1.1

# Windows
ping -n 1 -i 1 1.1.1.1
```

Instead of a reply from `1.1.1.1`, you should see "Time to live exceeded", or similar words, from your own router. You've just done the first step of `traceroute` by hand.

Now ping normally and look at the `ttl` in the reply. A value of 59 probably started at 64, so the reply passed through about 5 routers.

## Common misconceptions

**"The sender chooses the whole route."**
Each router makes its own decision, one hop at a time.

**"Replies come back the same way."**
Often they don't. Each direction is routed separately, and the two paths can be quite different.

**"A `*` in traceroute means that router is broken."**
It only means it didn't answer. If later hops respond, it's passing traffic perfectly well.

**"BGP finds the fastest route."**
It weighs up the number of networks in the path and business rules. It doesn't measure speed.

## Going deeper (optional)

<details>
<summary><b>Can a BGP mistake break the internet?</b></summary>

<br/>

It can break large parts of it. In October 2021, a mistake during maintenance made Facebook's network stop announcing the routes to its DNS servers. As far as the rest of the internet knew, there was no path to them. Facebook, Instagram and WhatsApp disappeared for about six hours.

A network can also announce addresses that aren't its own, by accident or on purpose, and attract other people's traffic. That's called a **route leak** or a **BGP hijack**. BGP was designed around trust. A system called **RPKI** now helps networks check who is allowed to announce which addresses.

</details>

<details>
<summary><b>Does a router really search the table for every packet?</b></summary>

<br/>

Yes, and very quickly. Big internet routers hold around a million routes and handle hundreds of millions of packets a second or more. They use special hardware that finds the longest match in a tiny fraction of a microsecond.

Working out the routes (the **control plane**) is separate from moving the packets (the **data plane**), so a busy router can keep forwarding while it updates its table.

</details>

<details>
<summary><b>What if there are two equally good routes?</b></summary>

<br/>

The router can use both, which is called **ECMP** (equal-cost multi-path). It normally keeps each conversation on a single path, because packets that take different paths may arrive out of order and slow TCP down.

This is one reason why `traceroute` sometimes shows two different routers for the same hop.

</details>

## Key terms

| Term | Meaning |
|---|---|
| **Routing table** | A list of networks and where to send packets for each |
| **Next hop** | The next router on the way |
| **Default route** | `0.0.0.0/0`: used when nothing else matches |
| **Default gateway** | The router that the default route points to |
| **Longest prefix match** | The most specific matching route wins |
| **TTL** | A counter that drops by 1 at each router |
| **ICMP** | Messages about problems, also used by `ping` |
| **Autonomous system** | A network run by one organisation, with its own number |
| **BGP** | How the internet's networks tell each other what they can reach |

## Summary

- Each router chooses only the **next hop**. Nobody plans the entire route.
- The **most specific** match in the routing table wins, and the **default route** catches everything else.
- **TTL** drops by 1 at each router, which stops packets from circling for ever.
- `ping` and `traceroute` rely on **ICMP** messages.
- **BGP** connects the separate networks that make up the internet.

## Quiz

**1. A table has routes for `10.0.0.0/8` and `10.1.0.0/16`. Which is used for `10.1.2.3`?**

<details>
<summary>Show answer</summary>

<br/>

**`10.1.0.0/16`.** Both match, but `/16` is more specific.

</details>

**2. A packet starts with a TTL of 64 and passes through 10 routers. What is the TTL when it arrives?**

<details>
<summary>Show answer</summary>

<br/>

**54.** Each router takes away 1.

</details>

**3. Your computer has no default route. What still works, and what doesn't?**

<details>
<summary>Show answer</summary>

<br/>

You can still reach devices on your **own network**, and any network with its own route. You **can't reach the internet**, because no route matches those addresses.

</details>

**4. In a traceroute, hop 4 shows `*`, but hops 5 and 6 reply. Is hop 4 broken?**

<details>
<summary>Show answer</summary>

<br/>

**No.** Packets are clearly getting through it to hops 5 and 6. It just doesn't send ICMP replies, or limits them.

</details>

---

**Previous:** [Subnetting and CIDR](02-subnetting-and-cidr.md) · [Contents](../README.md#contents) · **Next:** [DHCP](04-dhcp.md)

# DNS

[Home](../README.md) › [Part 5: Application](README.md) › Chapter 1

**In this chapter you'll learn:**

- how a name such as `www.example.com` becomes an IP address
- who is responsible for each part of a name
- why DNS changes don't take effect everywhere at once
- how to ask DNS questions yourself

**Helpful to know first:** what IP addresses are, from [IPv4 addresses](../03-internet-layer/01-ipv4-addresses.md), and why small questions use [UDP](../04-transport/02-udp.md).

## The problem

Computers find each other by IP address, but nobody wants to remember `203.0.113.80`. Addresses also change: a website may move to another server, while its name should stay the same.

We need a kind of phone book. But there are hundreds of millions of domain names, and they change all the time. One central list couldn't keep up, and if it broke, so would everything else.

**DNS** (Domain Name System) is a phone book split across the world, where each organisation looks after its **own** entries.

## An everyday analogy

You want to reach Priya, who works in the sales team of a large company:

1. You ask the **main reception**: "Where can I find Priya in Sales?" They say, "I don't know her, but Sales is in Building 4."
2. You ask at **Building 4**: "She's on the third floor. Ask there."
3. You ask on the **third floor**: "Yes, her extension is 5521."

Nobody had the full answer except the last person. The others only knew **who to ask next**.

**Where the analogy breaks down:** you'd have to walk around yourself. With DNS, a helper called a **resolver** does all the asking, and remembers the answers for next time.

## How names are organised

A name is read from **right to left**, from the most general part to the most specific:

![The name www.example.com followed by a dot for the root. From right to left: root, top-level domain, domain, host.](images/01-dns-name-parts.svg)

Each dot marks a step down in a tree:

![The DNS tree, with the root at the top, then org, com and in, then example.com, then www.example.com.](images/01-dns-tree.svg)

| Level | Who looks after it | What it knows |
|---|---|---|
| **Root** | 12 organisations, with well over a thousand servers worldwide | Who runs `com`, `org`, `in` and all the others |
| **Top-level domain** (TLD) | A registry, such as Verisign for `com` | Which servers are responsible for `example.com` |
| **Authoritative server** | The owner of the domain, or a company they pay | The actual answer for `www.example.com` |

## How a lookup works

Your computer doesn't walk through the tree itself. It asks a **resolver**, usually run by your ISP, your company, or a public service such as `1.1.1.1` or `8.8.8.8`. You normally get the resolver's address from [DHCP](../03-internet-layer/04-dhcp.md).

```mermaid
sequenceDiagram
    participant Y as Your<br/>computer
    participant R as Resolver
    participant O as Root
    participant T as com<br/>servers
    participant A as example.com<br/>servers
    Y->>R: www.example.com?
    R->>O: www.example.com?
    O->>R: Ask the com servers
    R->>T: www.example.com?
    T->>R: Ask the example.com servers
    R->>A: www.example.com?
    A->>R: 203.0.113.80
    R->>Y: 203.0.113.80
    Note over R: Remember it<br/>for next time
```

This sounds slow, but the complete journey is rare. The resolver nearly always remembers who runs `com`, and often has the final answer too, because somebody else asked recently.

### Caching

Answers are saved in several places: your browser, your operating system and the resolver. Each answer comes with a **TTL** (time to live), which says how many **seconds** it may be kept.

> [!NOTE]
> This isn't the same TTL as in an IP packet. That one counts [routers](../03-internet-layer/03-routing.md#time-to-live), and this one counts seconds.

## Types of record

DNS holds more than addresses. Each entry is a **record**, and each type has its own job:

| Type | What it holds | Example |
|---|---|---|
| **A** | An IPv4 address | `203.0.113.80` |
| **AAAA** | An IPv6 address | `2001:db8:10:1::20` |
| **CNAME** | "This is another name for..." | `www.shop.example` → `shop.example` |
| **MX** | Where to deliver email for this domain | `mail.example.com` |
| **NS** | Which servers are authoritative | `ns1.example.com` |
| **TXT** | Free text, often used to prove ownership or protect email | `v=spf1 ...` |
| **PTR** | The reverse: from an address to a name | `one.one.one.one` |

## A worked example: moving a website

Your website is at `198.51.100.10`, and its A record has a TTL of 3600 seconds (1 hour). At 12:00 you change the record to a new server, `203.0.113.80`. What do visitors see?

| Visitor | Their resolver last asked at | It keeps the old answer until | At 12:30 they reach |
|---|---|---|---|
| Asha | 11:15 | 12:15 | The **new** server |
| Ben | 11:55 | 12:55 | The **old** server |
| Chen | Never | (nothing saved) | The **new** server |

By 13:00, an hour after the change, every resolver that follows the rules will have the new address.

People call this "waiting for DNS to propagate", as if the change were being sent out. It's really the opposite: old copies are **expiring**.

**A useful trick:** if you know you're going to move, lower the TTL to 300 seconds **at least an hour before**. Then old copies last only 5 minutes after the change. Keep the old server running until they've all expired.

## Try it yourself

### 1. Ask for an address

```bash
nslookup example.com
```

This works on macOS, Linux and Windows. On macOS and Linux, `dig` shows more detail. On Linux, you may need to install it, often from a package called `dnsutils` or `bind-utils`.

```bash
dig example.com
```

The important part is the answer section:

```text
;; ANSWER SECTION:
example.com.    300    IN    A    203.0.113.80

;; Query time: 12 msec
```

`300` is the TTL. `IN` means "internet". There may be more than one answer.

### 2. Watch a cached answer grow old

Run the same command several times, a few seconds apart:

```bash
dig +noall +answer example.com
```

If your resolver has saved the answer, the TTL counts down, for example 300, then 298, then 296. When it reaches 0, the resolver asks again and it starts from the top. Large resolvers have many servers with their own copies, so the number may jump around.

### 3. Look at other record types

```bash
dig +short MX gmail.com
dig +short NS gmail.com
dig +short -x 1.1.1.1
```

The number before each mail server is its priority, and the lowest is tried first. The last command is a reverse lookup, from an address to a name. On Windows, use `nslookup -type=MX gmail.com`.

### 4. Ask for something that doesn't exist

```bash
nslookup nothing-here.invalid
```

You should see **`NXDOMAIN`**, which means "no such domain". Names ending in `.invalid` are guaranteed never to exist.

### 5. Follow the tree yourself

```bash
dig +trace example.com
```

This starts at the root and shows each step down. Some networks and VPNs block it, so don't worry if it stops after the first few lines.

## When it goes wrong

| What you see | What it probably means |
|---|---|
| "Server not found", or `NXDOMAIN` | The name is misspelled, or doesn't exist |
| Every website fails, but `ping 1.1.1.1` works | Your **resolver** isn't answering. Try another, such as `1.1.1.1` |
| A site works for others, but not for you | You may have an old answer saved |
| `SERVFAIL` | The resolver tried, but couldn't get a valid answer |

"It's always DNS" is an old joke among network engineers, because so many problems turn out to start there.

## Common misconceptions

**"My ISP's DNS server knows every address."**
It knows how to **find** them, and remembers recent ones.

**"DNS changes are pushed out to the world."**
Nothing is pushed. Old answers expire, and resolvers ask again.

**"DNS is only for websites."**
Email, apps, games and updates all use it. Almost anything with a name does.

**"Changing my DNS server makes my internet faster."**
It can speed up lookups a little. It won't make downloads faster.

## Going deeper (optional)

<details>
<summary><b>Is DNS private?</b></summary>

<br/>

Traditionally, no. Questions travel over UDP port 53 without encryption, so your ISP, or anyone on the same open Wi-Fi, can see which names you look up.

Two newer methods encrypt the questions: **DoT** (DNS over TLS) and **DoH** (DNS over HTTPS). Many browsers and phones now support them. The resolver itself still sees your questions, so you're choosing who to trust.

</details>

<details>
<summary><b>Can DNS answers be faked?</b></summary>

<br/>

Yes. If an attacker gets a false answer into a resolver's cache, everyone who uses it is sent to the wrong place. This is called **cache poisoning**.

- Resolvers use random numbers and ports in their questions, to make a fake answer hard to guess.
- **DNSSEC** lets the owner of a domain sign its records, so that changes can be detected. Many domains don't use it yet.
- **HTTPS** protects you even if DNS is fooled, because a false server can't show a valid certificate for the real name.

</details>

<details>
<summary><b>What is the hosts file?</b></summary>

<br/>

Before DNS, every computer had a text file listing names and addresses. It still exists: `/etc/hosts` on macOS and Linux, and `C:\Windows\System32\drivers\etc\hosts` on Windows.

It's normally checked before DNS, so developers use it to test a website under its real name before it goes live. That's also why `localhost` works without asking anyone.

</details>

## Key terms

| Term | Meaning |
|---|---|
| **DNS** | The system that turns names into addresses |
| **Domain name** | A name such as `example.com` |
| **Resolver** | The server that finds answers for you |
| **Authoritative server** | The server that holds the official answers for a domain |
| **Top-level domain** | The last part of a name, such as `com` or `in` |
| **Record** | One entry in DNS, such as an A or MX record |
| **TTL** | How many seconds an answer may be kept |
| **NXDOMAIN** | "This name doesn't exist" |

## Summary

- DNS turns **names into addresses**, and nobody holds the whole list.
- A **resolver** asks the root, then the TLD servers, then the authoritative servers.
- Answers are **cached** for as long as their TTL allows, so most lookups are quick.
- Changes appear as old copies **expire**. Lower the TTL before you move something.
- If every name fails but addresses still work, suspect your **resolver**.

## Quiz

**1. In `mail.example.org`, which part is the top-level domain?**

<details>
<summary>Show answer</summary>

<br/>

**`org`.** Names are read from right to left.

</details>

**2. Which record type tells other servers where to deliver a domain's email?**

<details>
<summary>Show answer</summary>

<br/>

**MX**, which stands for "mail exchange".

</details>

**3. A record has a TTL of 86,400. You change it. How long might some people see the old address?**

<details>
<summary>Show answer</summary>

<br/>

Up to **24 hours**. 86,400 seconds is one day.

</details>

**4. You can ping `1.1.1.1`, but no website opens by name. What should you check first?**

<details>
<summary>Show answer</summary>

<br/>

**DNS.** The connection to the internet works, so try `nslookup example.com`, or switch to another resolver.

</details>

---

**Previous:** [TCP reliability and flow](../04-transport/04-tcp-reliability-and-flow.md) · [Contents](../README.md#contents) · **Next:** [HTTP](02-http.md)

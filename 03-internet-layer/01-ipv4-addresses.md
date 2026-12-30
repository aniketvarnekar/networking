# IPv4 addresses

[Home](../README.md) › [Part 3: Internet layer](README.md) › Chapter 1

**In this chapter you'll learn:**

- what the four numbers in an IP address really are
- how one address contains both a network and a device
- which addresses are private, public or special
- what's inside an IP packet's header

**Helpful to know first:** what [MAC addresses](../02-local-network/01-ethernet-and-mac-addresses.md) are, and that they only work within one local network.

## The problem

MAC addresses work well in one room, but not across the world. They say **who** a device is, not **where** it is. To deliver by MAC address alone, every router would need a list of every device on Earth.

We need an address that:

1. works across **every kind** of network
2. says **where** a device is, so that routers can handle whole groups of addresses at once
3. can be **changed** when a device moves to another network

That's the job of an **IP address**. IP stands for Internet Protocol. This chapter covers version 4, **IPv4**, which is still the most familiar kind. [Chapter 6](06-ipv6.md) covers its successor, IPv6.

## An everyday analogy

Think of a phone number such as `022 5550 1234`. The first part is an area code and tells the phone network **where** to send the call. The rest picks out **one line** in that area.

An exchange in another city only needs to understand the area code. It doesn't need to know every number.

An IP address works the same way: the first part identifies a **network**, and the rest identifies a **device** on it.

**Where the analogy breaks down:** an area code has a fixed length that you can look up. In an IP address, the dividing line can be in different places, and you need one more piece of information, the **subnet mask**, to find it.

## What the numbers mean

An IPv4 address is really just **32 bits**: a row of 32 ones and zeros. As that's hard for people to read, we split it into four groups of 8 bits and write each one as an ordinary number.

![The address 192.168.1.20 in decimal and binary. The first three numbers are the network part, and the last is the host part.](images/01-ipv4-addresses-binary.svg)

Each group is called an **octet**. Eight bits can represent 256 different values, so every number is between **0 and 255**. An address like `192.168.1.300` can't exist.

### Reading a number in binary

Each position in an octet is worth twice as much as the one to its right:

| Position is worth | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
|---|---|---|---|---|---|---|---|---|
| **192** | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| **20** | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 0 |

Add up the positions that have a 1:

- 128 + 64 = **192**
- 16 + 4 = **20**

You'll need this in the [next chapter](02-subnetting-and-cidr.md), so it's worth trying a few by hand.

### Network part and host part

In the picture above, `192.168.1` is the **network part**. Every device on that network shares it. The last number, `20`, is the **host part** and must be different for each device. "Host" just means any device with an IP address.

The **subnet mask** says where the dividing line is. On most home networks, it's `255.255.255.0`, meaning "the first three numbers are the network".

## Kinds of address

Not all addresses are equal. Some work anywhere on the internet, and others have a special purpose.

### Private addresses

These three ranges are set aside for use inside homes and companies:

| Range | Often seen in |
|---|---|
| `10.0.0.0` to `10.255.255.255` | Companies and cloud networks |
| `172.16.0.0` to `172.31.255.255` | Companies, and tools such as Docker |
| `192.168.0.0` to `192.168.255.255` | Homes |

Anyone may use them without asking, so millions of homes have a device at `192.168.1.20`. They don't clash, because internet routers **don't carry traffic for private addresses**. To reach the internet, your router swaps your private address for a public one, using [NAT](05-nat.md).

### Public addresses

A **public address** can be reached from anywhere and must be unique worldwide. Regional organisations hand out blocks of them to ISPs and large companies, and your ISP lends one to you.

### Special addresses

| Address | Meaning |
|---|---|
| `127.0.0.1` | **Loopback:** "this computer". Its name is `localhost`, and anything sent here never leaves your machine. The whole `127` range works this way |
| `169.254.x.x` | **Link-local:** your device asked for an address and got no answer, so it made one up. Usually a sign of a problem |
| `255.255.255.255` | **Broadcast:** everyone on the local network |
| `0.0.0.0` | "No address yet", or "all addresses on this computer", depending on where you see it |
| `100.64.0.0` to `100.127.255.255` | Shared by ISPs that put many customers behind one public address |
| `192.0.2.x`, `198.51.100.x`, `203.0.113.x` | Reserved for **examples**, which is why these notes use them |

Here's a quick way to tell what you're looking at:

```mermaid
flowchart TD
    A["Look at the<br/>address"] --> B{"Starts<br/>with 127?"}
    B -->|"Yes"| B1["This computer"]
    B -->|"No"| C{"Starts with<br/>169.254?"}
    C -->|"Yes"| C1["Made up:<br/>check DHCP"]
    C -->|"No"| D{"In one of the<br/>three private<br/>ranges?"}
    D -->|"Yes"| D1["Private"]
    D -->|"No"| E["Probably<br/>public"]
```

## Inside the IPv4 header

Every packet starts with a header, normally 20 bytes long:

![The IPv4 header, with time to live, protocol, source address and destination address highlighted.](images/01-ipv4-addresses-header.svg)

Four fields matter most:

| Field | What it's for |
|---|---|
| **Source address** | Who sent the packet, so that replies can find their way back |
| **Destination address** | Where it's going. Every router along the way reads this |
| **Time to live** (TTL) | Limits how many routers a packet may pass through, so lost packets don't travel for ever. See [Routing](03-routing.md) |
| **Protocol** | What's inside: 6 for TCP, 17 for UDP, 1 for ICMP |

Notice what's missing: there's no sequence number and nothing that asks for a reply. IP makes a **best effort** to deliver each packet, but promises nothing. TCP adds the promises on top.

## A worked example: sorting addresses

Your computer lists these addresses. What is each one?

| Address | Reasoning | Kind |
|---|---|---|
| `127.0.0.1` | Starts with 127 | Loopback |
| `10.24.3.9` | Starts with 10 | Private |
| `172.20.0.5` | Starts with 172, and 20 is between 16 and 31 | Private |
| `172.40.0.5` | Starts with 172, but 40 is **not** between 16 and 31 | Public |
| `169.254.80.2` | Starts with 169.254 | Link-local: something went wrong |

The two `172` addresses look alike, and it's a common mistake to call them both private.

## Try it yourself

### 1. Find your private address

```bash
# macOS: look for "inet" (en0 is often Wi-Fi)
ifconfig en0

# Linux
ip -4 addr

# Windows: look for "IPv4 Address"
ipconfig
```

Which of the three private ranges is it in?

macOS shows the subnet mask in hex: `0xffffff00` is `255.255.255.0`, because `ff` is 255 and `00` is 0.

### 2. Find your public address

```bash
curl -4 https://icanhazip.com
```

This asks a website which address your request came from. On Windows, use `curl.exe` in PowerShell. It's probably different from the one in step 1. If you use a VPN, you'll see the VPN's address.

> [!TIP]
> Your public address reveals roughly where you are and who your ISP is. Leave it out of screenshots and public posts.

### 3. Talk to yourself

```bash
ping -c 2 127.0.0.1
```

On Windows, leave out `-c 2`. The replies come back very quickly, because the packets never leave your computer.

### 4. Convert by hand

Write `172` and `10` in binary, then turn `11100000` into an ordinary number.

<details>
<summary>Show answer</summary>

<br/>

- 172 = 128 + 32 + 8 + 4 = `10101100`
- 10 = 8 + 2 = `00001010`
- `11100000` = 128 + 64 + 32 = **224**

</details>

## Common misconceptions

**"My device has one permanent IP address."**
It gets a new one on each network it joins, and may get a different one on the same network later.

**"An IP address belongs to a computer."**
It belongs to a network **connection**. A laptop using a cable and Wi-Fi at once has two.

**"`192.168.1.20` identifies me on the internet."**
It only means something inside your own network. Websites see your public address.

**"Someone with my IP address knows my home address."**
It usually reveals your ISP and an approximate area, not your street. Your ISP does know which customer had it.

## Going deeper (optional)

<details>
<summary><b>How many IPv4 addresses are there, and have they run out?</b></summary>

<br/>

32 bits give 2³² = 4,294,967,296 addresses, or about 4.3 billion. That's fewer than one per person, and many are reserved.

The central pool ran out in 2011. New blocks are now hard to get, and companies buy and sell them. Two things keep the internet running: **NAT**, which lets many devices share one address, and **IPv6**, which has vastly more of them.

</details>

<details>
<summary><b>What are class A, B and C networks?</b></summary>

<br/>

In the early days, the first number of an address decided how big its network was: a class A network had room for about 16 million devices, class B for about 65,000 and class C for 254. Those jumps were far too big, and huge numbers of addresses were wasted.

This system was replaced in 1993 by **CIDR**, the subject of the next chapter. You may still hear people say "class C" when they mean a network with 254 usable addresses.

</details>

<details>
<summary><b>What happens if a packet is too big?</b></summary>

<br/>

If a packet is larger than the next link allows, a router can split it into **fragments**, which the destination puts back together. That's what the second row of the header is for.

Fragments are inefficient, and some firewalls block them. Modern systems try to avoid them by finding the largest size that fits the whole path, and sending packets of that size.

</details>

## Key terms

| Term | Meaning |
|---|---|
| **IPv4 address** | A 32-bit address, written as four numbers from 0 to 255 |
| **Octet** | One of those four numbers, made of 8 bits |
| **Network part** | The part shared by every device on the network |
| **Host part** | The part that identifies one device |
| **Subnet mask** | Says where the network part ends |
| **Private address** | For use inside a home or company only |
| **Public address** | Can be reached across the internet, and is unique |
| **Loopback** | `127.0.0.1`, meaning this computer |
| **Best effort** | Tries to deliver, but promises nothing |

## Summary

- An IPv4 address is **32 bits**, written as four numbers from 0 to 255.
- It has a **network part** and a **host part**. The subnet mask shows where one ends and the other begins.
- Addresses starting with `10`, `172.16` to `172.31`, and `192.168` are **private**.
- `127.0.0.1` is your own computer, and `169.254.x.x` usually means something went wrong.
- IP delivers packets on a **best effort** basis. TCP adds reliability.

## Quiz

**1. Which of these can't be a real IPv4 address: `10.0.0.1`, `192.168.256.4` or `8.0.0.200`?**

<details>
<summary>Show answer</summary>

<br/>

**`192.168.256.4`.** Each number must be between 0 and 255.

</details>

**2. Is `172.31.5.5` private or public?**

<details>
<summary>Show answer</summary>

<br/>

**Private.** The range goes from `172.16.0.0` to `172.31.255.255`.

</details>

**3. Your laptop has the address `169.254.12.7` and can't reach the internet. What does the address tell you?**

<details>
<summary>Show answer</summary>

<br/>

The laptop **didn't get an address from the network**, so it made one up. Check the connection and the DHCP server, which is usually your router.

</details>

**4. Two homes both have a device at `192.168.1.20`. Why isn't that a problem?**

<details>
<summary>Show answer</summary>

<br/>

The addresses are **private**, so they only need to be unique within each home.

</details>

---

**Previous:** [Wi-Fi](../02-local-network/04-wifi.md) · [Contents](../README.md#contents) · **Next:** [Subnetting and CIDR](02-subnetting-and-cidr.md)

# Ethernet and MAC addresses

[Home](../README.md) › [Part 2: Local network](README.md) › Chapter 1

**In this chapter you'll learn:**

- what Ethernet is
- how to read a MAC address
- what's inside an Ethernet frame
- how damaged data is noticed, and what happens to it

**Helpful to know first:** the four layers, and how each one wraps the data from the layer above, from [Layers and encapsulation](../01-foundations/03-layers-and-encapsulation.md). This part of the notes is about the lowest one, the **link layer**.

## The problem

A cable carries electrical signals or light. That's just a stream of 1s and 0s. If several devices share a network, how does a device know:

1. where one message **ends** and the next begins?
2. **who** the message is for, and who sent it?
3. **what kind** of data is inside?
4. whether anything was **damaged** on the way?

**Ethernet** is the set of rules that answers these questions for wired networks. It has been around since the 1970s and is used in nearly every office, data centre and home router. Wi-Fi uses different rules in the air, but the same kind of address.

## An everyday analogy

Think of a teacher handing back homework in a classroom. Each sheet has a student's name on it. The teacher calls out "This one is for Priya", and only Priya takes it.

The name on the sheet is the **MAC address**. It only needs to make sense inside that classroom. It's no help if you want to send something to a school in another city.

**Where the analogy breaks down:** two students can share a name, but MAC addresses are meant to be unique, at least within one network.

## MAC addresses

A **MAC address** (media access control address) identifies one network connection on a device. A laptop with both Wi-Fi and a cable socket has two, one for each.

![The MAC address 3c:22:fb:00:00:20. The first three bytes identify the manufacturer and the last three the device.](images/01-ethernet-and-mac-addresses-mac-parts.svg)

It's 6 bytes long and written in **hexadecimal**, or "hex". This is a way of counting that uses 16 digits instead of 10: `0` to `9`, then `a` to `f` for 10 to 15. Two hex digits can represent any single byte. For example, `3c` is 3 × 16 + 12 = **60**.

You may see the same address written in different styles:

| Style | Example |
|---|---|
| Colons (macOS, Linux) | `3c:22:fb:00:00:20` |
| Hyphens (Windows) | `3C-22-FB-00-00-20` |
| Dots (some network equipment) | `3c22.fb00.0020` |

### Three kinds of destination

| Kind | Who receives it | How to recognise it |
|---|---|---|
| **Unicast** | One device | A normal device address |
| **Broadcast** | Everyone on the local network | Always `ff:ff:ff:ff:ff:ff` |
| **Multicast** | A group of interested devices | The second digit is odd, as in `01:00:5e:...` |

### Private addresses

A MAC address that never changes makes it easy to track a phone from one place to another. Modern phones and laptops therefore often make up a random address for each Wi-Fi network.

You can spot one from its **second digit**: `2`, `6`, `a` or `e` means it was made up in software rather than assigned by a manufacturer.

## Inside an Ethernet frame

Ethernet sends data in units called **frames**. Every frame has the same layout:

![An Ethernet frame: destination address 6 bytes, source address 6 bytes, type 2 bytes, data 46 to 1500 bytes, and a check of 4 bytes.](images/01-ethernet-and-mac-addresses-frame.svg)

| Field | What it's for |
|---|---|
| **Destination** | The MAC address that should receive the frame |
| **Source** | The MAC address that sent it |
| **Type** | What's inside: `0800` for IPv4, `86dd` for IPv6, `0806` for ARP |
| **Data** | The packet being carried |
| **Check** | A number calculated from the rest of the frame, used to detect damage. Its full name is the **frame check sequence** (FCS) |

The destination comes first so that equipment can start deciding what to do with the frame as early as possible.

The data has to be between 46 and 1500 bytes. Anything shorter is filled up with zeros, called **padding**. The upper limit is the **MTU** you met in [Networks and packets](../01-foundations/02-networks-and-packets.md).

## What happens when a frame arrives?

```mermaid
flowchart TD
    A["A frame arrives"] --> B{"Does the<br/>check match?"}
    B -->|"No"| X["Drop it"]
    B -->|"Yes"| C{"Is it for me,<br/>or for everyone?"}
    C -->|"No"| X
    C -->|"Yes"| D["Remove the header<br/>and look at the type"]
    D --> E["Pass the data<br/>to IP, ARP, ..."]
```

The receiver does the same calculation as the sender. If its answer differs from the number in the check field, something was damaged on the way.

Notice what happens then: the frame is just **dropped**. Ethernet doesn't tell the sender or ask for another copy. If the data matters, a higher layer such as TCP notices the gap and sends it again. This is a good example of layers sharing out the work.

## A worked example: reading a real frame

Here are the first 14 bytes of a frame, exactly as they'd travel on the cable:

```text
ff ff ff ff ff ff 3c 22 fb 00 00 20 08 06
```

Split them using the frame layout, which starts with 6 bytes, 6 bytes and 2 bytes:

| Bytes | Field | Meaning |
|---|---|---|
| `ff ff ff ff ff ff` | Destination | Broadcast: everyone on the network |
| `3c 22 fb 00 00 20` | Source | The device that sent it |
| `08 06` | Type | ARP |

So a device is asking everyone on its network a question, using a protocol called **ARP**. [Chapter 3](03-arp.md) explains what it's asking.

**How big is the whole frame?** An ARP message is only 28 bytes, but the minimum is 46:

> 14 (header) + 28 (ARP) + 18 (padding) + 4 (check) = **64 bytes**

That's the smallest size allowed for an Ethernet frame.

## Try it yourself

### 1. Find your MAC addresses

```bash
# macOS: look for "ether" under each interface
ifconfig

# Linux: look for "link/ether"
ip link

# Windows: look for "Physical Address"
ipconfig /all
```

You'll probably see more interfaces than you expect. Some are virtual, created by software such as a VPN.

### 2. Is your Wi-Fi address private?

Look at the second digit of your Wi-Fi interface's address. If it's `2`, `6`, `a` or `e`, your device is using a private address on this network. Compare it with what your phone shows in its Wi-Fi settings.

### 3. Find out who made a device

If the address **isn't** private, search online for "MAC address lookup" and enter just the **first three bytes**. That's enough to find the manufacturer, and there's no need to share the rest.

### 4. Check the speed of a cable connection

This only works if you're connected by cable. Replace `en0` or `eth0` with your own interface name:

```bash
# macOS: look for "media"
ifconfig en0

# Linux: the answer is in Mbps
cat /sys/class/net/eth0/speed
```

On Windows, run `Get-NetAdapter` in PowerShell and look at `LinkSpeed`. A result of `1000baseT`, `1000` or `1 Gbps` means 1000 Mbps.

## Common misconceptions

**"A MAC address identifies me on the internet."**
It's only used within your local network, and is replaced at the first router. Websites normally see your IP address instead.

**"MAC addresses can't be changed."**
Software can use a different one, which is exactly how private addresses work. That's also why a MAC address is not a safe way to prove who someone is.

**"Ethernet means the cable."**
Ethernet is the set of rules. It runs over several types of copper cable and over fibre.

**"Ethernet makes sure the data arrives."**
It only checks for damage. It never sends anything again.

## Going deeper (optional)

<details>
<summary><b>Which cable do I need?</b></summary>

<br/>

Copper network cables are sold by category. These are typical maximum speeds:

| Category | Speed | Maximum length at that speed |
|---|---|---|
| Cat 5e | 1 Gbps | 100 m |
| Cat 6 | 10 Gbps | about 55 m |
| Cat 6a | 10 Gbps | 100 m |

A connection runs at the best speed that both ends and the cable can manage. One old cable can hold back an otherwise fast network.

</details>

<details>
<summary><b>Why do we need IP addresses as well as MAC addresses?</b></summary>

<br/>

MAC addresses say **who** a device is, but nothing about **where** it is. Two laptops with nearly identical addresses might be on different continents. To deliver by MAC address alone, every router would need a list of every device in the world.

IP addresses are given out by location in the network, so routers can handle them in large groups. It's the difference between a person's name and their postal address.

</details>

<details>
<summary><b>Why is there a minimum frame size?</b></summary>

<br/>

Early Ethernet devices all shared one cable. If two sent at once, their signals collided, and both had to notice and try again. A very short frame could be finished before the sender heard about the collision, so frames had to last long enough to catch it.

Modern networks use switches, where each device has its own link and collisions don't happen. The minimum size stayed so that everything remains compatible.

</details>

## Key terms

| Term | Meaning |
|---|---|
| **Ethernet** | The rules for sending data over most wired local networks |
| **MAC address** | A 6-byte address for one network connection |
| **Hexadecimal** | Counting with 16 digits, `0` to `9` and `a` to `f` |
| **Frame** | The unit of data that Ethernet sends |
| **Unicast** | Sent to one device |
| **Broadcast** | Sent to every device on the local network |
| **Padding** | Zeros added to fill a frame up to the minimum size |
| **Frame check sequence** | A number used to detect damaged frames |

## Summary

- Ethernet sends data in **frames**, each labelled with a source and a destination MAC address.
- A **MAC address** is 6 bytes long and only matters within the local network.
- `ff:ff:ff:ff:ff:ff` means **everyone** on the local network.
- Damaged frames are **dropped silently**. Higher layers have to recover.
- Many devices now use **private**, made-up addresses on Wi-Fi.

## Quiz

**1. Which of these is the broadcast address: `00:00:00:00:00:00`, `ff:ff:ff:ff:ff:ff` or `01:00:5e:00:00:fb`?**

<details>
<summary>Show answer</summary>

<br/>

**`ff:ff:ff:ff:ff:ff`.** The last one is a multicast address, for a group of devices.

</details>

**2. Your phone's Wi-Fi address starts with `da:`. What does that tell you?**

<details>
<summary>Show answer</summary>

<br/>

The second digit is `a`, so it's a **private address** made up by the phone.

</details>

**3. A frame arrives and its check doesn't match. What does Ethernet do?**

<details>
<summary>Show answer</summary>

<br/>

It **drops the frame** without telling the sender. TCP, or the application, has to notice that something is missing.

</details>

**4. What is the hex value `1f` as an ordinary number?**

<details>
<summary>Show answer</summary>

<br/>

**31:** 1 × 16 + 15.

</details>

---

**Previous:** [Layers and encapsulation](../01-foundations/03-layers-and-encapsulation.md) · [Contents](../README.md#contents) · **Next:** [Switches and VLANs](02-switches-and-vlans.md)

# Layers and encapsulation

[Home](../README.md) › [Part 1: Foundations](README.md) › Chapter 3

**In this chapter you'll learn:**

- why networking is split into layers
- the four layers used in these notes, and how they match the seven-layer OSI model
- how each layer wraps the data from the layer above
- what changes, and what stays the same, as data crosses the internet

**Helpful to know first:** what packets, switches and routers are, from [Chapter 2](02-networks-and-packets.md).

## The problem

Your browser works the same on home Wi-Fi, an office cable or a phone network. It never has to be rewritten when you switch from one to another. How?

Imagine one giant program that had to handle everything: web pages, lost data, finding a route, and radio signals. Every new kind of Wi-Fi would mean changing every app.

Networking avoids this by splitting the work into **layers**. Each layer does one job, uses the layer below it, and doesn't care how that layer does its work.

## An everyday analogy

A manager in one company writes to a manager in another:

1. The **manager** writes the letter.
2. The **assistant** adds a reference number, to keep track of it.
3. The **mail room** puts it in an envelope with the company's address.
4. The **courier** puts the envelope in a van for the next part of the trip.

At the other end, everything happens in reverse, and the second manager reads just the letter. The managers don't need to know which van was used, and the courier doesn't need to read the letter.

**Where the analogy breaks down:** in an office, different people do each job. On your computer, most of the layers are simply software running one after another, thousands of times a second.

## The layers

There are two common ways to draw the layers. You'll meet both, so it helps to see them side by side:

![OSI layers 7, 6 and 5 line up with the TCP/IP application layer. Layer 4 is transport, layer 3 is the internet layer, and layers 2 and 1 line up with the link layer.](images/03-layers-and-encapsulation-models.svg)

- The **TCP/IP model** has four layers and is closer to how the internet really works. **These notes follow it**, with one part for each layer.
- The **OSI model** has seven layers. It's mainly used for teaching and as shared vocabulary.

Here's what each of the four layers does:

| Layer | The question it answers | How it identifies things | Examples |
|---|---|---|---|
| **Application** | What do we want to say? | Names, such as `example.com` | HTTP, DNS |
| **Transport** | Which program is it for, and did it all arrive? | **Port** numbers, such as 443 | TCP, UDP |
| **Internet** | Which computer is it for, and which way is it? | **IP addresses** | IP |
| **Link** | How does it reach the next device? | **MAC addresses** | Ethernet, Wi-Fi |

A **MAC address** identifies a device's network hardware within its local network. It looks like `3c:22:fb:00:00:20`.

> [!NOTE]
> People usually use the **OSI numbers** in conversation. A "layer 3 problem" is about IP addresses or routing, and a "layer 7 load balancer" is one that understands HTTP.

## Encapsulation: wrapping the data

When you send something, it passes **down** through the layers. Each one adds its own **header**: a small label with the information that layer needs. This wrapping is called **encapsulation**.

![A 75-byte HTTP request gains a TCP header, then an IP header, then an Ethernet header at the front and a check at the end, growing from 75 to 133 bytes.](images/03-layers-and-encapsulation-wrapping.svg)

The wrapped data has a different name at each layer:

| Layer | Its unit is called | What the header adds |
|---|---|---|
| **Application** | Message | (this is the data you want to send) |
| **Transport** | Segment (TCP) or datagram (UDP) | Port numbers. TCP also adds sequence numbers |
| **Internet** | Packet | Source and destination IP addresses |
| **Link** | Frame | Source and destination MAC addresses, and a check for damaged data |

In everyday speech, people say "packet" for all of them, and that's fine.

When the data arrives, it passes **up** through the layers. Each one reads its own header, removes it, and hands the rest to the layer above. That's called **decapsulation**.

## What happens along the way?

The devices in the middle don't open every layer. They look only as far as they need to:

```mermaid
flowchart LR
    A["<b>Your laptop</b><br/>Application<br/>Transport<br/>Internet<br/>Link"] --> B["<b>Switch</b><br/>Link"]
    B --> C["<b>Router</b><br/>Internet<br/>Link"]
    C --> D["<b>More<br/>routers</b><br/>Internet<br/>Link"]
    D --> E["<b>Server</b><br/>Application<br/>Transport<br/>Internet<br/>Link"]
```

- A **switch** reads the frame's MAC address and passes it to the right device.
- A **router** removes the frame, reads the IP address to choose the next hop, then wraps the packet in a **new frame** for that hop.
- Only the **server** opens everything and reads your request.

This leads to one of the most useful ideas in networking:

| | Where does it point? | On the way |
|---|---|---|
| **Destination IP address** | The final destination | Usually stays the same |
| **Destination MAC address** | The next device only | Changes at every router |

It's like a long trip by train. Your final destination never changes, but you board a different train for each leg.

## A worked example: counting the bytes

Let's send the 75-byte request from the diagram over Ethernet, using the smallest normal headers:

| Added by | Adds | Running total |
|---|---|---|
| HTTP request | 75 bytes | 75 |
| TCP header | 20 bytes | 95 |
| IP header (IPv4) | 20 bytes | 115 |
| Ethernet header | 14 bytes | 129 |
| Ethernet check, at the end | 4 bytes | **133** |

So 58 of the 133 bytes are wrapping, which is about **44%**. That seems wasteful, but look at a full-sized packet:

- An Ethernet frame usually carries up to 1500 bytes. Take away 20 for IP and 20 for TCP, and **1460 bytes** are left for your data.
- The wrapping is still 58 bytes, now out of 1518. That's just under **4%**.

The wrapping costs the same however much you send, so large transfers are far more efficient than tiny ones.

## Try it yourself

### 1. See three layers in one line

First, find the name of the network interface you're using, such as `en0` or `eth0`:

```bash
# macOS: look for "interface"
route -n get default

# Linux: look for the name after "dev"
ip route show default
```

In one terminal window, start a capture, replacing `en0` with your own interface name:

```bash
sudo tcpdump -i en0 -n -e 'tcp port 80 and host example.com'
```

The `-e` option shows the link layer, which `tcpdump` normally hides. In a second window, run:

```bash
curl -4 http://example.com
```

Find the line containing `GET`. It should look something like this sample, which is split up here to make it easier to read:

```text
3c:22:fb:00:00:20 > a4:b1:c1:00:00:01, ethertype IPv4 (0x0800), length 129:
    192.168.1.20.52814 > 203.0.113.80.80:
    Flags [P.], seq 1:76, ack 1, win 4096, length 75: HTTP: GET / HTTP/1.1
```

| Part of the line | Layer |
|---|---|
| `3c:22:fb:00:00:20 > a4:b1:c1:00:00:01` | **Link:** MAC addresses (from you, to your router) |
| `192.168.1.20` and `203.0.113.80` | **Internet:** IP addresses |
| `.52814` and `.80`, `Flags`, `seq`, `ack` | **Transport:** ports and TCP details |
| `GET / HTTP/1.1` | **Application:** your request |

The first `length` is 129, matching our running total before the 4-byte check, which `tcpdump` doesn't normally see. Yours will probably be slightly larger, because real TCP headers often carry a few extra options. Press `Ctrl+C` to stop.

> [!NOTE]
> If you use a VPN, you may see nothing here, because your traffic is going through a different interface.

### 2. Open the layers in Wireshark

[Wireshark](https://www.wireshark.org/) is a free tool for macOS, Linux and Windows that shows the same thing visually. Start a capture, load `http://example.com`, and click a packet. The middle panel lists one line for each layer, and each one opens up to show its header.

### 3. Find your own addresses

```bash
# macOS: "ether" is the MAC address, "inet" is the IP address
ifconfig en0

# Linux: "link/ether" is the MAC address, "inet" is the IP address
ip addr

# Windows: "Physical Address" is the MAC address
ipconfig /all
```

## Common misconceptions

**"The layers are physical things."**
They're a way of organising the work. Only the very bottom is something you can touch, such as cables and radio signals.

**"The internet runs on the OSI model."**
It runs on the TCP/IP protocols. OSI is a teaching tool and a source of handy numbers.

**"Every protocol fits neatly into one layer."**
Not always. TLS, for example, sits between HTTP and TCP, and people disagree about which layer it belongs to.

**"The MAC address travels all the way to the server."**
It only gets as far as the next router, where the frame is replaced. A website doesn't see your MAC address this way.

## Going deeper (optional)

<details>
<summary><b>Do IP addresses really stay the same the whole way?</b></summary>

<br/>

The destination address usually does, but there's a big exception for the sender's. Most home routers use **NAT** (network address translation), which replaces your private address with your home's public one as the packet leaves. It then swaps it back for the replies.

NAT also changes port numbers, so a home router is really looking at the transport layer too. Part 3 has a chapter on this.

</details>

<details>
<summary><b>How do layers help you fix problems?</b></summary>

<br/>

They give you an order to check things in, starting from the bottom:

1. **Link:** is the cable in, or the Wi-Fi connected?
2. **Internet:** do you have an IP address? Can you reach your router, or `1.1.1.1`?
3. **Transport:** can you connect to the right port?
4. **Application:** does DNS work? What error does the website give?

If one layer isn't working, the ones above it won't work either, so there's no point in checking website settings when the cable is unplugged.

</details>

<details>
<summary><b>What do OSI layers 5 and 6 do?</b></summary>

<br/>

In theory, the **session** layer (5) manages the start and end of a conversation, and the **presentation** layer (6) deals with formats, compression and encryption.

In practice, applications and their libraries handle these jobs themselves, which is why TCP/IP puts them all in a single application layer.

</details>

## Key terms

| Term | Meaning |
|---|---|
| **Layer** | One level of networking, with its own job |
| **TCP/IP model** | Four layers: link, internet, transport and application |
| **OSI model** | Seven layers, used for teaching and as vocabulary |
| **Header** | Information that a layer adds to the front of the data |
| **Encapsulation** | Wrapping data in a header at each layer on the way down |
| **Decapsulation** | Removing the headers on the way up |
| **Segment** | The transport layer's unit, when using TCP |
| **Packet** | The internet layer's unit |
| **Frame** | The link layer's unit |
| **MAC address** | Identifies network hardware within a local network |

## Summary

- Layers split networking into separate jobs, so one can change without breaking the others.
- These notes use **four layers**: link, internet, transport and application.
- On the way down, each layer **wraps** the data in its own header. On the way up, each one removes it.
- **Switches** read frames, **routers** read packets, and only the **two ends** normally read your message.
- The destination **IP address** points to the final computer. The destination **MAC address** points to the next device.

## Quiz

**1. Which layer uses port numbers, and which uses IP addresses?**

<details>
<summary>Show answer</summary>

<br/>

**Transport** uses port numbers, and **internet** uses IP addresses.

</details>

**2. Put these in order, from the outside of the wrapping to the inside: TCP header, HTTP request, Ethernet header, IP header.**

<details>
<summary>Show answer</summary>

<br/>

**Ethernet header, IP header, TCP header, HTTP request.** The last wrapper added is on the outside.

</details>

**3. A packet passes through five routers on its way to a server. Does its destination MAC address stay the same?**

<details>
<summary>Show answer</summary>

<br/>

No. Each router puts the packet in a **new frame** addressed to the next device. The destination IP address usually stays the same.

</details>

**4. You send 200 bytes of data over TCP, IPv4 and Ethernet, using the smallest normal headers. How big is the frame?**

<details>
<summary>Show answer</summary>

<br/>

**258 bytes:** 200 + 20 (TCP) + 20 (IP) + 14 (Ethernet header) + 4 (Ethernet check).

</details>

**5. Someone says, "It's a layer 3 issue." What are they talking about?**

<details>
<summary>Show answer</summary>

<br/>

OSI layer 3, the network layer. The problem is about **IP addresses or routing**.

</details>

---

**Previous:** [Networks and packets](02-networks-and-packets.md) · [Contents](../README.md#contents) · **Next:** [Ethernet and MAC addresses](../02-local-network/01-ethernet-and-mac-addresses.md)

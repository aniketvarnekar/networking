# Networks and packets

[Home](../README.md) › [Part 1: Foundations](README.md) › Chapter 2

**In this chapter you'll learn:**

- what a network is, and how small ones join up to form the internet
- what the boxes in between, such as routers and switches, do
- why data is cut into packets
- the difference between latency and bandwidth, and which one is slowing you down

**Helpful to know first:** the rough journey of a web page, from [Chapter 1](01-what-happens-when-you-press-enter.md).

## The problem

Connecting two computers is easy: run a cable between them. But you can't run a cable from your laptop to every server in the world.

So we need a way to:

1. let many devices **share** the same connections
2. pass data **from one network to the next** until it arrives
3. cope when part of the path is **busy or broken**

## An everyday analogy

Think about posting a 500-page manuscript, when the post office only accepts envelopes that hold a few pages.

You split it into numbered envelopes and write the full address on each one. Each envelope passes from sorting office to sorting office. They may take different routes and arrive out of order, but your reader uses the numbers to put them back together. If one is lost, you resend that envelope, not the whole manuscript.

Those envelopes are **packets**, and the sorting offices are **routers**.

**Where the analogy breaks down:** post takes days, while a packet can cross the world in a fraction of a second. A post office also tries hard not to lose your letter. A router that gets too busy simply throws packets away and expects the sender to notice.

## What is a network?

A **network** is two or more devices that can exchange data. Networks come in different sizes:

| Name | Covers | Example |
|---|---|---|
| **LAN** (local area network) | One home, office or building | Your home Wi-Fi |
| **WAN** (wide area network) | Cities or countries | A company linking its offices |
| **The internet** | The world | Tens of thousands of separate networks, joined together |

Nobody owns the internet as a whole. It works because all those networks agree to use the same rules, called **protocols**, and to pass on each other's traffic.

![A home network with a laptop, phone and TV joined to a router. The router connects to an internet provider, then through several routers to a data centre with a web server and a database.](images/02-networks-and-packets-topology.svg)

### The boxes in between

| Device | Its job |
|---|---|
| **Switch** | Connects devices by cable **within** one local network |
| **Wireless access point** | Does a similar job over Wi-Fi |
| **Router** | Passes packets **between** networks |
| **Modem** or fibre box | Converts signals for the line that comes into your home |

Your **ISP** (internet service provider) is the company that connects your home to the rest of the internet.

The single "router" in most homes is really several of these in one box: a router, a switch and an access point, and sometimes a modem as well.

## Why cut data into packets?

A packet is a small chunk of data with a label on the front, called a **header**. The header holds the sender's and receiver's addresses, among other things. On most networks, a packet can be up to **1500 bytes**, which is about one page of plain text. That limit is called the **MTU** (maximum transmission unit).

Small packets solve several problems at once:

- **Sharing.** Packets from many people take turns on the same line, so one big download doesn't block everybody else.
- **Cheaper mistakes.** If something is lost, only that small piece is sent again.
- **Flexibility.** Each router chooses the next step for each packet, so traffic can be steered around a fault.

```mermaid
flowchart LR
    A["Your<br/>laptop"] --> R1["Router 1"]
    R1 -->|"usual path"| R2["Router 2"]
    R1 -.->|"if Router 2<br/>is down"| R3["Router 3"]
    R2 --> R4["Router 4"]
    R3 -.-> R4
    R4 --> S["Server"]
```

Each step from one router to the next is called a **hop**. A trip across the internet often takes 10 to 20 hops. No router knows the entire route. Each one only knows which neighbour is the best next step.

## Latency and bandwidth

These two words explain most of what people mean by a "fast" or "slow" connection.

- **Latency** is **delay**: how long a message takes to travel. It's measured in milliseconds (ms).
- **Bandwidth** is **capacity**: how much data can pass each second. It's measured in megabits per second (Mbps).

![Two pipes. A short narrow pipe stands for low latency and low bandwidth. A long wide pipe stands for high latency and high bandwidth.](images/02-networks-and-packets-latency-bandwidth.svg)

A wider pipe doesn't make the water arrive sooner. It only lets more arrive at once.

Three related words are worth knowing:

| Term | Meaning | What it feels like |
|---|---|---|
| **Throughput** | The speed you actually get, usually below the bandwidth | A download slower than the speed you pay for |
| **Jitter** | Latency that keeps changing | Choppy sound on a call |
| **Packet loss** | Packets that never arrive | Freezing video, or pauses in a game |

> [!NOTE]
> **Bits are not bytes.** Internet speeds are sold in mega**bits** (Mb), but file sizes are shown in mega**bytes** (MB). One byte is 8 bits, so a 100 Mbps connection can download at most 12.5 MB each second.

## A worked example: which one is slowing you down?

Let's download two files from a server that is 100 ms away, there and back. We'll use a simple estimate:

> time ≈ one round trip + (file size ÷ bandwidth)

A 10 KB file is 80,000 bits. A 500 MB file is 4,000,000,000 bits.

| File | On 10 Mbps | On 100 Mbps |
|---|---|---|
| **Small** (10 KB) | 100 ms + 8 ms = **108 ms** | 100 ms + 0.8 ms ≈ **101 ms** |
| **Large** (500 MB) | 0.1 s + 400 s ≈ **400 s** | 0.1 s + 40 s ≈ **40 s** |

With ten times the bandwidth:

- the **large** file arrives about ten times sooner, because **bandwidth** was the limit
- the **small** file barely changes, because **latency** was the limit

Loading a web page usually involves many small files and several round trips. That's why paying for more bandwidth doesn't always make browsing feel faster.

**How many packets is that?** Each packet usually has room for about 1460 bytes of your data, once its headers are included. A 1 MB photo therefore needs 1,000,000 ÷ 1460 ≈ **685 packets**.

## Try it yourself

### 1. Measure latency with ping

```bash
ping -c 4 1.1.1.1
```

`ping` sends a tiny message and times the reply. `1.1.1.1` is a public server that normally answers. On Windows, leave out `-c 4`. You'll see something like this:

```text
64 bytes from 1.1.1.1: icmp_seq=0 ttl=59 time=4.999 ms
64 bytes from 1.1.1.1: icmp_seq=1 ttl=59 time=13.816 ms
64 bytes from 1.1.1.1: icmp_seq=2 ttl=59 time=5.429 ms
```

`time` is the latency there and back. Here it changes from one reply to the next, and that's jitter.

> [!NOTE]
> **No reply doesn't prove that something is broken.** Many servers, routers and company networks ignore `ping` on purpose. Try `ping -c 4 example.com` as well: on some networks it gets no answer, even though the website loads perfectly.

### 2. See the hops

```bash
# macOS, and Linux (you may need to install it first)
traceroute 1.1.1.1

# Windows
tracert 1.1.1.1
```

Each numbered line is one router along the way. The first is usually your own router. A `*` means that no reply came back in time, which is common and usually harmless. Press `Ctrl+C` to stop.

### 3. Find your own router

```bash
# macOS
route -n get default

# Linux
ip route show default

# Windows
ipconfig
```

Look for **gateway** on macOS, the address after **via** on Linux, or **Default Gateway** on Windows. That's the router your computer uses to reach everything outside your local network. If you use a VPN, you may see its details instead.

### 4. Compare latency and bandwidth

Run any online speed test and note both the **ping** (latency) and the **download** speed (bandwidth). Try it close to your Wi-Fi router, then from the far end of your home. Which number changes more?

## Common misconceptions

**"Wi-Fi is the internet."**
Wi-Fi only connects you to your local network. You can have a perfect Wi-Fi signal and no internet, if the line from your ISP is down.

**"More Mbps means everything is faster."**
Large downloads are. Small, quick exchanges such as gaming and most browsing depend more on latency.

**"All the packets take the same route."**
They often do, but nothing guarantees it. Routes can change at any moment.

**"Lost packets mean that something is broken."**
A little loss is normal. Busy routers drop packets, and TCP quietly sends them again.

## Going deeper (optional)

<details>
<summary><b>Why can't we just get rid of latency?</b></summary>

<br/>

Because nothing travels faster than light. Inside a fibre-optic cable, light covers about 200,000 km each second, or 200 km per millisecond.

Mumbai to London is about 7,200 km in a straight line. That's at least 36 ms one way and **72 ms there and back**, even with a perfect cable. Real cables take longer routes and every router adds a little, so real figures are higher.

The only way to beat this is to move the data closer to people, which is what content delivery networks (CDNs) do.

</details>

<details>
<summary><b>How did networks work before packets?</b></summary>

<br/>

Traditional phone networks used **circuit switching**. A path was reserved for your call from start to finish, and nobody else could use that capacity, even while you were both silent.

**Packet switching** reserves nothing. Everyone shares the lines, so quiet moments in your conversation carry someone else's data. That's far more efficient, but there's no guarantee of capacity, which is why networks slow down when they're busy.

</details>

## Key terms

| Term | Meaning |
|---|---|
| **LAN** | A network covering one home, office or building |
| **WAN** | A network covering a wide area |
| **ISP** | The company that connects you to the internet |
| **Switch** | Connects devices within one network |
| **Router** | Passes packets between networks |
| **Packet** | A small chunk of data with a header |
| **MTU** | The largest packet a network will carry, usually 1500 bytes |
| **Hop** | One step from a device to the next router |
| **Latency** | Delay: how long a message takes |
| **Bandwidth** | Capacity: how much data can pass each second |

## Summary

- The internet is many separate **networks joined by routers**.
- Data travels as small **packets**, each labelled with where it's going.
- Packets let many people share the same lines, and make lost data cheap to resend.
- **Latency** is delay and **bandwidth** is capacity. Improving one doesn't fix the other.
- Small transfers are usually limited by latency, and large ones by bandwidth.

## Quiz

**1. What's the difference between a switch and a router?**

<details>
<summary>Show answer</summary>

<br/>

A **switch** connects devices within one network. A **router** passes packets between different networks.

</details>

**2. Your connection is 200 Mbps. What's the most you could download each second, in megabytes?**

<details>
<summary>Show answer</summary>

<br/>

**25 MB.** There are 8 bits in a byte, and 200 ÷ 8 = 25.

</details>

**3. Video calls keep breaking up, but a speed test shows plenty of bandwidth. What else could be wrong?**

<details>
<summary>Show answer</summary>

<br/>

High **latency**, **jitter** or **packet loss**. A call needs little bandwidth, but it does need packets to arrive promptly and steadily.

</details>

**4. You ping a website and get no reply. Is the website down?**

<details>
<summary>Show answer</summary>

<br/>

Not necessarily. Many servers and networks ignore `ping`. Try opening the site in a browser before deciding.

</details>

---

**Previous:** [What happens when you press Enter](01-what-happens-when-you-press-enter.md) · [Contents](../README.md#contents) · **Next:** [Layers and encapsulation](03-layers-and-encapsulation.md)

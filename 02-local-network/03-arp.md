# ARP

[Home](../README.md) › [Part 2: Local network](README.md) › Chapter 3

**In this chapter you'll learn:**

- why knowing an IP address isn't enough to send something
- how ARP finds the matching MAC address
- whose MAC address you need when the destination is on the internet
- how to see your computer's own ARP list

**Helpful to know first:** what [MAC addresses](01-ethernet-and-mac-addresses.md) and broadcasts are, and that every device on a network also has an **IP address**, such as `192.168.1.20`.

## The problem

Your laptop wants to print. It knows the printer's IP address: `192.168.1.30`.

But data on a local network travels in **frames**, and a frame needs a **MAC address**. An IP address doesn't tell you what the MAC address is. The two are given out separately: the MAC address comes with the hardware or is made up by the device, while the IP address depends on the network it joins.

So the laptop needs a way to ask: **"Which MAC address goes with this IP address?"**

**ARP** (Address Resolution Protocol) is how it asks.

## An everyday analogy

You're in a waiting room with a parcel for "the person with ticket 30". You don't know who that is, so you call out:

> "Who has ticket 30?"

Everyone hears you, but only one person answers:

> "That's me!"

You hand over the parcel, and remember their face in case you have something else for them.

**Where the analogy breaks down:** in a waiting room, you could ask to see the ticket. ARP simply believes whoever answers, which can be abused. There's more about this in "Going deeper".

## How it works

ARP has just two messages: a **request**, sent to everyone, and a **reply**, usually sent only to whoever asked.

```mermaid
sequenceDiagram
    participant L as Laptop<br/>192.168.1.20
    participant T as TV<br/>192.168.1.25
    participant P as Printer<br/>192.168.1.30
    Note over L: Not in my list
    L->>T: Who has 192.168.1.30?
    L->>P: Who has 192.168.1.30?
    Note over L,P: One broadcast frame reaches everyone
    Note over T: Not me,<br/>ignore it
    P->>L: I do, and here is my MAC address
    Note over L: Save it
    L->>P: Here is the print job
```

1. The laptop checks its **ARP cache**, a list of answers it already has.
2. If the address isn't there, it **broadcasts** a request to `ff:ff:ff:ff:ff:ff`.
3. Every device on the local network receives it. Only the owner of that IP address replies.
4. The laptop saves the answer and sends its frame.

This usually takes a few milliseconds, and happens without you noticing.

### The ARP cache

Asking before every single frame would be slow, so answers are kept for a while. How long depends on the system: anything from under a minute to about 20 minutes is common. Entries expire because devices leave, or are given a different IP address.

## What if the destination isn't on your network?

This is the part that surprises most people.

ARP uses broadcasts, and **routers don't pass broadcasts on**. You can't use ARP to ask a server in another country for its MAC address, and you don't need to. You only have to get the packet to the next stop, which is your router.

![On the same network, the laptop asks for the printer's MAC address. For a server on a different network, it asks for the router's MAC address.](images/03-arp-two-cases.svg)

| Where is the destination? | Whose MAC address do you ask for? |
|---|---|
| **On your local network** | The destination's own |
| **Anywhere else** | Your router's, also called the **default gateway** |

Your computer works out which case applies by comparing the destination with its own IP address and **subnet mask**. Part 3 explains how. For now, on a typical home network, addresses that share the first three numbers (such as `192.168.1`) are local.

## A worked example: loading a web page

Your laptop is `192.168.1.20`, your router is `192.168.1.1`, and you want a page from `203.0.113.80`.

1. **Is it local?** `203.0.113.80` doesn't start with `192.168.1`, so no. The packet must go to the router.
2. **Do I know the router's MAC address?** Not yet, so ask everyone: "Who has `192.168.1.1`?"
3. **The router replies:** "`192.168.1.1` is at `a4:b1:c1:00:00:01`."
4. **Send the packet**, with these addresses:

| | From | To |
|---|---|---|
| **MAC** (in the frame) | `3c:22:fb:00:00:20` (laptop) | `a4:b1:c1:00:00:01` (**router**) |
| **IP** (in the packet) | `192.168.1.20` (laptop) | `203.0.113.80` (**web server**) |

The two destinations are **different devices**. The IP address says where the packet should end up, and the MAC address says who should carry it next.

The router then does the same for the next hop, using whatever that link needs.

## Try it yourself

### 1. See your ARP cache

```bash
# macOS and Windows
arp -a

# Linux
ip neigh
```

Each line pairs an IP address with a MAC address. Find your router's. If you're not sure of its address, see "Find your own router" in [Networks and packets](../01-foundations/02-networks-and-packets.md).

Some things you may notice:

| You see | It means |
|---|---|
| `incomplete` or `FAILED` | Your computer asked, but nobody answered |
| `1:0:5e:...` or `01-00-5e-...` | A multicast group, not a single device |
| `a4:b1:c1:0:0:1` | macOS leaves out leading zeros. This is `a4:b1:c1:00:00:01` |

### 2. Watch ARP happen

In one terminal window, replacing `en0` with your own interface name:

```bash
sudo tcpdump -i en0 -n arp
```

In a second window, make your computer forget the router's address. Replace `192.168.1.1` with your own router's:

```bash
# macOS
sudo arp -d 192.168.1.1

# Linux
sudo ip neigh flush to 192.168.1.1
```

This is safe, because your computer will simply ask again. The first window should show something like this sample:

```text
ARP, Request who-has 192.168.1.1 tell 192.168.1.20, length 28
ARP, Reply 192.168.1.1 is-at a4:b1:c1:00:00:01, length 28
```

You may also see requests from other devices, because they're broadcast to everyone. Press `Ctrl+C` to stop. On Windows, use Wireshark with the display filter `arp`.

### 3. Ask for an address that nobody has

Pick an address on your network that's probably unused, such as `192.168.1.251`, and try to reach it:

```bash
ping -c 2 192.168.1.251
```

On Windows, leave out `-c 2`. If you do this while the `tcpdump` command from step 2 is running, you should see your computer ask "who-has 192.168.1.251" several times, with no reply. The ping itself is never sent, because your computer doesn't know where to send the frame.

Now look at your ARP cache again. The address may be marked as incomplete or failed, or it may not be listed at all. This varies between systems.

## Common misconceptions

**"ARP finds the MAC address of a website's server."**
Only if the server is on your local network. Otherwise, it finds your **router's**.

**"ARP turns names into addresses."**
That's **DNS**. DNS turns a name into an IP address, then ARP turns an IP address into a MAC address.

**"ARP runs for every packet."**
Only when the answer isn't already in the cache.

**"If ping fails, but there's an ARP entry, the device is off."**
A recent entry means that the device answered ARP a short while ago. It may be ignoring `ping` on purpose.

## Going deeper (optional)

<details>
<summary><b>What is ARP spoofing, and how do you protect against it?</b></summary>

<br/>

ARP has no way to check that a reply is honest. An attacker on the same network can claim "`192.168.1.1` is at **my** MAC address". Other devices then send their internet traffic to the attacker, who can look at it before passing it on. This is **ARP spoofing**, a type of **man-in-the-middle** attack.

What protects you:

- **HTTPS and other encryption.** The attacker sees only scrambled data, and can't pretend to be the real website without a warning appearing.
- **A VPN**, on networks you don't trust.
- **Dynamic ARP inspection**, a feature of business switches that blocks false replies.
- **Separate networks for guests**, because ARP only works within one local network.

</details>

<details>
<summary><b>Why would a device announce its own address?</b></summary>

<br/>

Sometimes a device sends an ARP message that nobody asked for, saying "this IP address is at my MAC address". It's called a **gratuitous ARP**. It's used to:

- update everyone's cache when an address moves, for example when a backup server takes over from a broken one
- help notice if two devices are using the same IP address

</details>

<details>
<summary><b>Does IPv6 use ARP?</b></summary>

<br/>

No. IPv6 uses **NDP** (Neighbor Discovery Protocol), which does the same job and a few others. Instead of broadcasting to everyone, it uses multicast, so usually only the device being looked for has to deal with the question.

</details>

## Key terms

| Term | Meaning |
|---|---|
| **ARP** | Finds the MAC address that goes with a local IP address |
| **ARP request** | "Who has this IP address?", broadcast to everyone |
| **ARP reply** | "I do, and this is my MAC address" |
| **ARP cache** | A list of recent answers |
| **Default gateway** | The router used to reach everything outside your network |
| **ARP spoofing** | An attack that uses false ARP replies |

## Summary

- Sending a frame needs a **MAC address**, but you usually start with an **IP address**. ARP connects the two.
- The **request** goes to everyone. The **reply** comes from the owner.
- Answers are kept in the **ARP cache** for a while.
- For anything outside your network, you need your **router's** MAC address, not the final destination's.
- ARP **trusts every reply**, so encryption matters on shared networks.

## Quiz

**1. Your laptop (`192.168.1.20`) sends a packet to `198.51.100.7`. Whose MAC address goes in the frame?**

<details>
<summary>Show answer</summary>

<br/>

Your **router's**. The destination is on another network, so the frame only needs to reach the router.

</details>

**2. Why is an ARP request sent as a broadcast?**

<details>
<summary>Show answer</summary>

<br/>

Because the sender **doesn't know the MAC address yet**. Finding it is the whole point, so it has to ask everyone.

</details>

**3. What's the difference between DNS and ARP?**

<details>
<summary>Show answer</summary>

<br/>

**DNS** turns a name into an IP address. **ARP** turns an IP address on the local network into a MAC address.

</details>

**4. Your ARP cache shows `incomplete` next to an address. What happened?**

<details>
<summary>Show answer</summary>

<br/>

Your computer asked for that address and **got no reply**. The device may be off, disconnected, or not exist.

</details>

---

**Previous:** [Switches and VLANs](02-switches-and-vlans.md) · [Contents](../README.md#contents) · **Next:** [Wi-Fi](04-wifi.md)

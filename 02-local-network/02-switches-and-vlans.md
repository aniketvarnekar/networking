# Switches and VLANs

[Home](../README.md) › [Part 2: Local network](README.md) › Chapter 2

**In this chapter you'll learn:**

- how a switch learns where each device is
- what it does when it doesn't know
- how VLANs split one physical network into several separate ones
- why two VLANs need a router to talk to each other

**Helpful to know first:** what a frame and a MAC address are, from [Ethernet and MAC addresses](01-ethernet-and-mac-addresses.md).

## The problem

Suppose 20 devices are plugged into the same box. The simplest box would copy every frame to everyone. Such boxes did exist, and were called **hubs**. They had three problems:

1. **It's wasteful.** 19 devices get a frame meant for one.
2. **It's slow.** Only one device can send at a time, or signals collide.
3. **It isn't private.** Everyone can see everyone else's data.

A **switch** fixes this by sending each frame only where it needs to go. The clever part is that nobody has to tell it where the devices are.

## An everyday analogy

Imagine a new receptionist in an office where nobody has introduced themselves.

- A letter arrives **from** Asha in room 1, addressed to Ben. The receptionist notes "Asha is in room 1". They don't know where Ben is, so they ask at every other room.
- Ben answers from room 2. The receptionist notes "Ben is in room 2".
- From then on, letters between Asha and Ben go straight to the right room.

**Where the analogy breaks down:** a receptionist might remember people for years. A switch forgets a device it hasn't heard from for a while, often after about five minutes, in case it has moved.

## How a switch works

Each socket on a switch is called a **port**.

> [!NOTE]
> These are physical sockets. They have nothing to do with TCP port numbers such as 443. It's just an unlucky reuse of the same word.

The switch keeps a **MAC address table**, a list of which address is on which port:

![A switch with a laptop on port 1, a printer on port 2, a TV on port 3 and a router on port 4. Its table lists each MAC address with its port.](images/02-switches-and-vlans-mac-table.svg)

For every frame, it does two things: it **learns** from the source address, then **decides** using the destination address.

```mermaid
flowchart TD
    A["A frame arrives<br/>on a port"] --> B["<b>Learn:</b> note the<br/>source address<br/>and its port"]
    B --> C{"Is the destination<br/>in the table?"}
    C -->|"Yes"| D["<b>Forward:</b><br/>send it out of<br/>that port only"]
    C -->|"No, or it's<br/>a broadcast"| E["<b>Flood:</b> send it<br/>out of every port<br/>except the one<br/>it came from"]
```

**Flooding** sounds wasteful, but it's usually brief. As soon as the unknown device replies, the switch learns where it is.

A switch also lets several pairs of devices talk at full speed at the same time, and each device can send and receive at once.

## A worked example: watching the table fill up

The switch in the diagram has just been turned on, so its table is empty. Follow four frames:

| # | Frame | What it learns | What it does |
|---|---|---|---|
| 1 | A → B | A is on port 1 | B is unknown: **flood** to ports 2, 3 and 4 |
| 2 | B → A | B is on port 2 | A is known: **forward** to port 1 only |
| 3 | A → B | Nothing new | B is known: **forward** to port 2 only |
| 4 | D → everyone | D is on port 4 | Broadcast: **flood** to ports 1, 2 and 3 |

After four frames, the table holds A, B and D. The TV (C) isn't in it, because **C hasn't sent anything yet**. A switch only learns from the **source** of a frame.

## VLANs: several networks in one

A broadcast reaches every device connected to the switch, and to any other switches joined to it. That whole area is called a **broadcast domain**. As a network grows, this causes two problems: broadcasts add up, and everyone can reach everyone.

A company might want to keep staff computers, guests and security cameras apart. Buying separate switches for each group would work, but it's expensive and awkward.

A **VLAN** (virtual LAN) does it with settings instead. Each port on the switch is given a VLAN number, and the switch behaves like several separate switches in one box:

![Two switches joined by a trunk link. Each has staff devices in VLAN 10 and guest devices in VLAN 20. The trunk carries both VLANs, with each frame tagged.](images/02-switches-and-vlans-vlans.svg)

- A frame from VLAN 10 is **only** ever sent to ports in VLAN 10. That includes broadcasts.
- An **access port** connects an ordinary device and belongs to one VLAN. The device doesn't know that VLANs exist.
- A **trunk port** connects to another switch or a router and carries many VLANs over one cable.

On a trunk, the switch needs to say which VLAN each frame belongs to. It adds a small 4-byte **tag** containing the VLAN number, and the switch at the other end removes it before passing the frame to a device.

### How do VLANs talk to each other?

Each VLAN is a separate network, so moving between them is a job for a **router**, just like moving between any two networks. That's useful, because the router can also apply rules, such as "guests may reach the internet but not staff computers".

Some switches have a router built in. They're called **layer 3 switches**.

You may already use something similar: a **guest Wi-Fi** network at home keeps visitors away from your own devices, and VLANs are a common way to do that.

## Try it yourself

### 1. Be the switch

Use the four-port switch from the diagram, with an empty table. For each frame, write down what the switch learns and which ports it sends the frame to:

1. C → D
2. D → C
3. B → C
4. A → everyone

<details>
<summary>Show answer</summary>

<br/>

| # | Learns | Sends to |
|---|---|---|
| 1 | C is on port 3 | Ports 1, 2 and 4 (D is unknown) |
| 2 | D is on port 4 | Port 3 |
| 3 | B is on port 2 | Port 3 |
| 4 | A is on port 1 | Ports 2, 3 and 4 (broadcast) |

</details>

### 2. Listen to the broadcasts

Replace `en0` with your own interface name, then wait a minute or so:

```bash
sudo tcpdump -i en0 -n -e -c 10 'ether broadcast'
```

This shows frames sent to everyone on your network, and stops after 10. You'll probably see lines containing `ARP`, the subject of the [next chapter](03-arp.md).

Now think about what you **don't** see in an ordinary capture: private conversations between your other wired devices. The switch doesn't send you those.

On Windows, use Wireshark with the display filter `eth.dst == ff:ff:ff:ff:ff:ff`.

### 3. Look around your router's settings

Sign in to your home router's settings page and look for:

- a list of **connected devices**, often with their MAC addresses
- an option for a **guest network**

You don't need to change anything.

## Common misconceptions

**"A switch and a router are the same thing."**
A switch moves **frames** within one network, using MAC addresses. A router moves **packets** between networks, using IP addresses. Home boxes contain both, which is why they're easy to confuse.

**"A switch needs to be set up with everyone's address."**
It learns by watching the source of each frame. Basic switches need no setup at all.

**"Devices in different VLANs can talk because they share a switch."**
Not directly. Without a router, they might as well be in different buildings.

**"VLANs encrypt traffic."**
They only separate it. Someone who can tap a trunk cable can read everything that isn't encrypted some other way.

## Going deeper (optional)

<details>
<summary><b>What if you connect switches in a loop?</b></summary>

<br/>

Suppose two switches are joined by two cables. A broadcast goes across the first cable, comes back on the second, and is flooded again, for ever. Ethernet frames have no limit on how long they can circulate, so copies pile up until the network stops working. This is a **broadcast storm**.

Business networks do want spare cables, in case one fails. So switches run a protocol called **STP** (Spanning Tree Protocol). It finds loops, blocks the extra links, and brings one back into use if the main one breaks.

Cheap home switches may not have this protection, so don't plug both ends of a cable into the same switch.

</details>

<details>
<summary><b>How many VLANs can there be?</b></summary>

<br/>

The VLAN number in the tag is 12 bits long, which gives 4096 values. Two are reserved, leaving **4094** to use.

That's plenty for an office, but not for a cloud provider with a huge number of customers. They use other methods, such as **VXLAN**, which has room for about 16 million networks.

</details>

<details>
<summary><b>Can someone trick a switch?</b></summary>

<br/>

A MAC address table has limited space. An attacker on the local network can fill it with made-up addresses. The switch then has no room to learn real ones and starts flooding, so the attacker sees traffic meant for others.

Business switches guard against this with **port security**, which limits how many addresses each port may use. Encryption, such as HTTPS, protects your data even if someone does see it.

</details>

## Key terms

| Term | Meaning |
|---|---|
| **Switch** | Sends each frame only to the port where its destination is |
| **Hub** | An old device that copied every frame to everyone |
| **Port** (on a switch) | A physical socket |
| **MAC address table** | The switch's list of which address is on which port |
| **Flooding** | Sending a frame to every port except the one it came from |
| **Broadcast domain** | All the devices that a broadcast reaches |
| **VLAN** | A separate virtual network on shared switches |
| **Access port** | Connects one device, in one VLAN |
| **Trunk port** | Carries many VLANs over one cable, using tags |

## Summary

- A switch **learns** from source addresses and **decides** using destination addresses.
- If it doesn't know the destination, it **floods** the frame.
- **Broadcasts** always reach everyone in the same broadcast domain.
- A **VLAN** splits one physical network into separate ones, using settings rather than cables.
- Traffic between VLANs has to go through a **router**.

## Quiz

**1. Which address does a switch learn from: the source or the destination?**

<details>
<summary>Show answer</summary>

<br/>

The **source**. The frame came from that device, so the device must be reachable through that port.

</details>

**2. A switch receives a frame for an address that isn't in its table. What does it do?**

<details>
<summary>Show answer</summary>

<br/>

It **floods** the frame out of every port except the one it arrived on.

</details>

**3. Two computers are plugged into the same switch, one in VLAN 10 and one in VLAN 20. What do they need in order to communicate?**

<details>
<summary>Show answer</summary>

<br/>

A **router**, or a layer 3 switch, to pass packets between the two VLANs.

</details>

**4. Why does a trunk link need tags, when an access port doesn't?**

<details>
<summary>Show answer</summary>

<br/>

A trunk carries frames from **several VLANs**, so each frame must say which one it belongs to. An access port belongs to just one VLAN, so there's no doubt.

</details>

---

**Previous:** [Ethernet and MAC addresses](01-ethernet-and-mac-addresses.md) · [Contents](../README.md#contents) · **Next:** [ARP](03-arp.md)

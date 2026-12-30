# DHCP

[Home](../README.md) › [Part 3: Internet layer](README.md) › Chapter 4

**In this chapter you'll learn:**

- how your device gets an IP address without you typing anything
- the four messages involved
- what a lease is, and how it's renewed
- what to check when it goes wrong

**Helpful to know first:** subnet masks and default gateways, from [Subnetting and CIDR](02-subnetting-and-cidr.md) and [Routing](03-routing.md), and what a broadcast is, from [Ethernet and MAC addresses](../02-local-network/01-ethernet-and-mac-addresses.md).

## The problem

To use a network, a device needs at least four settings:

1. an **IP address** that nobody else on the network is using
2. a **subnet mask**, to know which addresses are local
3. a **default gateway**, to reach everything else
4. a **DNS server**, to turn names into addresses

Imagine having to type these in every time your phone joined a café's Wi-Fi. If two people picked the same address, neither connection would work properly.

**DHCP** (Dynamic Host Configuration Protocol) hands out all of these automatically.

## An everyday analogy

Think of checking in at a hotel:

- you arrive and ask whether there's a room
- the receptionist offers room 20
- you accept
- they confirm it, tell you when to check out, and explain where to find breakfast

The room is yours only **for a certain time**. If you want to stay longer, you ask before your time is up. When you leave, someone else can have it.

**Where the analogy breaks down:** a guest knows where reception is. A new device doesn't know anything, not even its own address, so it has to shout its question to the entire network.

## The four messages

```mermaid
sequenceDiagram
    participant P as Your<br/>phone
    participant R as DHCP server<br/>(your router)
    Note over P: No IP address yet
    P->>R: DISCOVER: is there a DHCP server?
    R->>P: OFFER: you could use 192.168.1.20
    P->>R: REQUEST: yes please, that one
    R->>P: ACK: it's yours for 24 hours
    Note over P: Ready to use<br/>the network
```

The first letters spell **DORA**, which makes them easy to remember:

| Message | Sent by | Meaning |
|---|---|---|
| **D**iscover | Your device | "Is there a DHCP server here?" |
| **O**ffer | Server | "You could have this address" |
| **R**equest | Your device | "I'd like that one, please" |
| **A**CK | Server | "Confirmed, and here are the other settings" |

At home, the DHCP server is almost always built into your router.

### How do you send a message without an address?

The Discover message uses two special addresses:

| Field | Value | Why |
|---|---|---|
| From | `0.0.0.0` | "I don't have an address yet" |
| To | `255.255.255.255` | "Everyone on this network", because it doesn't know who the server is |

The server recognises the device by its **MAC address**, which it has from the start. DHCP runs over UDP. Servers listen on port 67 and devices on port 68.

**Why ask twice?** There may be more than one DHCP server, and each can make an offer. The Request is broadcast too, so that every server learns which offer was accepted, and the others can keep their addresses.

## Leases

The address isn't given away. It's lent for a fixed time, called a **lease**. That way, addresses used by devices that have left can be given to others.

Your device doesn't wait until the last moment to renew:

![A 24-hour lease. The first attempt to renew is at 12 hours, any server is asked at 21 hours, and the lease expires at 24 hours.](images/04-dhcp-lease.svg)

| When | What the device does |
|---|---|
| At **50%** of the lease | Asks the same server to extend it. This usually works, and the clock starts again |
| At **87.5%** | If there was no answer, asks any DHCP server |
| At **100%** | Stops using the address and starts again with Discover |

As renewal normally succeeds at the halfway point, a device that stays connected can keep the same address for months.

## A worked example: choosing a lease time

A café has a `/24` network, with 254 usable addresses. The router uses one, so 253 are available. About 60 new customers arrive every hour, and each stays for about 30 minutes.

**With a 24-hour lease**, an address stays reserved long after its customer has gone. After 253 ÷ 60 ≈ **4.2 hours**, they've all been handed out. New customers can't get online, although the café is nearly empty.

**With a 1-hour lease**, the address of someone who has left becomes free within an hour. Someone who stays 30 minutes may renew just before leaving, so each address is tied up for at most about 1.5 hours. That's at most about 60 × 1.5 = **90 addresses** at once, which is well under 253.

Short leases suit places where people come and go. Long ones suit homes and offices, where the devices stay the same.

## Try it yourself

### 1. See what DHCP gave you

```bash
# macOS (en0 is often Wi-Fi)
ipconfig getpacket en0

# Linux, if it uses NetworkManager
nmcli -f DHCP4 device show

# Windows
ipconfig /all
```

Find the four settings from the start of this chapter. On macOS, they look like this sample, with other lines left out:

```text
yiaddr = 192.168.1.20
server_identifier (ip): 192.168.1.1
lease_time (uint32): 0x15180
subnet_mask (ip): 255.255.255.0
router (ip_mult): {192.168.1.1}
domain_name_server (ip_mult): {192.168.1.1}
```

`yiaddr` stands for "your IP address". The lease time is in seconds, written in hex: `0x15180` is 86,400 seconds, which is **24 hours**.

### 2. Watch the messages

Start a capture, replacing `en0` with your own interface name:

```bash
sudo tcpdump -i en0 -n 'udp port 67 or udp port 68'
```

Then turn Wi-Fi off and on again on a **different device**, such as your phone. You should see at least its broadcast messages. You may see only a Request, without a Discover: a device that remembers its last address usually asks for the same one again.

On Windows, use Wireshark with the display filter `dhcp`.

### 3. Look at the server's side

Sign in to your router's settings page and find the DHCP section. Look for the range of addresses it hands out, the lease time, and the list of current devices.

## When it goes wrong

| What you see | What it probably means |
|---|---|
| Your address starts with `169.254` | No DHCP server answered. Check the cable or Wi-Fi, then the router |
| "IP address conflict", or similar | Two devices have the same address. Often one was typed in by hand |
| Some devices connect, but new ones can't | The server may have run out of addresses |
| You have an address, but no internet | DHCP worked, so look further along: the gateway, DNS or your ISP |

The simplest fix is often to turn Wi-Fi off and on, or unplug the cable and plug it back in. On Windows, `ipconfig /release` followed by `ipconfig /renew` does the same thing.

## Common misconceptions

**"DHCP gives me my public IP address."**
Your home router gives you a **private** address. Your router gets its own public one from your ISP, sometimes also using DHCP.

**"When a lease ends, I'm disconnected."**
Devices renew halfway through, so you normally never notice.

**"A fixed address must be typed in on the device."**
Usually there's a better way: a **reservation**. The DHCP server is told always to give the same address to the same MAC address. It's useful for printers and servers.

**"DHCP only hands out addresses."**
It also provides the mask, gateway, DNS servers and other settings.

## Going deeper (optional)

<details>
<summary><b>How does one DHCP server look after many networks?</b></summary>

<br/>

Routers don't pass on broadcasts, so a Discover message never leaves its own network. A company with 100 VLANs doesn't want 100 DHCP servers.

Instead, the router on each network acts as a **DHCP relay**. It picks up the broadcast and sends it directly to the central server, with a note of which network it came from. The server uses that note to choose an address from the right range.

</details>

<details>
<summary><b>What if someone sets up a false DHCP server?</b></summary>

<br/>

Devices believe whichever offer they accept. A **rogue DHCP server** could give out its own address as the gateway or DNS server, and see or redirect people's traffic. It also happens by accident, when somebody plugs a home router into an office network.

Business switches have a feature called **DHCP snooping**, which only allows offers from approved ports.

</details>

<details>
<summary><b>Do private MAC addresses confuse DHCP?</b></summary>

<br/>

They can. If a phone changes its private MAC address, the server thinks it's a new device and gives it another IP address. The old lease stays reserved until it runs out, and any reservation for the old MAC address stops working.

Phones normally keep the same private address for each network, so this is rarely a problem at home. If you use reservations, check the device's Wi-Fi settings.

</details>

## Key terms

| Term | Meaning |
|---|---|
| **DHCP** | Gives devices their network settings automatically |
| **DORA** | Discover, Offer, Request, ACK |
| **Lease** | The period for which an address is lent |
| **Address pool** | The range of addresses that the server can hand out |
| **Reservation** | Always giving the same address to the same device |
| **Static address** | An address typed in by hand |
| **DHCP relay** | Passes requests to a server on another network |

## Summary

- DHCP gives a device its **address, subnet mask, gateway and DNS server**.
- It takes four messages: **Discover, Offer, Request, ACK**.
- Addresses are **leased**, and devices try to renew halfway through.
- An address starting with `169.254` usually means that **DHCP failed**.
- Use a **reservation** when a device should always have the same address.

## Quiz

**1. Put these in order: ACK, Discover, Request, Offer.**

<details>
<summary>Show answer</summary>

<br/>

**Discover, Offer, Request, ACK.** Remember DORA.

</details>

**2. Why is the Discover message sent as a broadcast?**

<details>
<summary>Show answer</summary>

<br/>

The device **doesn't know the server's address**, or even whether there is a server, so it asks everyone.

</details>

**3. A lease lasts 8 days. When does the device first try to renew it?**

<details>
<summary>Show answer</summary>

<br/>

After **4 days**, at 50% of the lease.

</details>

**4. You want your printer to keep the same address. What's the easiest reliable way?**

<details>
<summary>Show answer</summary>

<br/>

Create a **reservation** on the DHCP server, using the printer's MAC address. The settings stay in one place and can't clash with another device.

</details>

---

**Previous:** [Routing](03-routing.md) · [Contents](../README.md#contents) · **Next:** [NAT](05-nat.md)

# Subnetting and CIDR

[Home](../README.md) › [Part 3: Internet layer](README.md) › Chapter 2

**In this chapter you'll learn:**

- what `/24` means
- a simple method for working out any subnet
- how to tell whether two devices are on the same network
- how to split one network into smaller ones

**Helpful to know first:** the network part and host part of an address, and reading an octet in binary, both from [IPv4 addresses](01-ipv4-addresses.md).

> [!TIP]
> Many people find this the hardest chapter, but it's mostly one small method used again and again. Have pen and paper ready. If you just need a number, jump to the [CIDR table](#cidr-table).

## The problem

An address such as `192.168.1.20` has a network part and a host part, but **nothing in the address says where one ends and the other begins**. Without knowing that, your computer can't answer a question it faces for every packet:

> Is the destination on **my** network, or do I send this to my router?

There's a second problem. Networks come in all sizes. A home might need 20 addresses, and a university 20,000. We need a way to create networks of the right size without wasting addresses.

## An everyday analogy

Imagine a long street with 256 plots of land. You could use it as one big estate, or put up fences to divide it into smaller ones:

- one fence in the middle gives 2 estates of 128 plots
- fences at each quarter give 4 estates of 64
- and so on, always halving

A **subnet** is one of those estates: a smaller network made from part of a larger one. The more estates you make, the smaller each one is.

**Where the analogy breaks down:** you can put a fence anywhere. Subnets can only be cut in half, then in half again, so their sizes are always powers of two.

## The slash number

The network part is written as a slash and a number after the address:

> `192.168.1.20/24`

It means "**the first 24 bits are the network part**". An address has 32 bits, so 32 − 24 = 8 bits are left for devices.

This style is called **CIDR notation** (Classless Inter-Domain Routing, usually said like "cider"). The slash number is also called the **prefix length**.

![Three bars of 32 bits. A /16 has 16 network and 16 host bits, a /24 has 24 and 8, and a /26 has 26 and 6.](images/02-subnetting-and-cidr-dividing-line.svg)

It feels backwards at first: **a bigger slash number means a smaller network**. More bits for the network leaves fewer for devices.

### The subnet mask says the same thing

A **subnet mask** has a 1 for every network bit and a 0 for every host bit. For `/24`:

```text
11111111.11111111.11111111.00000000  =  255.255.255.0
```

So `/24` and `255.255.255.0` are two ways of writing the same thing. For `/26`, the last octet is `11000000`, which is 128 + 64 = 192, so the mask is `255.255.255.192`.

### Two addresses you can't use

In every ordinary subnet, two addresses are reserved:

| Address | What it's for |
|---|---|
| The **first** one | The **network address**, which is the name of the subnet itself |
| The **last** one | The **broadcast address**, which reaches every device in the subnet |

That gives the only formula you need:

> **usable addresses = 2^(32 − slash number) − 2**

For `/24`, that's 2⁸ − 2 = 256 − 2 = **254**.

## A method that always works

Given an address and its slash number, you want to find the network, the broadcast address and the usable range.

```mermaid
flowchart TD
    A["<b>1.</b> Find the octet<br/>where the mask is<br/>not 255"] --> B["<b>2.</b> Block size =<br/>256 minus the<br/>mask's number there"]
    B --> C["<b>3.</b> Count up in<br/>blocks from 0. Find<br/>the one you're in"]
    C --> D["<b>4.</b> Its start is<br/>the network address"]
    D --> E["<b>5.</b> One before the<br/>next block is the<br/>broadcast address"]
```

Any octets **after** the interesting one are `0` in the network address and `255` in the broadcast address.

## Worked examples

### Example 1: `192.168.1.20/24` (a typical home)

1. The mask is `255.255.255.0`. The interesting octet is the **4th**.
2. Block size: 256 − 0 = **256**.
3. There's just one block, from 0 to 255.

| | |
|---|---|
| Network address | `192.168.1.0` |
| Broadcast address | `192.168.1.255` |
| Usable | `192.168.1.1` to `192.168.1.254` (254 addresses) |

### Example 2: `192.168.1.100/26` (a small block)

1. The mask is `255.255.255.192`. The interesting octet is the **4th**.
2. Block size: 256 − 192 = **64**.
3. The blocks start at 0, **64**, 128 and 192. As 100 is between 64 and 127, it's in the second block.

| | |
|---|---|
| Network address | `192.168.1.64` |
| Broadcast address | `192.168.1.127` (one before 128) |
| Usable | `192.168.1.65` to `192.168.1.126` (62 addresses) |

### Example 3: `172.16.50.10/20` (when the interesting octet isn't the last)

1. The mask is `255.255.240.0`. The interesting octet is the **3rd**.
2. Block size: 256 − 240 = **16**.
3. In the 3rd octet, the blocks start at 0, 16, 32, **48** and 64. As 50 is between 48 and 63, the block starts at 48.

| | |
|---|---|
| Network address | `172.16.48.0` |
| Broadcast address | `172.16.63.255` |
| Usable | `172.16.48.1` to `172.16.63.254` (4,094 addresses) |

So `172.16.50.10` and `172.16.60.200` are on the **same** network, although their third numbers differ.

### Example 4: are these two on the same network?

A laptop is `192.168.1.100/26` and a printer is `192.168.1.130/26`. They look like neighbours, but check the blocks:

- 100 is in the block from 64 to 127
- 130 is in the block from 128 to 191

They're on **different** networks, so they need a router to talk. With `/24`, they'd be on the same one. **The address alone never tells you.** You always need the slash number too.

### Example 5: splitting a network

A small office has `192.168.1.0/24` and wants separate networks for staff, guests and cameras, each with up to 50 devices.

1. **How big must each one be?** 50 devices need at least 50 usable addresses. A `/27` has 30, which is too few. A `/26` has 62, which is enough.
2. **How many `/26` networks fit?** Each block has 64 addresses, and 256 ÷ 64 = **4**.

![192.168.1.0/24 split into four /26 networks, for staff, guests, cameras and a spare.](images/02-subnetting-and-cidr-split.svg)

That covers all three, with one left for later. In practice, each subnet is often matched with its own [VLAN](../02-local-network/02-switches-and-vlans.md).

## Try it yourself

### 1. Practise by hand

For each address, find the network address, the broadcast address and the number of usable addresses.

1. `10.0.5.77/28`
2. `192.168.10.200/27`
3. `192.168.1.130/25`
4. `10.20.130.5/18`
5. `10.4.77.9/22`

<details>
<summary>Show answers</summary>

<br/>

| # | Block size | Network | Broadcast | Usable |
|---|---|---|---|---|
| 1 | 16, in the 4th octet | `10.0.5.64` | `10.0.5.79` | 14 |
| 2 | 32, in the 4th octet | `192.168.10.192` | `192.168.10.223` | 30 |
| 3 | 128, in the 4th octet | `192.168.1.128` | `192.168.1.255` | 126 |
| 4 | 64, in the 3rd octet | `10.20.128.0` | `10.20.191.255` | 16,382 |
| 5 | 4, in the 3rd octet | `10.4.76.0` | `10.4.79.255` | 1,022 |

</details>

### 2. Let the computer check your work

If you have Python 3 installed, change the address in this command to check any answer:

```bash
python3 -c "import ipaddress; n = ipaddress.ip_interface('192.168.1.100/26').network; print('Network:', n); print('Mask:', n.netmask); print('Broadcast:', n.broadcast_address); print('Usable:', n.num_addresses - 2)"
```

```text
Network: 192.168.1.64/26
Mask: 255.255.255.192
Broadcast: 192.168.1.127
Usable: 62
```

### 3. Work out your own network

Find your address and mask as you did in [the last chapter](01-ipv4-addresses.md#try-it-yourself). Which subnet are you on, and how many devices could it hold?

## CIDR table

| CIDR | Subnet mask | Total addresses | Usable |
|---|---|---|---|
| `/8` | `255.0.0.0` | 16,777,216 | 16,777,214 |
| `/12` | `255.240.0.0` | 1,048,576 | 1,048,574 |
| `/16` | `255.255.0.0` | 65,536 | 65,534 |
| `/17` | `255.255.128.0` | 32,768 | 32,766 |
| `/18` | `255.255.192.0` | 16,384 | 16,382 |
| `/19` | `255.255.224.0` | 8,192 | 8,190 |
| `/20` | `255.255.240.0` | 4,096 | 4,094 |
| `/21` | `255.255.248.0` | 2,048 | 2,046 |
| `/22` | `255.255.252.0` | 1,024 | 1,022 |
| `/23` | `255.255.254.0` | 512 | 510 |
| `/24` | `255.255.255.0` | 256 | 254 |
| `/25` | `255.255.255.128` | 128 | 126 |
| `/26` | `255.255.255.192` | 64 | 62 |
| `/27` | `255.255.255.224` | 32 | 30 |
| `/28` | `255.255.255.240` | 16 | 14 |
| `/29` | `255.255.255.248` | 8 | 6 |
| `/30` | `255.255.255.252` | 4 | 2 |
| `/31` | `255.255.255.254` | 2 | 2 (special case) |
| `/32` | `255.255.255.255` | 1 | 1 (a single address) |

You don't need to memorise this. Remember that `/24` has 256 addresses, then **halve** for each step up and **double** for each step down.

A few you'll meet often:

| Written as | Means |
|---|---|
| `0.0.0.0/0` | Every address: "anywhere" |
| `10.0.0.0/8` | Every address starting with 10 |
| `203.0.113.80/32` | Exactly one address |

These appear all the time in firewall rules and cloud settings.

## Common misconceptions

**"A `/16` is smaller than a `/24`."**
It's 256 times larger. A smaller slash number means a bigger network.

**"The network address always ends in `.0`."**
Only when the last octet is all host bits. `192.168.1.64/26` is a network address too.

**"An address ending in `.0` or `.255` can never be used."**
In a network larger than `/24`, some can. In `172.16.48.0/20`, the address `172.16.50.0` is perfectly valid.

**"Subnets are a security barrier."**
They separate networks, but a router between them passes traffic by default. Blocking anything needs a firewall rule.

## Going deeper (optional)

<details>
<summary><b>What does the computer actually do with the mask?</b></summary>

<br/>

It compares the address and the mask bit by bit, and keeps a 1 only where **both** have a 1. This is called a bitwise **AND**. For the last octet of `192.168.1.100/26`:

```text
100  =  01100100
192  =  11000000
AND  =  01000000  =  64
```

The result is the network address, `192.168.1.64`. The computer does the same to the destination, using its own mask. If the results match, the destination is local.

</details>

<details>
<summary><b>Can subnets in one network be different sizes?</b></summary>

<br/>

Yes. It's called **VLSM** (variable-length subnet masking). You could split `192.168.1.0/24` into:

- `192.168.1.0/25` for 100 staff computers
- `192.168.1.128/26` for 50 phones
- `192.168.1.192/27` for 20 cameras
- `192.168.1.224/27` kept free

Start with the largest, and check that none of them overlap.

</details>

<details>
<summary><b>Why does /31 have two usable addresses?</b></summary>

<br/>

A cable directly joining two routers has exactly two ends. Nobody else is there, so a broadcast address would be pointless. A special rule lets both addresses of a `/31` be used, instead of wasting half of a `/30`.

</details>

<details>
<summary><b>Do cloud providers follow the "minus 2" rule?</b></summary>

<br/>

They often reserve more. AWS, for example, keeps five addresses in every subnet for its own services, so a `/24` has 251 usable addresses there instead of 254. Check your provider's documentation when planning small subnets.

</details>

## Key terms

| Term | Meaning |
|---|---|
| **Subnet** | A smaller network made from part of a larger one |
| **CIDR notation** | Writing the size of the network part after a slash, as in `/24` |
| **Prefix length** | The slash number: how many bits are the network part |
| **Subnet mask** | The same information written like an address, as in `255.255.255.0` |
| **Network address** | The first address, which names the subnet |
| **Broadcast address** | The last address, which reaches every device in the subnet |
| **Block size** | How far apart the subnets start |

## Summary

- `/24` means that the first **24 bits** are the network part.
- A **bigger** slash number means a **smaller** network.
- Usable addresses = 2^(32 − slash number) − 2.
- To find a subnet: get the **block size** (256 minus the mask's number), then find the block you're in.
- Two devices are on the same network only if their **network addresses** match. You need the slash number to know.

## Quiz

**1. How many usable addresses does a `/28` have?**

<details>
<summary>Show answer</summary>

<br/>

**14.** 32 − 28 = 4 host bits, and 2⁴ − 2 = 14.

</details>

**2. What are the network and broadcast addresses for `192.168.5.75/27`?**

<details>
<summary>Show answer</summary>

<br/>

The block size is 256 − 224 = 32, and the blocks start at 0, 32, **64** and 96. So the network is **`192.168.5.64`** and the broadcast address is **`192.168.5.95`**.

</details>

**3. You need a subnet for 100 devices. What's the smallest that fits?**

<details>
<summary>Show answer</summary>

<br/>

A **`/25`**, with 126 usable addresses. A `/26` has only 62.

</details>

**4. Are `10.1.1.5/16` and `10.1.200.5/16` on the same network?**

<details>
<summary>Show answer</summary>

<br/>

**Yes.** With `/16`, only the first two numbers are the network part, and both have `10.1`.

</details>

**5. A firewall rule allows traffic from `0.0.0.0/0`. Who does that include?**

<details>
<summary>Show answer</summary>

<br/>

**Everyone**, at least over IPv4. No bits have to match, so every address does.

</details>

---

**Previous:** [IPv4 addresses](01-ipv4-addresses.md) · [Contents](../README.md#contents) · **Next:** [Routing](03-routing.md)

# Cloud networking

[Home](../README.md) › [Part 6: Real world](README.md) › Chapter 4

**In this chapter you'll learn:**

- how the ideas from earlier chapters appear in the cloud
- what makes a subnet public or private
- how to plan a simple, safe cloud network
- which mistakes cause the most trouble

**Helpful to know first:** [subnets](../03-internet-layer/02-subnetting-and-cidr.md), [routing tables](../03-internet-layer/03-routing.md), [NAT](../03-internet-layer/05-nat.md), [firewalls](01-firewalls-and-vpns.md) and [load balancers](02-proxies-load-balancers-and-cdns.md). This chapter brings them all together.

## The problem

In the past, starting a new online service meant buying servers, switches and routers, and waiting weeks for them to arrive.

With a **cloud provider**, such as Amazon Web Services (AWS), Microsoft Azure or Google Cloud, you rent computers by the hour in someone else's data centre. But you share that data centre with thousands of other customers. You still need:

1. a **private network** of your own that nobody else can see into
2. control over **what's reachable** from the internet
3. a way to **survive** when part of the data centre fails

## An everyday analogy

Renting in the cloud is like renting a floor in a large office tower:

- The building's owner looks after the structure, power and lifts.
- Your floor is locked, and other tenants can't get in.
- You decide where to put the walls, which rooms visitors may enter, and who gets a key.

**Where the analogy breaks down:** moving a wall takes builders and weeks. In the cloud, you can create an entire network in seconds. You can also expose it to the whole world just as quickly, by accident.

## Your own private network

A **virtual network** is a private network inside the cloud. AWS and Google call it a **VPC** (virtual private cloud), and Azure calls it a **VNet**. You choose its address range, almost always a [private one](../03-internet-layer/01-ipv4-addresses.md), and divide it into subnets.

![The internet connects through an internet gateway to a load balancer in a public subnet, which passes requests to app servers in a private subnet. The app servers use a database, and reach the internet through a NAT gateway.](images/04-cloud-networking-vpc.svg)

You already know every part of this picture:

| Part | What it is | Chapter |
|---|---|---|
| **Virtual network** | A large private address range, here `10.0.0.0/16` | [IPv4 addresses](../03-internet-layer/01-ipv4-addresses.md) |
| **Subnets** | Smaller pieces of it | [Subnetting](../03-internet-layer/02-subnetting-and-cidr.md) |
| **Route tables** | Where to send packets | [Routing](../03-internet-layer/03-routing.md) |
| **Internet gateway** | The connection to the internet | [Routing](../03-internet-layer/03-routing.md) |
| **NAT gateway** | Lets private servers call out, but not be called | [NAT](../03-internet-layer/05-nat.md) |
| **Load balancer** | Shares requests between app servers | [Load balancers](02-proxies-load-balancers-and-cdns.md) |

These notes use general names. The details differ between providers, so check the documentation of the one you use.

### What makes a subnet public?

It isn't a special type of subnet. On AWS, for example, the difference is one line in its **route table**:

| Subnet | Route for `0.0.0.0/0` | Result |
|---|---|---|
| **Public** | Internet gateway | Can be reached from the internet, if a machine also has a public address |
| **Private** | NAT gateway, or no route at all | Can't be reached from the internet |

A good rule: put as **little as possible** in public subnets. Usually that's just the load balancer and the NAT gateway. Databases always belong in private ones.

## Cloud firewalls

Instead of one firewall at the edge, cloud providers let you put rules around **each machine**. On AWS, these are called **security groups**. Azure has network security groups, and Google has VPC firewall rules.

On AWS, there's a second kind, too:

| | Security group | Network ACL |
|---|---|---|
| **Protects** | Individual machines | A whole subnet |
| **Remembers connections** | Yes (stateful) | No (stateless) |
| **Rules** | Allow only | Allow and deny |

The clever part is that a rule can refer to **another group** instead of an address: "the database accepts connections from anything in the app group". When you add a tenth app server, no rules have to change.

## Regions and zones

Cloud providers divide the world into **regions**, such as Mumbai or Frankfurt. Each region usually has several **availability zones**: separate data centres, close enough to be fast, but far enough apart that a fire or power cut shouldn't affect them all.

![A region with zone A and zone B. Each has its own data centres, a public subnet and a private subnet.](images/04-cloud-networking-zones.svg)

- Spread servers over at least **two zones**, with a load balancer in front, to survive the loss of one.
- Choose a **region** close to your users, and check the rules on where their data may be kept.

## A worked example: planning a network

You're setting up a web shop on AWS, with a load balancer, app servers and a database, in two zones.

**Step 1: choose the ranges.** Start with `10.0.0.0/16`, which has room for 256 subnets of size `/24`.

| Subnet | Zone A | Zone B |
|---|---|---|
| Public (load balancer) | `10.0.1.0/24` | `10.0.2.0/24` |
| Private (app servers) | `10.0.11.0/24` | `10.0.12.0/24` |
| Private (database) | `10.0.21.0/24` | `10.0.22.0/24` |

The gaps between the numbers leave room for later, and make each address easy to recognise. A `/24` has 256 addresses, but AWS and Azure both keep **five** in every subnet for themselves, so 251 are left.

**Step 2: write the firewall rules.** Allow only what each layer needs:

| Group | Accepts | From |
|---|---|---|
| Load balancer | TCP 443 | Anywhere (`0.0.0.0/0`) |
| App servers | TCP 8080 | The load balancer's group |
| Database | TCP 5432 | The app servers' group |

**Step 3: follow a request.**

```mermaid
sequenceDiagram
    participant V as Visitor
    participant L as Load balancer<br/>(public)
    participant A as App server<br/>(private)
    participant D as Database<br/>(private)
    V->>L: HTTPS, port 443
    L->>A: HTTP, port 8080
    A->>D: Query, port 5432
    D->>A: Result
    A->>L: Page
    L->>V: Page
```

**Step 4: think like an attacker.** Suppose someone breaks into an app server. They can reach the database on port 5432, but nothing else, and they can't get to the database from the internet at all. Each layer limits the damage.

## Common and expensive mistakes

| Mistake | Why it hurts | Do this instead |
|---|---|---|
| Opening SSH or a database to `0.0.0.0/0` | Automated scans find it quickly | Allow only known addresses, or use the provider's secure sign-in service |
| **Overlapping ranges** | Two networks that both use `10.0.0.0/16` can't easily be joined | Plan the ranges for your whole company first |
| Subnets that are too small | They're hard or impossible to enlarge later | Leave plenty of room, since private addresses are free |
| Everything in one zone | One failure takes down the entire service | Use at least two |
| Forgetting the cost of traffic | Data leaving the cloud, or passing through a NAT gateway, is often charged | Check the prices, and keep heavy traffic inside |

## Try it yourself

You don't need a cloud account for these.

### 1. Check for overlapping networks

A company has these three networks and wants to connect them all. Which two would clash?

1. `10.0.0.0/16`
2. `10.1.0.0/16`
3. `10.0.128.0/20`

If you have Python 3, you can check:

```bash
python3 -c "import ipaddress as ip; print(ip.ip_network('10.0.0.0/16').overlaps(ip.ip_network('10.0.128.0/20')))"
```

<details>
<summary>Show answer</summary>

<br/>

**1 and 3.** `10.0.128.0/20` covers `10.0.128.0` to `10.0.143.255`, which is inside `10.0.0.0/16`. The command prints `True`.

</details>

### 2. Find the mistakes

What's wrong with these firewall rules?

| Group | Accepts | From |
|---|---|---|
| Load balancer | TCP 443 | `0.0.0.0/0` |
| App servers | TCP 22 | `0.0.0.0/0` |
| App servers | TCP 8080 | The load balancer's group |
| Database | TCP 5432 | `10.0.0.0/16` |

<details>
<summary>Show answer</summary>

<br/>

1. **SSH (port 22) is allowed from anywhere.** Even if the app servers are in a private subnet today, this becomes dangerous as soon as something changes.
2. **The database accepts the entire network.** Only the app servers need it, so the rule should name their group.

The other two rules are fine.

</details>

### 3. Why can't it connect?

An app server in a private subnet can't download updates from the internet. List the things you'd check, in order.

<details>
<summary>Show answer</summary>

<br/>

1. Does the private subnet's **route table** have a `0.0.0.0/0` route to a NAT gateway?
2. Is the NAT gateway in a **public** subnet, with a route to the internet gateway?
3. Do the server's firewall rules allow **outgoing** traffic?
4. If there's a stateless network ACL, does it allow the **replies** to come back in?
5. Does **DNS** work on the server?

</details>

## Common misconceptions

**"The cloud provider takes care of security."**
They protect the buildings, hardware and basic systems. **You** are responsible for your settings, your data and who has access. This is called the **shared responsibility model**.

**"A private subnet is completely safe."**
It can't be reached directly from the internet, but an attacker who gets into another machine in your network may be able to reach it.

**"Cloud networks work completely differently."**
The ideas are the same ones you've learned: addresses, routes, NAT and firewalls. They're set up with software instead of cables.

**"Being in the cloud means it never goes down."**
Zones and even entire regions do fail now and then. Staying online is something you have to design for.

## Going deeper (optional)

<details>
<summary><b>How do you connect a cloud network to an office, or to another one?</b></summary>

<br/>

- A **site-to-site VPN** crosses the internet through an encrypted tunnel. It's quick to set up.
- A **dedicated line** is a private connection to the provider. It's faster and steadier, but costs more and takes longer.
- **Peering** joins two virtual networks directly.
- A **transit gateway**, or hub, joins many networks at a central point, so you don't have to connect each one to all the others.

All of them need address ranges that don't overlap.

</details>

<details>
<summary><b>How does networking work with containers and Kubernetes?</b></summary>

<br/>

A **container** packages a program with what it needs to run. **Kubernetes** runs large numbers of them across many machines, in groups called **pods**.

Each pod gets its own IP address, but pods come and go all the time, so nobody should rely on those. Instead, a **Service** gives a group of pods one steady name and address, and works as a small load balancer. An **Ingress** is a reverse proxy that brings in web traffic from outside.

The names are new, but the ideas are the ones you know: DNS, load balancing and routing.

</details>

<details>
<summary><b>Why is 169.254.169.254 special?</b></summary>

<br/>

On most clouds, a machine can ask this [link-local](../03-internet-layer/01-ipv4-addresses.md) address about itself. The answers can include temporary **passwords and keys** for the cloud account.

That makes it a target. If a web application can be tricked into fetching any address that a visitor gives it, an attacker can make it fetch those keys. The trick is called **SSRF** (server-side request forgery). Providers now offer a safer version of the service that needs a special token first. Use it, and give each machine only the permissions it needs.

</details>

## Key terms

| Term | Meaning |
|---|---|
| **VPC** or **VNet** | Your own private network in the cloud |
| **Public subnet** | A subnet with a route to the internet gateway |
| **Private subnet** | A subnet that can't be reached from the internet |
| **Internet gateway** | Connects a virtual network to the internet |
| **NAT gateway** | Lets private machines start connections to the internet |
| **Security group** | Stateful firewall rules around individual machines |
| **Region** | A geographic area with cloud data centres |
| **Availability zone** | A separate data centre, or group of them, within a region |
| **Shared responsibility** | The provider secures the cloud, and you secure what you put in it |

## Summary

- A cloud network uses **the same ideas** as any other: subnets, routes, NAT and firewalls.
- What makes a subnet **public** is its route to the internet gateway.
- Keep databases and app servers **private**, with only the load balancer facing the internet.
- Use **at least two zones**, and plan address ranges that don't **overlap**.
- Never open management ports or databases to `0.0.0.0/0`.

## Quiz

**1. What's the difference between an internet gateway and a NAT gateway?**

<details>
<summary>Show answer</summary>

<br/>

An **internet gateway** allows connections in **both** directions. A **NAT gateway** only lets private machines start connections **outwards**.

</details>

**2. You add five new app servers. Why might the database's firewall rule not need to change?**

<details>
<summary>Show answer</summary>

<br/>

The rule allows the app servers' **security group**, not particular addresses. New servers in that group are included automatically.

</details>

**3. A company's office uses `10.0.0.0/16`, and so does its new cloud network. What problem will it have?**

<details>
<summary>Show answer</summary>

<br/>

The ranges **overlap**, so when the two are connected, a router can't tell which side an address such as `10.0.5.9` is on.

</details>

**4. Your website runs on two servers in the same zone. Is it protected if that zone loses power?**

<details>
<summary>Show answer</summary>

<br/>

**No.** Both servers would go down together. Put them in **different** zones.

</details>

---

**Previous:** [Common attacks](03-common-attacks.md) · [Contents](../README.md#contents) · **Next:** [Command-line tools](../07-hands-on/01-command-line-tools.md)

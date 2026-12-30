# UDP

[Home](../README.md) › [Part 4: Transport](README.md) › Chapter 2

**In this chapter you'll learn:**

- what UDP does, and what it deliberately leaves out
- why losing data can be better than waiting for it
- which apps use UDP, and why
- how to send a UDP message yourself

**Helpful to know first:** what ports are, from [Ports and sockets](01-ports-and-sockets.md), and that networks sometimes lose packets, from [Networks and packets](../01-foundations/02-networks-and-packets.md).

## The problem

Programs need a way to send data to each other across a network that may lose, reorder or repeat packets.

One answer is to hide all those problems. That's what **TCP** does, but it takes time: it sets up a connection first, and stops to recover anything that goes missing.

For some jobs, that's the wrong trade:

- In a **voice call**, a word that arrives two seconds late is useless.
- For a **tiny question** with a tiny answer, setting up a connection takes longer than the question itself.

These need something simpler: just send it.

## An everyday analogy

**TCP is like a phone call.** You connect first, and if you miss something, you say "sorry, could you repeat that?"

**UDP is like shouting to a friend across a noisy street.** You just say it. There's no connection, and you don't know whether they heard. If it matters, they'll shout back.

**Where the analogy breaks down:** when you shout, everyone nearby hears it. A UDP message normally goes to a single address and port, just like TCP.

## How UDP works

**UDP** stands for User Datagram Protocol. Each message is a **datagram**, and each one stands alone. The entire process is:

1. The program hands over some data.
2. UDP adds a small header.
3. It's sent.

There's no handshake, no "did you get that?" and no closing.

![The UDP header has four fields and is 8 bytes long. The TCP header has many more, and is at least 20 bytes long.](images/02-udp-headers.svg)

UDP adds just two things to plain IP:

- **ports**, so the data reaches the right program
- a **checksum**, so damaged datagrams can be thrown away

### What each one gives you

| | TCP | UDP |
|---|---|---|
| Sets up a connection first | Yes | No |
| Resends lost data | Yes | No |
| Keeps data in order | Yes | No |
| Slows down when the network is busy | Yes | No |
| Keeps messages separate | No, it's one stream of bytes | Yes, each datagram stays whole |
| Smallest header | 20 bytes | 8 bytes |

UDP isn't "broken TCP". It leaves these things out on purpose, so that each app can decide which ones it needs and add them itself.

## When late is worse than lost

In a voice call, sound is cut into pieces of about 20 milliseconds and sent as it's spoken. Suppose piece 3 is lost:

![With UDP, piece 3 is missing but the rest arrive on time. With TCP, pieces 3 to 6 all arrive late, after piece 3 has been sent again.](images/02-udp-lost-packet.svg)

With UDP, you miss 20 ms of sound, which the app can usually hide. With TCP, everything after piece 3 has to **wait** until it has been sent again, because TCP insists on delivering data in order. This is called **head-of-line blocking**, and on a call you'd hear it as a pause.

## Who uses UDP?

| Use | Why UDP suits it |
|---|---|
| **DNS** lookups | One small question, one small answer. If there's no reply, just ask again |
| **Voice and video calls** | Being on time matters more than being perfect |
| **Online games** | A player's position from half a second ago is no longer useful |
| **DHCP** | The device has no address yet, so it couldn't open a TCP connection |
| **NTP** (setting the clock) | Small messages, where delays would spoil the result |
| **HTTP/3** | Uses UDP as a base for **QUIC**, which adds its own reliability |

Watching a film online usually uses TCP or QUIC, not plain UDP. The app loads ahead by several seconds, so there's time to recover lost data.

## A worked example: a DNS lookup

Compare the same small question over UDP and TCP, with a DNS server 20 ms away and back:

```mermaid
sequenceDiagram
    participant C as Your<br/>computer
    participant D as DNS<br/>server
    Note over C,D: UDP: 1 round trip
    C->>D: Where is example.com?
    D->>C: 203.0.113.80
    Note over C,D: TCP: 2 round trips
    C->>D: SYN
    D->>C: SYN-ACK
    C->>D: ACK, and where is example.com?
    D->>C: 203.0.113.80
```

| | UDP | TCP |
|---|---|---|
| Round trips | 1 | 2 |
| Time | 20 ms | 40 ms |
| Packets | 2 | At least 4, plus closing the connection |

DNS lookups happen before almost everything you do online, so the difference adds up.

**What if the UDP question gets lost?** The DNS software waits a moment, then asks again. The reliability comes from the **app**, not from UDP.

**How much data does a voice call need?** Take one common format, with 50 pieces of sound per second and 160 bytes in each. Every piece also carries 12 bytes added by the call software, 8 for UDP and 20 for IPv4:

> 160 + 12 + 8 + 20 = 200 bytes, and 200 × 50 × 8 = **80,000 bits per second** in each direction

That's only 0.08 Mbps, which is why calls depend on steady timing far more than on bandwidth.

## Try it yourself

### 1. Send a message with UDP

You need two terminal windows on macOS or Linux. `nc` (netcat) sends and receives raw data. In the first window, listen on UDP port 9999:

```bash
nc -u -l 9999
```

Some Linux versions of `nc` need `nc -u -l -p 9999` instead. In the second window, type this, then a message, then press Enter:

```bash
nc -u 127.0.0.1 9999
```

Your message should appear in the first window. Press `Ctrl+C` in both to stop.

### 2. Send to nobody

Now send a message to a port where nothing is listening:

```bash
echo "anyone there?" | nc -u -w 1 127.0.0.1 9998
```

You'll probably see **no error at all**. With TCP, the connection would have been refused. UDP sent the message and finished, without knowing whether anybody received it.

### 3. Watch a DNS lookup

In the first window, start a capture:

```bash
sudo tcpdump -i any -n 'udp port 53'
```

In the second, look up a name:

```bash
nslookup example.com
```

The capture should include something like this sample:

```text
IP 192.168.1.20.54321 > 192.168.1.1.53: 6699+ A? example.com. (29)
IP 192.168.1.1.53 > 192.168.1.20.54321: 6699 1/0/0 A 203.0.113.80 (45)
```

There's one packet each way and no handshake. `A?` means "what is the IPv4 address?", and `6699` is a number that matches the answer to the question. Many computers and browsers now encrypt their DNS lookups, so you may see less than you expect.

On Windows, use Wireshark with the display filter `udp.port == 53`.

## Common misconceptions

**"UDP is faster than TCP."**
Packets travel at the same speed. UDP avoids the **waiting**: no handshake, and no pause when something is lost. For a large download, TCP is often just as fast.

**"UDP is unreliable, so it loses a lot of data."**
On a good network, nearly everything arrives. "Unreliable" only means that UDP doesn't promise it.

**"Apps that use UDP don't care about lost data."**
Many do, and handle it in their own way, by asking again or adding spare data.

**"UDP means no security."**
Encryption can run on top of UDP too. QUIC is always encrypted, and so are most modern video calls.

## Going deeper (optional)

<details>
<summary><b>If UDP is so simple, why not use IP directly?</b></summary>

<br/>

IP has no ports. Without them, the operating system wouldn't know which program a packet was for, and only one program could use the network at a time. NAT also depends on ports to let many devices share one address.

UDP is close to the smallest useful layer you can add on top of IP.

</details>

<details>
<summary><b>What is QUIC, and why was it built on UDP?</b></summary>

<br/>

QUIC is a modern alternative to TCP, and is used by HTTP/3. It provides reliable, ordered and encrypted delivery, and sets up faster.

In theory, it could have been a brand-new protocol next to TCP and UDP. In practice, many routers and firewalls drop anything they don't recognise. Building on UDP lets QUIC pass through existing networks, and be updated along with the app, without waiting for new operating systems.

</details>

<details>
<summary><b>How is UDP misused in attacks?</b></summary>

<br/>

With no handshake, a server can't be sure that a UDP request really came from the address written on it. In an **amplification attack**, someone sends small requests with the victim's address as the sender. The servers send their much larger replies to the victim, who is flooded with traffic.

Defences include not running open DNS servers, limiting how many replies are sent, and ISPs blocking packets with false source addresses.

</details>

## Key terms

| Term | Meaning |
|---|---|
| **UDP** | A simple way to send separate messages, with no promise of delivery |
| **Datagram** | One UDP message |
| **Connectionless** | Sending without setting anything up first |
| **Checksum** | A number used to detect damaged data |
| **Head-of-line blocking** | When one missing piece holds up everything behind it |
| **QUIC** | A reliable, encrypted protocol built on top of UDP |

## Summary

- UDP sends **separate messages** with no handshake, no resending and no ordering.
- It adds only **ports** and a **checksum** to IP, using an 8-byte header.
- It suits **small questions** and **live** data, where waiting is worse than losing a little.
- If an app needs reliability over UDP, the **app** has to provide it.

## Quiz

**1. Name two things that TCP does and UDP doesn't.**

<details>
<summary>Show answer</summary>

<br/>

Any two of these: set up a connection, resend lost data, keep data in order, and slow down when the network is busy.

</details>

**2. Why is UDP a good choice for a live video call?**

<details>
<summary>Show answer</summary>

<br/>

Late sound or video is **useless**. It's better to skip a lost piece than to make everything after it wait.

</details>

**3. You send a UDP message and get no error. Does that mean it arrived?**

<details>
<summary>Show answer</summary>

<br/>

**No.** UDP doesn't tell you either way. You only know if the other program replies.

</details>

**4. Which would you use to send a 2 GB file, and why?**

<details>
<summary>Show answer</summary>

<br/>

**TCP**, or something reliable such as QUIC. Every byte must arrive, and in the right order.

</details>

---

**Previous:** [Ports and sockets](01-ports-and-sockets.md) · [Contents](../README.md#contents) · **Next:** [The TCP handshake](03-tcp-handshake.md)

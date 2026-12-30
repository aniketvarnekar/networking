# tcpdump and Wireshark

[Home](../README.md) › [Part 7: Hands-on](README.md) › Chapter 2

**In this chapter you'll learn:**

- how to capture packets, and show only the ones you need
- how to read a complete web visit, packet by packet
- how to find your way around Wireshark
- how to recognise common problems in a capture

**Helpful to know first:** [ARP](../02-local-network/03-arp.md), the [TCP handshake](../04-transport/03-tcp-handshake.md) and [DNS](../05-application/01-dns.md). You'll see all three in action.

## The problem

Other tools tell you **that** something failed. Sometimes you need to know **exactly what happened**: did the request leave your computer? Did a reply come back? What did it say?

A **packet capture** records every packet as it passes, so there's nothing to guess.

## An everyday analogy

When something goes missing in a shop, you can ask everyone what they remember, or you can watch the **security camera** recording. A capture is that recording.

**Where the analogy breaks down:** a camera sees everything in the room. A capture only sees packets that pass **your own computer**. On a switch, you won't see conversations between other devices.

> [!IMPORTANT]
> Captures can contain passwords, cookies and private messages. Only capture on your own devices, or on networks where you have permission. Look through a capture file before you share it with anyone.

## Two tools, one file format

| | tcpdump | Wireshark |
|---|---|---|
| **Works in** | The terminal | A window with menus and colours |
| **Best for** | Servers, and quick checks | Exploring in detail |
| **Runs on** | macOS (included), Linux (easy to install) | macOS, Linux, Windows |

Both can read and write the same files, usually ending in `.pcap`. A common way to work is to capture with `tcpdump` on a server, then open the file in Wireshark on your laptop.

## tcpdump: the options you need

```bash
sudo tcpdump -i any -n 'tcp port 443 and host example.com'
```

| Option | Meaning |
|---|---|
| `-i any` | Listen on all interfaces, or name one, such as `-i en0` |
| `-n` | Show addresses instead of looking up names |
| `-c 20` | Stop after 20 packets |
| `-e` | Show MAC addresses too |
| `-A` | Show the contents as text |
| `-w file.pcap` | Save to a file instead of showing it |
| `-r file.pcap` | Read from a file |

### Capture filters

Without a filter, you'd drown in packets. The part in quotes says what to keep:

| Filter | Keeps |
|---|---|
| `host 203.0.113.80` | Anything to or from that address |
| `tcp port 80` | TCP traffic on port 80 |
| `udp port 53` | DNS |
| `arp` | ARP |
| `net 192.168.1.0/24` | Anything to or from that network |
| `tcp port 80 and not host 192.168.1.5` | Combined with `and`, `or` and `not` |
| `tcp[tcpflags] & tcp-rst != 0` | Only packets with the RST flag |

## A worked example: a complete web visit

You don't need administrator rights, or even a network, for this one. The file [`web-visit.pcap`](samples/web-visit.pcap) contains one small visit to a website. Download it, or open a terminal in the `07-hands-on/samples` folder, and run:

```bash
tcpdump -n -r web-visit.pcap
```

You'll see 14 packets. The times depend on your time zone. Here they are, slightly shortened:

```text
 1  ARP, Request who-has 192.168.1.1 tell 192.168.1.20
 2  ARP, Reply 192.168.1.1 is-at a4:b1:c1:00:00:01
 3  192.168.1.20.54321 > 192.168.1.1.53: A? www.example.com.
 4  192.168.1.1.53 > 192.168.1.20.54321: A 203.0.113.80
 5  192.168.1.20.52814 > 203.0.113.80.80: Flags [S], seq 2841907345
 6  203.0.113.80.80 > 192.168.1.20.52814: Flags [S.], seq 1190453872, ack 2841907346
 7  192.168.1.20.52814 > 203.0.113.80.80: Flags [.], ack 1
 8  192.168.1.20.52814 > 203.0.113.80.80: Flags [P.], length 79: GET / HTTP/1.1
 9  203.0.113.80.80 > 192.168.1.20.52814: Flags [.], ack 80
10  203.0.113.80.80 > 192.168.1.20.52814: Flags [P.], length 176: HTTP/1.1 200 OK
11  192.168.1.20.52814 > 203.0.113.80.80: Flags [.], ack 177
12  192.168.1.20.52814 > 203.0.113.80.80: Flags [F.], seq 80, ack 177
13  203.0.113.80.80 > 192.168.1.20.52814: Flags [F.], seq 177, ack 81
14  192.168.1.20.52814 > 203.0.113.80.80: Flags [.], ack 178
```

| Packets | What's happening | Chapter |
|---|---|---|
| 1 and 2 | The laptop asks for the router's MAC address | [ARP](../02-local-network/03-arp.md) |
| 3 and 4 | It asks the router for the website's address | [DNS](../05-application/01-dns.md) |
| 5 to 7 | The three-way handshake | [TCP handshake](../04-transport/03-tcp-handshake.md) |
| 8 to 11 | The request, the page, and an ACK for each | [HTTP](../05-application/02-http.md) |
| 12 to 14 | Both sides close the connection | [TCP handshake](../04-transport/03-tcp-handshake.md#closing-the-connection) |

After the first two TCP packets, `tcpdump` shows simple numbers that count from the start of the connection. That's why packet 7 says `ack 1`, and not a number in the billions. Add `-S` to see the real ones.

**Why is the page readable?** Because this visit uses plain HTTP. See it for yourself:

```bash
tcpdump -n -A -r web-visit.pcap 'tcp port 80 and greater 200'
```

`greater 200` keeps only packets of at least 200 bytes, which leaves just the page. With HTTPS, you'd see scrambled data instead.

## Finding your way around Wireshark

[Download Wireshark](https://www.wireshark.org/), then choose **File → Open** and open `web-visit.pcap`.

![The Wireshark window: a display filter at the top, then the packet list, the packet details with one line per layer, and the raw bytes.](images/02-tcpdump-and-wireshark-window.svg)

1. Click a packet in the **list**.
2. In the **details**, open the layers one by one. You're looking at [encapsulation](../01-foundations/03-layers-and-encapsulation.md).
3. Click on a field, and Wireshark marks the matching **bytes** at the bottom.

Two features save a lot of time:

- **Right-click a packet → Follow → TCP Stream** shows the entire conversation as readable text.
- **Statistics → Flow Graph** draws the conversation with arrows, much like the diagrams in these notes.

### Display filters

Wireshark's display filters hide packets without deleting them. They're written **differently** from tcpdump's:

| To see | tcpdump | Wireshark display filter |
|---|---|---|
| One address | `host 203.0.113.80` | `ip.addr == 203.0.113.80` |
| A TCP port | `tcp port 80` | `tcp.port == 80` |
| DNS | `udp port 53` | `dns` |
| Web requests | (not simple) | `http.request` |
| Resets | `tcp[tcpflags] & tcp-rst != 0` | `tcp.flags.reset == 1` |
| Data sent again | (not possible) | `tcp.analysis.retransmission` |

## What problems look like

| You see | It probably means |
|---|---|
| `[S]`, `[S]`, `[S]` with nothing coming back | Nobody is answering: a firewall, or a wrong address |
| `[S]`, then `[R.]` straight away | The port is closed: "connection refused" |
| The handshake works, then nothing after the request | The server accepted the connection, but the program is stuck |
| The same `seq` with data, sent several times | Packets are being lost |
| ARP requests with no reply | That device isn't on the local network |
| DNS questions with no answers | The resolver can't be reached |

## Try it yourself

### 1. Solve the mystery

The file [`three-connections.pcap`](samples/three-connections.pcap) contains three attempts to connect. One works, one is refused and one gets no answer. Without looking at the solution, find out which is which:

```bash
tcpdump -n -r three-connections.pcap
```

Then answer these:

1. Which address and port did each attempt go to?
2. How many times did the computer try the one that never answered, and how long did it wait between tries?
3. How would you show **only** the refused one?

<details>
<summary>Show answers</summary>

<br/>

| Attempt | Result | How you can tell |
|---|---|---|
| `203.0.113.80` port 80 | Worked | `[S]`, `[S.]`, `[.]`, followed by data |
| `203.0.113.80` port 8080 | Refused | `[S]`, then `[R.]` |
| `198.51.100.99` port 443 | No answer | `[S]` again and again, with nothing back |

It tried **4 times**, waiting about 1, 2 and then 4 seconds. The gap doubles each time.

To show only the refused one, use `tcpdump -n -r three-connections.pcap 'port 8080'`. To find any reset, use `'tcp[tcpflags] & tcp-rst != 0'`.

Notice that the first two went to the **same server**. So the server was up, and just had nothing listening on port 8080.

</details>

### 2. Capture your own visit

In one terminal window, start saving to a file:

```bash
sudo tcpdump -i any -n -w my-visit.pcap 'udp port 53 or tcp port 80'
```

In another, run `curl -4 http://example.com`. Go back to the first window and press `Ctrl+C`. Then read your file:

```bash
tcpdump -n -r my-visit.pcap
```

Can you find the DNS question, the handshake, the request and the close? You may see other programs' DNS questions too. If the DNS part is missing, your computer may have had the answer saved, or it encrypts its DNS lookups.

### 3. Compare HTTP and HTTPS

Repeat step 2 with `tcp port 443` and `https://example.com`, saving to a different file. Read it with `-A`. The handshake looks the same, but can you find the page's text? You may still spot the website's name near the beginning, as explained in [TLS and HTTPS](../05-application/03-tls-and-https.md#what-https-hides-and-what-it-doesnt).

## Common misconceptions

**"With Wireshark, I can see everything on the network."**
On a switched network, you see your own traffic plus broadcasts and some multicasts. On modern Wi-Fi, other people's traffic is encrypted.

**"Capturing changes the traffic."**
It only makes copies. Nothing is blocked or altered.

**"HTTPS makes captures useless."**
You can't read the contents, but you still see addresses, ports, timing, resets and lost packets. That's enough to solve many problems.

**"A few retransmissions mean that something is broken."**
Some are normal. Look for a high share of them, or long gaps.

## Going deeper (optional)

<details>
<summary><b>Can I read my own HTTPS traffic?</b></summary>

<br/>

Yes. Some browsers can write their session keys to a file, if you start them with a setting called `SSLKEYLOGFILE`. You can then give that file to Wireshark, and it will show the decrypted data.

It's very useful for developers. Delete the file afterwards, because anyone who has it can read those recorded sessions.

</details>

<details>
<summary><b>How do I capture on a server and look at it on my laptop?</b></summary>

<br/>

Save a file on the server, then copy it over SSH:

```bash
ssh asha@server.example.com 'sudo tcpdump -i any -c 1000 -w /tmp/server.pcap "tcp port 443"'
scp asha@server.example.com:/tmp/server.pcap .
```

The `-c 1000` makes sure that it stops by itself. A capture left running on a busy server can fill up the disk. If `sudo` needs a password there, sign in first and run the command directly.

Capturing at **both ends** at the same time is a powerful trick: if a packet leaves one side and never arrives at the other, something in between dropped it.

</details>

## Key terms

| Term | Meaning |
|---|---|
| **Packet capture** | A recording of packets |
| **pcap** | The usual file format for captures |
| **Capture filter** | Decides which packets are recorded |
| **Display filter** | Decides which recorded packets Wireshark shows |
| **Follow stream** | Showing one conversation as readable text |

## Summary

- A capture shows **exactly** what was sent and received, so you don't have to guess.
- Use `tcpdump` for quick checks and servers, and **Wireshark** to explore.
- Always use a **filter**, and save to a file if you want to look more closely.
- Repeated `[S]` means **no answer**, and `[S]` followed by `[R.]` means **refused**.
- Captures can contain **private data**, so handle them with care.

## Quiz

**1. What does `Flags [S.]` mean?**

<details>
<summary>Show answer</summary>

<br/>

SYN and ACK are both set. It's the **second step** of the handshake.

</details>

**2. Which tcpdump filter shows only DNS traffic?**

<details>
<summary>Show answer</summary>

<br/>

**`udp port 53`**, or `port 53` to include DNS over TCP as well.

</details>

**3. You capture on your laptop and see a SYN go out four times, with nothing coming back. Is the problem more likely on your laptop, or further away?**

<details>
<summary>Show answer</summary>

<br/>

**Further away.** The packets are leaving your laptop, so something along the path, or the server itself, is dropping them. A capture on the server would show whether they arrive.

</details>

---

**Previous:** [Command-line tools](01-command-line-tools.md) · [Contents](../README.md#contents) · **Next:** [Troubleshooting](03-troubleshooting.md)

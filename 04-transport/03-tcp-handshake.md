# The TCP handshake

[Home](../README.md) › [Part 4: Transport](README.md) › Chapter 3

**In this chapter you'll learn:**

- why two computers exchange messages before sending any real data
- what SYN, SYN-ACK and ACK mean
- how sequence numbers work, using real arithmetic
- what "connection refused" and "connection timed out" are telling you
- how to watch a handshake happen on your own computer

**Helpful to know first:** data crosses a network in small chunks called **packets**. An **IP address** identifies a computer, and a **port** number identifies a program on it. A web server usually listens on port 80 (HTTP) or 443 (HTTPS).

## The problem

You want to load a web page. Your computer knows the server's IP address, so why not just start sending?

Because the network underneath makes very few promises. Packets can:

- get **lost** on the way
- arrive **out of order**
- arrive **twice**
- be sent to a computer that is **switched off** or not listening

**TCP** (Transmission Control Protocol) hides those problems, so programs see a clean, ordered stream of bytes. To do that, it numbers every byte it sends. Before any data moves, the two sides need to settle three things:

1. Is the other side there, and willing to talk?
2. What number will each side start counting from?
3. Which optional features do both sides support?

The **three-way handshake** settles all three, using just three small messages.

## An everyday analogy

Think of the start of a phone call on a bad line:

> **You:** "Hello, can you hear me?"
>
> **Friend:** "Yes, I can hear you. Can you hear me?"
>
> **You:** "Yes. So, about Saturday..."

After those three lines, both of you know that the line works **in both directions**. Two lines wouldn't be enough: your friend would never find out whether you heard their reply.

**Where the analogy breaks down:** a traditional phone call reserved a line for you. TCP reserves nothing in the network. A TCP "connection" is just a set of notes that the two computers keep about each other, and the routers in between don't need to know that it exists.

## The three steps

The computer that starts the connection is the **client**. The one waiting for connections is the **server**.

```mermaid
sequenceDiagram
    participant C as Client<br/>(your computer)
    participant S as Server<br/>(port 80)
    Note over S: LISTEN<br/>(waiting)
    C->>S: SYN, seq=1000
    Note over C: SYN-SENT
    Note over S: SYN-RECEIVED
    S->>C: SYN-ACK, seq=5000, ack=1001
    Note over C: ESTABLISHED
    C->>S: ACK, seq=1001, ack=5001
    Note over S: ESTABLISHED
    Note over C,S: Both sides can now send data
```

| Step | Message | In plain words |
|---|---|---|
| 1 | **SYN** (synchronise) | "I'd like to connect. I'm counting from 1000." |
| 2 | **SYN-ACK** | "Got it, I expect your 1001 next. I'm counting from 5000." |
| 3 | **ACK** (acknowledge) | "Got it, I expect your 5001 next." |

The words in capitals, such as `LISTEN` and `ESTABLISHED`, are **connection states**. They are how each computer remembers how far along it is, and you'll see them in tools such as `netstat`.

The client can send its first real data straight after step 3, without waiting for another reply. So the handshake costs about one **round trip**: the time for a message to reach the server and an answer to come back. If the server is 100 ms away and back, you wait about 100 ms before you can even ask for the page.

## Sequence numbers: a worked example

TCP gives every byte a number, called its **sequence number**. Two rules explain almost everything:

1. **`seq`** is the number of the first byte in this message.
2. **`ack`** is the number of the **next** byte I expect from you. It means "I have everything before this."

There is one oddity: **SYN and FIN each use up one number**, even though they carry no data. That lets the other side acknowledge them just like a byte of data. It's why a SYN with `seq=1000` is answered with `ack=1001`.

Now suppose the client sends a 75-byte request and the server returns an 800-byte response:

| # | Direction | Message | seq | ack | Data | Why? |
|---|---|---|---|---|---|---|
| 1 | Client → Server | SYN | 1000 | none | 0 | Client counts from 1000 |
| 2 | Server → Client | SYN-ACK | 5000 | 1001 | 0 | 1000 + 1 for the SYN |
| 3 | Client → Server | ACK | 1001 | 5001 | 0 | 5000 + 1 for the SYN |
| 4 | Client → Server | Request | 1001 | 5001 | 75 bytes | Uses bytes 1001 to 1075 |
| 5 | Server → Client | ACK | 5001 | 1076 | 0 | 1001 + 75 = 1076 |
| 6 | Server → Client | Response | 5001 | 1076 | 800 bytes | Uses bytes 5001 to 5800 |
| 7 | Client → Server | ACK | 1076 | 5801 | 0 | 5001 + 800 = 5801 |

Messages 3 and 4 have the same `seq`. A plain ACK carries no data, so it doesn't use up a number.

Each direction has its own separate count:

![Two strips of numbered bytes. Client to server: SYN is 1000, the request is 1001 to 1075 and FIN is 1076. Server to client: SYN is 5000, the response is 5001 to 5800 and FIN is 5801.](images/03-tcp-handshake-sequence-numbers.svg)

> [!NOTE]
> We start from 1000 and 5000 to keep the sums easy. Real connections start from hard-to-guess numbers between 0 and about 4.3 billion. This makes it harder for an attacker to slip fake data into your connection, and helps stop leftover packets from an old connection being mistaken for new ones.

## Inside the TCP header

Each chunk of data TCP sends is called a **segment**. It starts with a **header**: a small block of information, at least 20 bytes long, that tells the other side how to handle it.

![The TCP header drawn as rows of 32 bits, with the sequence number, acknowledgment number and flags fields highlighted. Below it, the eight flags are shown enlarged: CWR, ECE, URG, ACK, PSH, RST, SYN and FIN.](images/03-tcp-handshake-segment-header.svg)

"SYN" and "ACK" aren't special kinds of packet. They are **flags**: single bits in the header that are switched on or off. A SYN-ACK is simply a segment with both bits on.

These four flags matter most here:

| Flag | Meaning | When you'll see it |
|---|---|---|
| **SYN** | "Here is my starting number" | The first message from each side |
| **ACK** | "The acknowledgment number is valid" | Every normal message after the first SYN |
| **FIN** | "I have no more data to send" | Closing politely |
| **RST** (reset) | "Stop, this connection isn't valid" | Refusing or abruptly ending a connection |

The SYN and SYN-ACK also use the **options** area to announce settings, such as the largest chunk of data each side can receive in one segment. This is called the **maximum segment size** (MSS), and it's often 1460 bytes on Ethernet.

## When the handshake fails

Two common error messages tell you how the handshake went wrong.

### Connection refused: someone said no

The computer is there, but no program is listening on that port. It answers straight away with a reset.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server<br/>(port closed)
    C->>S: SYN
    S->>C: RST, ACK
    Note over C: Fails at once:<br/>"Connection<br/>refused"
```

### Connection timed out: nobody answered

The SYN, or the reply to it, disappeared. The client waits, tries again a few times with longer and longer gaps, then gives up.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server<br/>(unreachable)
    C-xS: SYN
    Note over C: No reply,<br/>wait about 1 s
    C-xS: SYN again
    Note over C: No reply,<br/>wait longer
    C-xS: SYN again
    Note over C: Gives up:<br/>"Connection<br/>timed out"
```

This is how to read them when something breaks:

| | Connection refused | Connection timed out |
|---|---|---|
| **How fast?** | Almost instantly | Seconds, or even minutes |
| **What happened?** | A reset came back | Nothing came back |
| **Likely causes** | The program isn't running, or you have the wrong port | A firewall is silently dropping packets, the address is wrong, or the computer is off |
| **Check first** | Is the program running and listening on that port? | Is the address right? Is a firewall in the way? |

These are strong clues rather than proof. For example, some firewalls are set up to send a reset instead of staying silent.

## Closing the connection

Data flows in two independent directions, so each side closes its own. **FIN** means "I've finished sending", but the side that sent it can still receive.

Carrying on with the numbers from the worked example:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: FIN, seq=1076, ack=5801
    S->>C: ACK, ack=1077
    Note over S: Can still<br/>send data
    S->>C: FIN, seq=5801, ack=1077
    C->>S: ACK, ack=5802
    Note over S: CLOSED
    Note over C: TIME_WAIT,<br/>then CLOSED
```

You'll often see only three messages, because the server can combine its ACK and FIN into one. Either side can close first, not just the client.

**What is TIME_WAIT?** The side that closes first keeps its notes for a short while, for two reasons:

- Its final ACK might get lost. If so, the other side sends its FIN again, and someone needs to be there to answer.
- Late packets from this connection need time to die out, so they can't be confused with a new connection using the same addresses and ports.

It typically lasts between 30 seconds and a few minutes, depending on the operating system. Seeing some connections in `TIME_WAIT` is normal, not a fault.

## Try it yourself

### 1. Watch a real handshake

You need two terminal windows. In the first, start **tcpdump**, a tool that shows packets as they pass:

```bash
sudo tcpdump -i any -n -S 'tcp port 80 and host example.com'
```

| Part | Meaning |
|---|---|
| `sudo` | Capturing packets needs administrator rights |
| `-i any` | Watch all network interfaces |
| `-n` | Show IP addresses instead of looking up names |
| `-S` | Show the real sequence numbers, not simplified ones |
| `'tcp port 80 and host example.com'` | Ignore all other traffic |

In the second window, fetch a page:

```bash
curl -4 http://example.com
```

The `-4` asks for IPv4, which keeps the output easier to read. The first window should show something like this. It's a sample with some details trimmed, so your addresses, ports and numbers will be different:

```text
IP 192.168.1.20.52814 > 203.0.113.80.80: Flags [S], seq 2841907345, length 0
IP 203.0.113.80.80 > 192.168.1.20.52814: Flags [S.], seq 1190453872, ack 2841907346, length 0
IP 192.168.1.20.52814 > 203.0.113.80.80: Flags [.], ack 1190453873, length 0
IP 192.168.1.20.52814 > 203.0.113.80.80: Flags [P.], seq 2841907346:2841907421, ack 1190453873, length 75: HTTP: GET / HTTP/1.1
```

The first three lines are the handshake, and the fourth is the actual request. `192.168.1.20.52814` means address `192.168.1.20`, port `52814`. tcpdump shortens the flags:

| tcpdump shows | Flags that are on |
|---|---|
| `[S]` | SYN |
| `[S.]` | SYN and ACK |
| `[.]` | ACK |
| `[P.]` | PSH and ACK (data being sent) |
| `[F.]` | FIN and ACK |
| `[R]` or `[R.]` | RST, or RST and ACK |

**Check the sums:** is each side's `ack` one more than the other side's first `seq`? Press `Ctrl+C` to stop tcpdump.

> [!TIP]
> **On Windows**, use [Wireshark](https://www.wireshark.org/) instead of tcpdump, with the display filter `tcp.port == 80`. In PowerShell, type `curl.exe` rather than `curl`.

### 2. Measure how long the handshake takes

```bash
curl -4 -s -o /dev/null -w 'DNS lookup done: %{time_namelookup}s\nTCP connected:   %{time_connect}s\n' http://example.com
```

Subtract the first time from the second. The result is roughly one round trip to the server. On Windows, replace `/dev/null` with `NUL` and use double quotes.

### 3. Cause both failures on purpose

```bash
# Refused: almost certainly nothing is listening on port 9 of your own computer
curl http://127.0.0.1:9

# Timed out: this server ignores port 81, so give up after 5 seconds
curl -4 --connect-timeout 5 http://example.com:81
```

The first fails instantly and the second makes you wait. The exact wording depends on your version of curl. For the first, you may see "Could not connect to server" rather than "Connection refused".

> [!NOTE]
> A VPN or company network can change what you see in these exercises, because it may answer or block connections on the server's behalf.

### 4. Look at connection states

```bash
# macOS
netstat -an -p tcp

# Linux
ss -tan

# Windows
netstat -an -p TCP
```

Look for `LISTEN`, `ESTABLISHED` and `TIME_WAIT`. Linux's `ss` shortens some names, such as `ESTAB` and `TIME-WAIT`. Don't worry if you can't find one particular connection you've just closed. If the other side closed first, `TIME_WAIT` is on their computer, and some systems (macOS, for example) can be slow to list it.

## Common misconceptions

**"The handshake makes the connection secure."**
It doesn't encrypt anything or prove who the server is. That's the job of TLS, which runs *after* the TCP handshake when you use HTTPS.

**"Sequence numbers count packets."**
They count **bytes**. After a 75-byte message, the number goes up by 75, not by 1.

**"An `ack` of 1076 means byte 1076 arrived."**
It means everything **before** 1076 arrived, and 1076 is expected next.

**"Connection refused means the network is down."**
Usually the opposite: your message got there and a reply came back.

**"Everything on the web starts with a TCP handshake."**
Most connections do, but HTTP/3 runs over a protocol called QUIC, which uses UDP and has its own handshake.

## Going deeper (optional)

<details>
<summary><b>Why three steps, and not two or four?</b></summary>

<br/>

Both sides need to send a starting number **and** learn that it arrived. That's four pieces of information:

1. Client: "My number is 1000."
2. Server: "I got your 1000."
3. Server: "My number is 5000."
4. Client: "I got your 5000."

The server can say 2 and 3 in one message, so four steps become three.

With only two steps, the server would never know that its number had arrived. There's a subtler danger too. Imagine an old, delayed SYN from an earlier attempt suddenly reaching the server. With two steps, the server would immediately open a connection that nobody wants. With three, the client sees an unexpected SYN-ACK and replies with a reset, and the server drops it.

</details>

<details>
<summary><b>What is a SYN flood?</b></summary>

<br/>

After receiving a SYN, a server normally stores some notes and waits for the final ACK. In a **SYN flood** attack, someone sends huge numbers of SYNs and never finishes the handshakes. The server's list of half-open connections fills up, and real users can't get in.

One common defence is **SYN cookies**. Instead of storing notes, the server works out its starting number from the connection's details and a secret. A genuine client returns that number, plus one, in its final ACK. The server can then check it and rebuild what it needs, without having stored anything in the meantime.

</details>

<details>
<summary><b>Why do websites try to avoid new handshakes?</b></summary>

<br/>

Every new connection costs a round trip before any data moves, and HTTPS usually adds at least one more for TLS. To a server 100 ms away and back, that's about 200 ms of waiting before the first request is even sent.

So browsers keep connections open and reuse them, and HTTP/2 sends many requests over a single connection. HTTP/3 goes further by combining the connection and encryption handshakes into one.

</details>

## Key terms

| Term | Meaning |
|---|---|
| **TCP** | The protocol that turns an unreliable network into a reliable, ordered stream of bytes |
| **Segment** | One chunk of TCP data plus its header |
| **Header** | The information at the front of a segment that says how to handle it |
| **Flag** | A single on/off bit in the header, such as SYN or ACK |
| **Sequence number** | The number of the first byte in a segment |
| **Acknowledgment number** | The next byte number the sender of the ACK expects |
| **Round trip** | The time for a message to get there and an answer to come back |
| **RST** | A reset: refuses or abruptly ends a connection |
| **TIME_WAIT** | A short waiting period for the side that closes first |

## Summary

- TCP opens every connection with three messages: **SYN, SYN-ACK, ACK**.
- The handshake proves that both sides can reach each other and shares each side's **starting sequence number**.
- An `ack` number means "I have everything before this byte."
- The handshake costs about **one round trip** before data can flow.
- **Refused** means something answered "no". **Timed out** means nothing answered.
- Each direction is closed separately with **FIN**.

## Quiz

**1. A client sends a SYN with `seq=7000`. What `ack` number does the server reply with?**

<details>
<summary>Show answer</summary>

<br/>

**7001.** A SYN uses up one sequence number, so the server expects 7001 next.

</details>

**2. The client then sends 200 bytes of data starting at `seq=7001`. What `ack` comes back when they have all arrived?**

<details>
<summary>Show answer</summary>

<br/>

**7201.** The data uses bytes 7001 to 7200, so the next one expected is 7201.

</details>

**3. You start a web app on your computer, open it in the browser, and instantly get "connection refused". What would you check first?**

<details>
<summary>Show answer</summary>

<br/>

Whether the app is really running, and on **the port you typed**. An instant refusal means your computer answered, but nothing was listening on that port.

</details>

**4. Connecting to a server hangs for a long time and then times out. Name two possible causes.**

<details>
<summary>Show answer</summary>

<br/>

Any two of these: a firewall is silently dropping the packets, the IP address is wrong, the server is switched off, or there's a network fault along the way.

</details>

**5. Why isn't a two-step handshake (SYN, SYN-ACK) enough?**

<details>
<summary>Show answer</summary>

<br/>

The server would never find out whether the client received its SYN-ACK, and so whether its starting sequence number had arrived.

</details>

---

**Previous:** [UDP](02-udp.md) · [Contents](../README.md#contents) · **Next:** [TCP reliability and flow](04-tcp-reliability-and-flow.md)

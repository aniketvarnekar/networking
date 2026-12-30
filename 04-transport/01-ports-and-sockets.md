# Ports and sockets

[Home](../README.md) › [Part 4: Transport](README.md) › Chapter 1

**In this chapter you'll learn:**

- how data reaches the right program on a computer
- which port numbers are worth knowing
- how one server can talk to thousands of clients on a single port
- how to see which programs are listening on your own computer

**Helpful to know first:** what an IP address is, from [IPv4 addresses](../03-internet-layer/01-ipv4-addresses.md), and the idea of layers, from [Layers and encapsulation](../01-foundations/03-layers-and-encapsulation.md).

## The problem

An IP address gets a packet to the right **computer**. But that computer may be running a browser, a chat app, a music player and a backup, all using the network at once.

When a packet arrives, which program is it for?

## An everyday analogy

Think of a large block of flats. The street address gets the post to the building, and the **flat number** gets it to the right door.

An IP address is the street address. A **port number** is the flat number.

**Where the analogy breaks down:** flats have fixed occupants. Any program can ask to use any free port, although some ports are used for the same purpose nearly everywhere.

## Ports

A **port** is a number from 0 to 65,535. The operating system keeps a list of which program is using which port, and delivers arriving data to match.

![Packets arrive at one server. Port 22 leads to the SSH server, port 443 to the web server and port 5432 to the database.](images/01-ports-and-sockets-doors.svg)

A program that's waiting for connections is said to be **listening** on its port. If nothing is listening there, a connection attempt is normally [refused](03-tcp-handshake.md#when-the-handshake-fails).

> [!NOTE]
> These ports are just numbers in software. They have nothing to do with the physical sockets on a [switch](../02-local-network/02-switches-and-vlans.md), which are also called ports.

Every TCP segment and UDP datagram carries **two** port numbers:

- the **destination port** says which program should receive it
- the **source port** says where replies should go

### The three ranges

![Well-known ports are 0 to 1023, registered ports 1024 to 49151, and dynamic ports 49152 to 65535.](images/01-ports-and-sockets-ranges.svg)

A server uses a **fixed** port, so clients know where to find it. A client doesn't need one that anybody knows in advance, so its operating system picks a free one for each connection. This is called an **ephemeral port**, meaning "short-lived".

These ranges are the official recommendation. Linux, for example, usually picks ephemeral ports from 32768 to 60999 instead.

## Common ports

| Port | Protocol | Used for |
|---|---|---|
| 20, 21 | TCP | **FTP:** file transfer (old, not encrypted) |
| 22 | TCP | **SSH:** secure remote login |
| 23 | TCP | **Telnet:** remote login (old, not encrypted) |
| 25 | TCP | **SMTP:** passing email between servers |
| 53 | UDP and TCP | **DNS:** looking up names |
| 67, 68 | UDP | **DHCP:** getting an IP address |
| 80 | TCP | **HTTP:** web pages, not encrypted |
| 123 | UDP | **NTP:** setting the clock |
| 143, 993 | TCP | **IMAP:** reading email (993 is encrypted) |
| 443 | TCP and UDP | **HTTPS:** encrypted web pages (UDP for HTTP/3) |
| 465, 587 | TCP | **SMTP:** sending email from an app |
| 3306 | TCP | **MySQL** database |
| 3389 | TCP and UDP | **RDP:** Windows Remote Desktop |
| 5432 | TCP | **PostgreSQL** database |
| 6379 | TCP | **Redis** data store |
| 8080 | TCP | Often used for test web servers |

To begin with, it's enough to know **22, 53, 80 and 443**.

TCP and UDP ports are counted separately, so TCP port 53 and UDP port 53 are two different doors.

## Sockets

An IP address and a port together identify one end of a conversation, written like this:

> `203.0.113.80:443`

A **socket** is what a program uses to send and receive data through such an end point. The program asks the operating system for a socket, then writes to it and reads from it, much like a file.

### What makes a connection unique?

If a web server uses only port 443, how can it talk to thousands of people at once without mixing them up?

Because a connection is identified by **both** ends together:

> source IP + source port + destination IP + destination port

Only one of the four needs to be different for it to count as a separate connection.

## A worked example: two tabs, one website

You open the same website in two browsers. They need separate connections, so your computer picks a different source port for each:

| Connection | Your end | Server's end |
|---|---|---|
| Browser A | `192.168.1.20:52814` | `203.0.113.80:443` |
| Browser B | `192.168.1.20:52815` | `203.0.113.80:443` |
| Someone else's laptop | `198.51.100.9:52814` | `203.0.113.80:443` |

```mermaid
sequenceDiagram
    participant A as Browser A<br/>port 52814
    participant B as Browser B<br/>port 52815
    participant S as Web server<br/>port 443
    A->>S: From 52814 to 443
    B->>S: From 52815 to 443
    S->>A: From 443 to 52814
    S->>B: From 443 to 52815
    Note over A,S: Replies swap the two ports, so<br/>each reaches the right browser
```

The third row uses the same source port as Browser A, but its IP address is different, so there's no confusion.

## Who can connect? Listening addresses

A program doesn't just choose a port. It also chooses which **address** to listen on, and this matters for security:

| Listening on | Who can connect |
|---|---|
| `127.0.0.1` or `::1` | Only programs on the same computer |
| `192.168.1.20` | Anyone who can reach that address |
| `0.0.0.0`, `::` or `*` | Anyone who can reach **any** of the computer's addresses |

If you're testing something on your own laptop, `127.0.0.1` is the safe choice.

## Try it yourself

### 1. See what's listening

```bash
# macOS
lsof -nP -iTCP -sTCP:LISTEN

# Linux
ss -tln

# Windows
netstat -an -p TCP | findstr LISTENING
```

Look at the address before each port. Which ones accept connections only from your own computer?

### 2. Start a small server of your own

If you have Python 3, this shares the files in the current folder as a web page, visible only to your own computer. Go to an **empty folder** first:

```bash
mkdir port-test
cd port-test
python3 -m http.server 8765 --bind 127.0.0.1
```

On Windows, use `python` instead of `python3`. Give it a few seconds to start, then open `http://127.0.0.1:8765` in your browser. You should see an empty list of files.

In a second terminal window, run the command from step 1 again and find port 8765. On macOS, the line looks something like this:

```text
Python  4321  you  3u  IPv4  ...  TCP 127.0.0.1:8765 (LISTEN)
```

### 3. Try to use the same port twice

While the first server is still running, start another in the second window:

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

You should get this error:

```text
OSError: [Errno 48] Address already in use
```

The number differs between systems, but the message is common with all kinds of software. It means **another program is already listening on that port**. Either stop that program or choose another port.

Press `Ctrl+C` in the first window to stop the server.

## Common misconceptions

**"An open port is a security hole."**
A port is only "open" if a program is listening. The risk depends on that program: is it up to date, and does it need to be reachable?

**"Port 80 is always a web server."**
That's a convention, not a rule. Any program could listen on port 80, and a web server can use any port.

**"A server needs a new port for each client."**
It uses the same one for all of them. The client's address and port tell them apart.

**"A server can handle only 65,535 clients."**
That limit applies to connections from **one** client address to **one** server port. For the server as a whole, memory and processing power usually run out first.

## Going deeper (optional)

<details>
<summary><b>Why do some ports need administrator rights?</b></summary>

<br/>

Traditionally, only an administrator could listen on ports below 1024. The idea was that if you connected to port 22, you could trust that it was the real login service, not something started by an ordinary user.

Linux still does this by default, which is why test servers often use 8080 instead of 80. The rule is less strict on some other systems.

</details>

<details>
<summary><b>What is a port scan?</b></summary>

<br/>

A port scan tries many ports on a computer to see which ones answer. Administrators use scans to check that only the intended services can be reached. Attackers use them to look for a way in, and any public address is scanned constantly.

Only scan computers that you own or have permission to test. Elsewhere, it may break the law or your provider's rules.

</details>

<details>
<summary><b>Can a computer run out of ports?</b></summary>

<br/>

Yes, on the client side. A busy program that opens thousands of short connections per second to the **same** server can use up its ephemeral ports, because closed ones stay in [TIME_WAIT](03-tcp-handshake.md#closing-the-connection) for a while.

The usual cure is to keep connections open and reuse them, which is called **connection pooling**.

</details>

## Key terms

| Term | Meaning |
|---|---|
| **Port** | A number that identifies a program or conversation on a computer |
| **Listening** | Waiting for connections on a port |
| **Source port** | The sender's port, used for replies |
| **Destination port** | The port that the data is going to |
| **Well-known port** | A port from 0 to 1023, used for common services |
| **Ephemeral port** | A temporary port that the system picks for a client |
| **Socket** | What a program uses to send and receive data over the network |

## Summary

- An IP address finds the **computer**, and a port finds the **program**.
- Servers listen on **fixed** ports, and clients use **temporary** ones.
- A connection is identified by the addresses and ports at **both** ends.
- `127.0.0.1` accepts only local connections, while `0.0.0.0` accepts them on every address.
- "Address already in use" means that another program has the port.

## Quiz

**1. Which port does HTTPS normally use?**

<details>
<summary>Show answer</summary>

<br/>

**443.** Plain HTTP uses 80.

</details>

**2. Your browser connects from port 53001 to a server's port 443. Which ports are in the server's reply?**

<details>
<summary>Show answer</summary>

<br/>

They're swapped: source port **443**, destination port **53001**.

</details>

**3. A database is listening on `127.0.0.1:5432`. Can another computer on the same Wi-Fi connect to it?**

<details>
<summary>Show answer</summary>

<br/>

**No.** It only accepts connections from its own computer.

</details>

**4. How can a web server hold 10,000 connections on port 443 at the same time?**

<details>
<summary>Show answer</summary>

<br/>

Each connection has a different **client address or client port**, so each combination of the four values is unique.

</details>

---

**Previous:** [IPv6](../03-internet-layer/06-ipv6.md) · [Contents](../README.md#contents) · **Next:** [UDP](02-udp.md)

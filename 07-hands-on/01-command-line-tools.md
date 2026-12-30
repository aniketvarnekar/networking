# Command-line tools

[Home](../README.md) › [Part 7: Hands-on](README.md) › Chapter 1

**In this chapter you'll learn:**

- which tool answers which question
- how to read the output of the most useful ones
- what the equivalents are on macOS, Linux and Windows

**Helpful to know first:** you've met most of these tools in earlier chapters. This one collects them in one place, so you can come back and look things up.

## The problem

A website doesn't load. Your browser says "This site can't be reached", which could mean almost anything: your Wi-Fi, DNS, a firewall, or the website itself.

Command-line tools let you test **one thing at a time**. The skill isn't remembering every option. It's knowing **which question to ask next**.

## An everyday analogy

A doctor doesn't use every instrument on every patient. A thermometer, a stethoscope and an X-ray each answer a different question, and the doctor starts with the quick, simple ones.

**Where the analogy breaks down:** a thermometer reading means the same thing everywhere. With network tools, silence can mean "broken", or just "I've been told not to answer".

## Which tool for which layer?

![Application: curl, dig and nslookup. Transport: nc, ss and lsof. Internet: ping, traceroute and ip route. Link: ifconfig, ip link and arp.](images/01-command-line-tools-layers.svg)

Or choose by the question you're asking:

```mermaid
flowchart TD
    A{"What do you<br/>want to know?"} --> B["Can I reach it?"]
    A --> C["Where does<br/>it get stuck?"]
    A --> D["What's its<br/>address?"]
    A --> E["Is the port<br/>open?"]
    A --> F["Does the<br/>website work?"]
    B --> B1["ping"]
    C --> C1["traceroute"]
    D --> D1["dig or<br/>nslookup"]
    E --> E1["nc"]
    F --> F1["curl"]
```

## The tools, one by one

### ping: can I reach it, and how long does it take?

```bash
ping -c 5 1.1.1.1
```

```text
5 packets transmitted, 5 packets received, 0.0% packet loss
round-trip min/avg/max/stddev = 5.516/6.581/8.239/0.960 ms
```

| Look at | What it tells you |
|---|---|
| **Packet loss** | 0% is ideal. More than 1 or 2% is noticeable in calls and games |
| **avg** | The typical delay |
| **max** and **stddev** | How much it varies. Large numbers mean jitter |

Remember that some networks and servers [ignore ping on purpose](../01-foundations/02-networks-and-packets.md#1-measure-latency-with-ping).

### traceroute: which way does it go?

```bash
traceroute 1.1.1.1
```

Each line is a router. Look for the point where **every** later line is `*`, which may be where the packets stop. A few `*` lines followed by normal ones are harmless. See [how it works](../03-internet-layer/03-routing.md#how-traceroute-works).

### dig and nslookup: what does DNS say?

```bash
nslookup example.com
dig +short example.com
dig +short example.com @1.1.1.1
```

The last one asks a **particular** resolver, here `1.1.1.1`. If that works and the normal one doesn't, your usual resolver is the problem.

| Answer | Meaning |
|---|---|
| `NOERROR` with addresses | Working |
| `NOERROR`, but no answer | The name exists, but has no record of that type |
| `NXDOMAIN` | The name doesn't exist |
| `SERVFAIL` | The resolver couldn't get a valid answer |
| A timeout | The resolver can't be reached |

### nc: is the port open?

```bash
nc -vz example.com 443
```

`-z` means "just check, don't send anything", and `-v` prints the result. There are three possible outcomes:

| Result | Meaning |
|---|---|
| "succeeded", "open" or "Connected" | Something is listening |
| "Connection refused" | The computer is there, but nothing is listening |
| A long wait, then a timeout | Probably blocked by a firewall, or the computer is off |

### curl: does the website work?

This is the most useful of them all, because it tests everything in one go. If `curl` works, so do DNS, TCP, TLS and HTTP.

| Command | What it does |
|---|---|
| `curl https://example.com` | Shows the page |
| `curl -I https://example.com` | Shows only the headers |
| `curl -v https://example.com` | Shows every step |
| `curl -L http://example.com` | Follows redirects |
| `curl -4 ...` or `curl -6 ...` | Uses only IPv4 or only IPv6 |
| `curl --connect-timeout 5 ...` | Gives up connecting after 5 seconds |

When it fails, the **number in brackets** tells you which step went wrong:

| Error | Step that failed |
|---|---|
| `(6)` Could not resolve host | DNS |
| `(7)` Failed to connect | TCP: usually refused |
| `(28)` Timed out | No answer: often a firewall |
| `(35)` TLS connect error | The TLS handshake |
| `(60)` Certificate problem | The certificate isn't valid |

An HTTP error such as 404 or 500 isn't a failure for `curl`. The network did its job, and the server gave an answer.

### ss, lsof and netstat: who is using the network here?

```bash
# macOS
lsof -nP -iTCP -sTCP:LISTEN

# Linux
ss -tlnp

# Windows
netstat -ano -p TCP
```

These show which programs are **listening**. On Linux, add `sudo` to see programs that belong to other users. On Windows, the last column is a process number, which you can look up in Task Manager.

### A speed test in the terminal

Recent versions of macOS include one:

```bash
networkQuality
```

It takes about 15 seconds and measures the download and upload speeds. It also shows **responsiveness**: how quickly your connection reacts while it's busy. A low value often explains why calls stutter during a large upload. On other systems, use any online speed test.

## The same job on each system

| Job | macOS | Linux | Windows |
|---|---|---|---|
| My addresses | `ifconfig` | `ip addr` | `ipconfig /all` |
| My router | `route -n get default` | `ip route` | `ipconfig` |
| Routing table | `netstat -rn` | `ip route` | `route print` |
| ARP cache | `arp -a` | `ip neigh` | `arp -a` |
| Test reachability | `ping -c 4 host` | `ping -c 4 host` | `ping host` |
| Trace the path | `traceroute host` | `traceroute host` | `tracert host` |
| DNS lookup | `dig` or `nslookup` | `dig` or `nslookup` | `nslookup` |
| Test a port | `nc -vz host port` | `nc -vz host port` | `Test-NetConnection host -Port port` |
| Listening programs | `lsof -nP -iTCP -sTCP:LISTEN` | `ss -tlnp` | `netstat -ano` |
| Web request | `curl` | `curl` | `curl.exe` |

`Test-NetConnection` runs in PowerShell. On Linux, you may have to install some of these first.

## A worked example: one website, four questions

"Is `example.com` working?" Go through it step by step:

```bash
nslookup example.com                  # 1. Does the name work?
nc -vz example.com 443                # 2. Is the port open?
curl -sI https://example.com          # 3. Does the website answer?
curl -s -o /dev/null -w 'DNS %{time_namelookup}  TCP %{time_connect}  TLS %{time_appconnect}  first byte %{time_starttransfer}\n' https://example.com   # 4. Where does the time go?
```

Suppose the last one prints this:

```text
DNS 0.004  TCP 0.054  TLS 0.105  first byte 2.310
```

Each number counts from the start, so subtract to see each step:

| Step | Time |
|---|---|
| DNS | 4 ms |
| TCP | 54 − 4 = 50 ms |
| TLS | 105 − 54 = 51 ms |
| Waiting for the server | 2310 − 105 = **2205 ms** |

The network is fine. TCP and TLS each took about one round trip of 50 ms. The **server** needed more than two seconds to answer, so a faster internet connection wouldn't help.

## Try it yourself

Use these tools to answer the questions, without a browser:

1. What is the IPv4 address of `wikipedia.org`?
2. Does `github.com` accept connections on port 22? What about port 23?
3. What HTTP status does `http://github.com` return, and where does it send you?
4. Which of your programs are listening for connections right now?

<details>
<summary>Show how</summary>

<br/>

1. `nslookup wikipedia.org`, or `dig +short wikipedia.org`
2. `nc -vz -w 5 github.com 22` should succeed. With `23`, you should get no connection, because nobody should be using Telnet. Press `Ctrl+C` if it takes too long.
3. `curl -sI http://github.com` shows `301` and `Location: https://github.com/`
4. `lsof -nP -iTCP -sTCP:LISTEN` on macOS, or `ss -tln` on Linux

</details>

## Common misconceptions

**"If ping fails, the server is down."**
Many servers ignore it. Test the actual **port** before you decide.

**"If ping works, the website must work."**
Ping only shows that the computer can be reached. The web server on it may have crashed.

**"The slowest hop in traceroute is the problem."**
Routers give a low priority to answering traceroute. If later hops are fast, a slow one in the middle doesn't matter.

**"I need to learn every option."**
A handful covers nearly everything. For the rest, there's `man curl` or `curl --help`.

## Going deeper (optional)

<details>
<summary><b>What other tools are worth knowing?</b></summary>

<br/>

| Tool | What it does |
|---|---|
| `mtr` | Combines `ping` and `traceroute`, and keeps updating. Very good for finding packet loss |
| `iperf3` | Measures the speed between two computers that you control |
| `openssl s_client` | Examines TLS and certificates in detail |
| `nmap` | Scans for open ports. Only use it on systems you have permission to test |
| `whois` | Shows who registered a domain or address range |

</details>

<details>
<summary><b>How can I save a curl command with these timings?</b></summary>

<br/>

Put the format into a file called `timing.txt`:

```text
DNS:        %{time_namelookup}s\n
TCP:        %{time_connect}s\n
TLS:        %{time_appconnect}s\n
First byte: %{time_starttransfer}s\n
Total:      %{time_total}s\n
```

Then use it whenever you like:

```bash
curl -s -o /dev/null -w "@timing.txt" https://example.com
```

</details>

## Key terms

| Term | Meaning |
|---|---|
| **ping** | Tests whether a computer answers, and how quickly |
| **traceroute** | Shows the routers along the path |
| **dig**, **nslookup** | Ask DNS questions |
| **nc** | Tests whether a port is open |
| **curl** | Makes web requests from the terminal |
| **ss**, **lsof**, **netstat** | Show connections and listening programs |

## Summary

- Each tool answers **one question**, so choose the question first.
- `curl` tests everything at once, and its **error number** shows which step failed.
- **Refused** means nothing is listening. **Timed out** usually means blocked or unreachable.
- Silence from `ping` or a `*` in `traceroute` isn't proof of a fault.

## Quiz

**1. `curl` reports error `(6)`. Which tool would you use next?**

<details>
<summary>Show answer</summary>

<br/>

**`nslookup` or `dig`.** Error 6 means that the name couldn't be turned into an address.

</details>

**2. `ping server` gets no reply, but `nc -vz server 443` succeeds. What do you conclude?**

<details>
<summary>Show answer</summary>

<br/>

The server is **up and reachable**. It, or a firewall in front of it, just doesn't answer pings.

</details>

**3. `dig example.com` times out, but `dig example.com @1.1.1.1` works. Where's the problem?**

<details>
<summary>Show answer</summary>

<br/>

With your **usual resolver**. Your internet connection and the domain are both fine.

</details>

---

**Previous:** [Cloud networking](../06-real-world/04-cloud-networking.md) · [Contents](../README.md#contents) · **Next:** [tcpdump and Wireshark](02-tcpdump-and-wireshark.md)

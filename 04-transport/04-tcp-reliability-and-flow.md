# TCP reliability and flow

[Home](../README.md) › [Part 4: Transport](README.md) › Chapter 4

**In this chapter you'll learn:**

- how TCP notices lost data and sends it again
- how the receiver stops the sender from going too fast
- how TCP works out what the network can handle
- why a fast connection can still give you slow downloads

**Helpful to know first:** sequence and acknowledgment numbers, from [The TCP handshake](03-tcp-handshake.md). If those feel shaky, reread the worked example there first.

## The problem

The handshake is done, and both sides are ready. Now the sender has a large file to deliver, and three things can go wrong:

1. The network may **lose** packets, repeat them or deliver them out of order.
2. The **receiver** may be too slow to keep up.
3. The **network in between** may be too busy.

TCP handles each one separately: **reliability**, **flow control** and **congestion control**.

## An everyday analogy

You're sending boxes to a friend who is moving house:

- **Reliability:** you number each box. Your friend tells you which ones have arrived, and you resend any that went missing.
- **Flow control:** your friend says "I only have space for 4 more boxes right now". You wait until they've unpacked some.
- **Congestion control:** nobody tells you about traffic on the road. You start with a few vans and add more, until some get stuck. Then you cut back.

**Where the analogy breaks down:** you can't copy a real box. TCP keeps a **copy** of everything it sends until it's acknowledged, so it can send it again.

## Reliability: nothing gets lost

The receiver keeps telling the sender the number of the **next byte it expects**. If data goes missing, there are two ways for the sender to find out.

### 1. The same ACK keeps coming back

Suppose the sender sends five segments of 1000 bytes each, and the second one is lost:

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    S->>R: Bytes 1001 to 2000
    R->>S: ack=2001
    S-xR: Bytes 2001 to 3000 (lost)
    S->>R: Bytes 3001 to 4000
    R->>S: ack=2001
    S->>R: Bytes 4001 to 5000
    R->>S: ack=2001
    S->>R: Bytes 5001 to 6000
    R->>S: ack=2001
    Note over S: Three repeats:<br/>2001 must be lost
    S->>R: Bytes 2001 to 3000 again
    R->>S: ack=6001
```

The receiver keeps answering `ack=2001`, because that's still the next byte it needs. After **three repeats**, the sender decides that the segment is lost and sends it again right away. This is called **fast retransmit**.

Look at the last line. The ACK jumps straight to 6001, because the receiver had **kept** the later segments. Only the missing one had to be sent again.

### 2. No ACK arrives at all

If the last segment is lost, nothing comes after it to trigger repeated ACKs. So the sender also keeps a timer. If no ACK arrives in time, it sends the data again. This is the **retransmission timeout** (RTO).

TCP keeps measuring the round trip time to set this timer sensibly. If it's too short, data gets sent twice for no reason. If it's too long, everything stalls. After each failure, it waits about twice as long as before.

### Repeats and wrong order

Sequence numbers solve these too. If a segment arrives twice, the receiver sees that it already has those bytes and ignores them. If segments arrive in the wrong order, it puts them back in place before giving them to the app.

## Flow control: don't overwhelm the receiver

Waiting for an ACK after every segment would be safe, but terribly slow. TCP lets the sender have several segments **on the way** at once. The question is how many.

The receiver decides. In every ACK, it says how much free space it has. This is the **receive window**, the "window size" field in the [TCP header](03-tcp-handshake.md#inside-the-tcp-header).

![Ten numbered segments. A window of four covers 3 to 6. Once 3 and 4 are acknowledged, it slides to cover 5 to 8.](images/04-tcp-reliability-and-flow-window.svg)

As ACKs arrive, the window **slides** forward and more data can go. That's why it's called a **sliding window**.

If the receiving app is slow to read its data, the free space shrinks. It can even reach **zero**, which tells the sender to stop completely. The sender then checks from time to time whether there's room again.

## Congestion control: don't overwhelm the network

The receiver may be ready for more, but a router along the way might be overloaded. When a router's queue is full, it drops packets. If everyone simply sent more, things would get worse and worse.

No router tells TCP how fast to go, so it has to **find out by trying**. The sender keeps a second limit, the **congestion window**, and adjusts it as it goes:

![A line chart of segments per round trip. It doubles from 1 to 16, is cut in half after a loss, then climbs by one each round trip until the next loss.](images/04-tcp-reliability-and-flow-congestion.svg)

1. **Slow start.** Begin with a few segments, and **double** the number every round trip. Despite the name, it speeds up quickly. It's only the start that's slow.
2. **Loss.** A lost packet is taken as a sign that the network is full. Cut the window, typically by about half.
3. **Congestion avoidance.** From there, go up **gently**, by about one segment per round trip, until the next loss.

This gives the classic sawtooth shape. The chart is simplified, and real systems start with about 10 segments and use smarter methods, but the idea is the same.

Because everyone's TCP backs off like this, many connections can share one line reasonably fairly.

### The two limits together

The sender always obeys the **smaller** of the two:

| | Flow control | Congestion control |
|---|---|---|
| Protects | The receiver | The network |
| Limit | Receive window | Congestion window |
| Who sets it | The receiver says so | The sender works it out |

## A worked example: why is my fast line slow?

You have a 1000 Mbps line, and you're downloading from a server 100 ms away and back. The receive window is 65,535 bytes, the largest that fits in the 16-bit header field.

The sender can send one window, then has to wait for ACKs, which take one round trip. So:

> top speed = window ÷ round trip time
>
> 65,535 bytes × 8 = 524,280 bits, and 524,280 ÷ 0.1 seconds ≈ **5.2 Mbps**

That's about half a percent of what you're paying for. The line is empty most of the time, because the sender is **waiting**.

**How big would the window need to be** to fill the line?

> 1,000,000,000 bits per second × 0.1 seconds = 100,000,000 bits = **12.5 MB**

That's how much data has to be "in flight" at once. It's called the **bandwidth-delay product**. Modern systems get there with an option called **window scaling**, agreed during the handshake, which allows windows of up to about 1 GB.

The lesson is that **distance limits speed**. The same window over a 10 ms round trip would be ten times faster.

## Try it yourself

### 1. Watch TCP warm up

Slow start means that short downloads never reach full speed. Download three sizes and compare:

```bash
for size in 100000 1000000 25000000; do
  curl -s -o /dev/null -w "$size bytes: %{speed_download} bytes per second\n" "https://speed.cloudflare.com/__down?bytes=$size"
done
```

This works on macOS and Linux, and downloads about 26 MB in total. Here's one real result:

```text
100000 bytes: 1106366 bytes per second
1000000 bytes: 8338753 bytes per second
25000000 bytes: 14206805 bytes per second
```

The line was the same, yet the largest download was about 13 times faster than the smallest. Two things hold back the small one: the time spent on handshakes, and finishing before TCP has got up to speed. Run it twice, because the first try may include extra delays.

### 2. Look for lost data

```bash
# Linux
netstat -s | grep -i retrans

# Windows
netstat -s -p tcp
```

These show how many segments your computer has had to send again since it started. A small number compared with the total is normal. On Linux, if `netstat` isn't installed, try `nstat -az TcpRetransSegs`. On macOS, `netstat -s -p tcp` exists, but recent versions may show only zeros.

### 3. See it in Wireshark

Capture a large download in Wireshark, then use the display filter `tcp.analysis.retransmission`. If anything was sent again, it will be listed. You can also select a packet from the download and choose **Statistics → TCP Stream Graphs** to see how the speed changed over time.

## Common misconceptions

**"TCP guarantees that data will arrive."**
It can't if the cable is cut. What it does promise is that the app gets the data complete and in order, or is **told** that the connection failed.

**"Every segment gets its own ACK."**
One ACK can cover many segments. Receivers often send just one for every two.

**"Lost packets mean a bad connection."**
Many kinds of TCP **cause** a little loss on purpose. It's how they find the limit.

**"An ACK means that the app has read the data."**
It only means the other computer's operating system has it. The app might crash before reading it.

## Going deeper (optional)

<details>
<summary><b>How does the receiver say exactly what's missing?</b></summary>

<br/>

A plain ACK can only say "I have everything up to here". If several segments are lost, the sender learns about them one at a time.

With **SACK** (selective acknowledgment), the receiver adds "I also have 3001 to 6000". The sender then knows exactly which gaps to fill. Nearly all systems support it, and it's agreed during the handshake.

</details>

<details>
<summary><b>Which congestion control do real systems use?</b></summary>

<br/>

The sawtooth in the chart is close to a classic method called **Reno**. Today, most systems use **CUBIC** by default, which gets back up to speed faster on long, fast connections.

Google developed **BBR**, which doesn't wait for loss. It measures the actual speed and round trip time, and tries to send at just the right rate. This helps on networks where packets are lost for reasons other than congestion, such as poor Wi-Fi.

</details>

<details>
<summary><b>What is bufferbloat?</b></summary>

<br/>

Some routers have very large queues. Instead of dropping packets early, they let them pile up. TCP sees no loss, so it keeps speeding up, and the queue grows. Everything else then has to wait in that queue.

You notice it when a big upload makes your video call stutter, although there seems to be enough bandwidth. Newer routers have **smart queue management** (SQM) to prevent it.

</details>

## Key terms

| Term | Meaning |
|---|---|
| **Retransmission** | Sending lost data again |
| **Fast retransmit** | Sending again after three repeated ACKs, without waiting for the timer |
| **Retransmission timeout** | How long to wait for an ACK before sending again |
| **Receive window** | How much more data the receiver has room for |
| **Flow control** | Protecting the receiver from too much data |
| **Congestion window** | The sender's own limit, based on how the network behaves |
| **Congestion control** | Protecting the network from too much data |
| **Slow start** | Doubling the speed each round trip at the beginning |
| **Bandwidth-delay product** | How much data must be on the way to fill a line |

## Summary

- TCP detects loss from **repeated ACKs** or a **timeout**, and sends again only what's needed.
- **Flow control** protects the receiver. **Congestion control** protects the network. The smaller limit applies.
- TCP finds the right speed by **speeding up until something is lost**, then backing off.
- Top speed ≈ **window ÷ round trip time**, so distance matters even on a fast line.
- Short downloads often end before TCP reaches full speed.

## Quiz

**1. The sender gets `ack=5001` four times in a row. What does that tell it?**

<details>
<summary>Show answer</summary>

<br/>

The segment starting at **byte 5001 is probably lost**, but later data is still arriving. The first ACK was normal and the next three were repeats, so it sends that segment again.

</details>

**2. The receive window is 100 KB and the congestion window is 40 KB. How much can the sender have on the way?**

<details>
<summary>Show answer</summary>

<br/>

**40 KB.** The smaller limit always applies.

</details>

**3. A window is 125,000 bytes and the round trip is 50 ms. What's the top speed?**

<details>
<summary>Show answer</summary>

<br/>

125,000 × 8 = 1,000,000 bits, and 1,000,000 ÷ 0.05 = **20 Mbps**.

</details>

**4. A receiver sets its window to 0. What should the sender do?**

<details>
<summary>Show answer</summary>

<br/>

**Stop sending data**, and check now and then until the receiver has room again.

</details>

**5. Why might one 25 MB file download faster than 250 files of 100 KB each, fetched one after another?**

<details>
<summary>Show answer</summary>

<br/>

Each small file spends time on its own request, and perhaps a new connection. It may also finish before TCP has **reached full speed**.

</details>

---

**Previous:** [The TCP handshake](03-tcp-handshake.md) · [Contents](../README.md#contents) · **Next:** [DNS](../05-application/01-dns.md)

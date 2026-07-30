# Observing Network Traffic with Packet Capture

## Learning Objectives

By the end of this section you should be able to:
- Capture live traffic for the TCP and UDP programs built in Topics 2–3, using a packet capture tool
- Identify the three-way handshake, individual TCP segments, and UDP datagrams inside a capture
- Match specific header fields visible in the capture to the concepts from Module 01 (encapsulation) and Module 03 (TCP/UDP structure)

## Prerequisites

- [Building a UDP Client and Server](02-building-a-udp-client-and-server.md)
- [Building a TCP Client and Server](03-building-a-tcp-client-and-server.md)
- Module 01, Topic 5: [Protocol Layers and Encapsulation](../01-foundations-of-networking/05-protocol-layers-and-encapsulation.md)

## Motivation

Every previous topic in this course described headers, handshakes, and encapsulation as concepts on a page. This topic removes the last layer of abstraction: you'll watch the *actual bytes* your own programs sent travel across your own machine's network stack, with a tool that shows you the real TCP/UDP headers, in real time, for a connection you made yourself just a few minutes ago in Topics 2–3.

## Problem Statement

Everything in Modules 01–03 has been describing things that happen far below any application's visibility — an ordinary program never sees a SYN flag, a sequence number, or a checksum; the operating system and network stack handle all of it invisibly. To actually verify this course's claims against reality (rather than trusting them on faith), you need a tool that sits at a lower level than any application and can show you exactly what's flowing across the network interface.

## Concept

### Packet capture: seeing what the stack usually hides

A **packet capture tool** (this course uses **Wireshark**, a free, widely-used graphical tool, as the reference — command-line tools like `tcpdump` do the same underlying job) works by putting a network interface into a mode where it hands a copy of every passing frame up to the capture tool, in addition to its normal delivery — letting you see traffic your own applications never directly access.

### Setting up a capture

1. Install Wireshark (available for Windows, macOS, and Linux).
2. Start a capture on your **loopback interface** (since Topics 2–3's examples all used `127.0.0.1`) — on most systems this is named something like `lo` or `Loopback`.
3. In Wireshark's filter bar, type `tcp.port == 12000 or udp.port == 12000` to show only traffic relevant to this module's examples, filtering out unrelated background traffic.
4. Run the capture, then run first the UDP example (Topic 2), then the TCP example (Topic 3), from Topics 2–3.

### What you should see for the UDP example

Exactly **two** packets, total, for one client request/reply cycle:

```
No.  Source          Destination      Protocol  Info
1    127.0.0.1        127.0.0.1        UDP       53412 → 12000  Len=17
2    127.0.0.1        127.0.0.1        UDP       12000 → 53412  Len=17
```

Click on packet #1 and expand it in Wireshark's detail pane — you'll see the exact UDP header fields from Module 03, Topic 2 laid out explicitly: source port (an ephemeral port the operating system chose for the client, exactly as Topic 2's client-side code discussion predicted), destination port (`12000`, matching `SERVER_ADDRESS`), length, and checksum — with **no other packets at all** before or after this exchange. This is the clearest possible confirmation of Module 03, Topic 2's "no connection setup" claim: there is nothing in the capture before the actual data packet itself.

### What you should see for the TCP example

Considerably more packets, for the exact same simple "send one short message, get one reply" exchange:

```
No.  Source          Destination      Protocol  Info
1    127.0.0.1        127.0.0.1        TCP       53420 → 12000  [SYN]
2    127.0.0.1        127.0.0.1        TCP       12000 → 53420  [SYN, ACK]
3    127.0.0.1        127.0.0.1        TCP       53420 → 12000  [ACK]
4    127.0.0.1        127.0.0.1        TCP       53420 → 12000  [PSH, ACK]  Len=5
5    127.0.0.1        127.0.0.1        TCP       12000 → 53420  [ACK]
6    127.0.0.1        127.0.0.1        TCP       12000 → 53420  [PSH, ACK]  Len=5
7    127.0.0.1        127.0.0.1        TCP       53420 → 12000  [ACK]
8    127.0.0.1        127.0.0.1        TCP       53420 → 12000  [FIN, ACK]
9    127.0.0.1        127.0.0.1        TCP       12000 → 53420  [FIN, ACK]
10   127.0.0.1        127.0.0.1        TCP       53420 → 12000  [ACK]
```

This is Module 03, Topic 5's entire lifecycle, laid out in front of you, packet by packet:

| Packets | What's happening | Course reference |
|---|---|---|
| 1–3 | The three-way handshake (SYN, SYN-ACK, ACK) | Module 03, Topic 5 |
| 4–5 | The client's message, and the server's ACK confirming receipt | Module 03, Topic 6 (cumulative ACKs) |
| 6–7 | The server's reply, and the client's ACK confirming receipt | Same as above |
| 8–10 | Full-duplex teardown — each side's FIN, each individually acknowledged | Module 03, Topic 5 |

Click on packet #1 specifically and expand its TCP header details in Wireshark — you will see, laid out as actual field values, the exact structure from Module 03, Topic 5: a sequence number (the client's chosen initial sequence number), the SYN flag set, source and destination ports matching your program's addresses, and a window size value (Module 03, Topic 6's flow control field) — every field this course has described as an abstract concept, now visibly a specific number in a specific packet you generated yourself moments ago.

### A direct, visible confirmation of encapsulation

Expand any single packet fully in Wireshark's detail pane, and you'll see it displayed as nested layers, top to bottom — literally: an Ethernet/loopback frame header, then an IP header, then a TCP or UDP header, then the actual application data — **exactly** Module 01, Topic 5's encapsulation diagram, except this time it's real, captured bytes from your own machine, not an illustration.

## Real-World Analogy

If Modules 01–03 gave you a detailed blueprint of how a mail-sorting system works, this topic is the equivalent of standing inside the actual sorting facility with a clipboard, watching real letters arrive, get stamped, get sorted, and get sent onward — confirming with your own eyes that the blueprint accurately described what genuinely happens, rather than taking the blueprint's accuracy purely on faith.

## Advantages of Learning This Skill

- **Turns abstract protocol descriptions into directly verifiable, falsifiable claims** — you no longer have to take "TCP does a three-way handshake" on faith; you've watched it happen for a connection you made.
- **A genuinely essential real-world debugging skill** — professional network and backend engineers regularly use packet capture to diagnose problems (unexpected retransmissions, connection resets, unexpected extra round trips) no application-level logging alone can reveal.

## Limitations

- **Capturing on a shared or production network requires care and, often, explicit authorization** — capturing traffic that isn't your own (or that belongs to others on a shared network) raises real privacy and, in many contexts, legal considerations; this topic's exercise deliberately stays confined to your own loopback interface and your own locally-run programs specifically to avoid this concern entirely.
- **Modern encrypted traffic (HTTPS/TLS, Module 09) hides application-layer content from a packet capture**, even though the underlying TCP/IP headers remain fully visible — capturing your own unencrypted Topics 2–3 examples sidesteps this, but it's worth knowing in advance that most real-world web traffic won't show readable application content this way.

## Best Practices

- Always apply a specific capture filter (like this topic's `tcp.port == 12000 or udp.port == 12000`) rather than capturing all traffic indiscriminately — an unfiltered capture on a busy machine can be overwhelming and make it hard to find the specific exchange you care about.
- When learning a new protocol in the future, make it a habit to actually capture and inspect a live example, the same way this topic did for TCP/UDP — it's one of the fastest ways to confirm your understanding of any protocol is actually correct, not just plausible-sounding.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "A UDP exchange should show a handshake in the capture too, since all network exchanges are basically similar." | The capture will show precisely zero setup packets before UDP's actual data — this is the single clearest, most direct confirmation that UDP genuinely has no connection setup, exactly as Module 03, Topic 2 described. |
| "The number of packets in the TCP capture should match the number of `send`/`recv` calls in the code." | The handshake and teardown (6 of this example's 10 packets) exist entirely below the application's visibility — the application code in Topic 3 only issued a handful of `send`/`recv`/`connect`/`accept` calls, but the underlying protocol generates additional packets the application never directly sees or controls. |
| "Packet capture lets you read the contents of encrypted (HTTPS) traffic." | A capture tool sees the TCP/IP headers regardless of encryption, but the application-layer payload of encrypted traffic remains unreadable without the relevant keys — Module 09 covers exactly why. |

## Interview Questions

1. **Q: If you captured traffic for this module's UDP example and its TCP example side by side, what is the single most obvious structural difference you'd see?**
   A: The UDP capture shows exactly the data packets themselves with nothing before them; the TCP capture shows several additional packets before any data at all (the three-way handshake) and after the data (full-duplex teardown) — a direct, visible confirmation of the connectionless vs. connection-oriented distinction from Module 03.

2. **Q: Why does even a trivial "send one short message, get one reply" TCP exchange generate 10 packets rather than 2?**
   A: Because TCP's connection-oriented service requires an explicit three-way handshake (3 packets) before any data flows, cumulative acknowledgments for each direction's data (adding packets beyond the raw data itself), and a full-duplex teardown (4 more packets) — all of which happen below the application's visibility, in addition to the actual application data exchange.

3. **Q: What would you expect to NOT be readable in a packet capture of real-world HTTPS traffic, compared to this module's plain-text examples?**
   A: The application-layer payload (the actual HTTP request/response content) — TLS encryption (Module 09) protects it, even though the underlying TCP/IP headers (source/destination ports, sequence numbers, flags) remain just as visible as in this module's unencrypted examples.

## Summary

- A **packet capture tool** (this course uses Wireshark) lets you see actual network traffic below the level any application normally has access to.
- Capturing this module's own UDP and TCP examples directly confirms, with real captured packets, everything Module 03 described conceptually: UDP's complete lack of setup traffic, and TCP's three-way handshake, cumulative acknowledgments, and full-duplex teardown.
- Expanding any captured packet shows Module 01's encapsulation model as literal, nested header layers — the clearest possible bridge between this course's theory and observable reality.

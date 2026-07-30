# Module 04 Summary

## Topic Coverage Verification

Every topic promised in the [Module Overview](00-module-overview.md) has been covered:

- [x] **The Socket API and the Programming Model** — the general socket lifecycle, `SOCK_DGRAM` vs. `SOCK_STREAM`, and why a TCP server's listening socket differs from its per-connection sockets
- [x] **Building a UDP Client and Server** — a full working example demonstrating no setup, destination-only demultiplexing, and message-oriented transfer
- [x] **Building a TCP Client and Server** — a full working example demonstrating the handshake inside `connect`/`accept`, and the critical, commonly-missed lack of message-boundary guarantees
- [x] **Observing Network Traffic with Packet Capture** — using Wireshark to directly verify the handshake, headers, and encapsulation from Modules 01 and 03 against real captured packets

## Practical Connections

- **Every backend framework's request handler** you'll ever use professionally is, underneath, exactly this module's TCP server pattern (a listening socket, an `accept` loop, per-connection handling) with a great deal of convenience code layered on top.
- **A "connection reset" or "broken pipe" error** in real production code is a direct, practical instance of the TCP teardown/close behavior from Topic 3 — now something you've triggered and observed yourself, not just read about.
- **Debugging "my messages are getting garbled/merged together" in a custom TCP-based protocol** is, essentially always, a missing- or incorrect-framing bug exactly like the one Topic 3 deliberately demonstrated — a bug class you can now recognize instantly, rather than treating it as a mysterious network fault.
- **Reaching for Wireshark (Topic 4)** is a standard professional debugging step whenever application-level logs can't explain a networking problem — you now have hands-on experience with exactly this tool.

## Frequently Confused Concepts (Recap)

| Confused pair | The distinction |
|---|---|
| `sendto`/`recvfrom` (UDP) vs. `send`/`recv` (TCP) | UDP's calls preserve message boundaries and include sender addressing per-call; TCP's calls operate on an addressless, boundary-less byte stream tied to an already-established connection |
| A TCP server's listening socket vs. its accepted sockets | The listening socket only ever accepts new connections; each `accept` call returns a separate, dedicated socket for one specific client |
| "TCP is reliable" vs. "TCP preserves message boundaries" | These are separate properties — TCP guarantees the former (Module 03) but explicitly not the latter, as Topic 3's demonstration showed directly |
| A packet capture of UDP traffic vs. TCP traffic | UDP shows only the data packets themselves; TCP shows additional handshake and teardown packets surrounding the same amount of actual application data |

## What's Next

Modules 02–04 assumed the network layer could always get a packet from one host to another, anywhere on the Internet, and that a router always knows which outgoing link gets a packet one hop closer to its destination — without ever explaining how. **Module 05 — Network Layer: Data Plane** opens exactly that assumption: how IP addressing actually works, how a router decides where to forward a packet using nothing but a forwarding table, and what happens when far more devices need addresses than IPv4 was ever designed to support.

Type **"Continue"** when you're ready for Module 05.

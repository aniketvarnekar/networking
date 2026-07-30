# The Socket API and the Programming Model

## Learning Objectives

By the end of this section you should be able to:
- Explain the general lifecycle every socket-based program follows
- Explain how `SOCK_DGRAM` and `SOCK_STREAM` map onto UDP and TCP
- Explain the structural difference between a UDP program's flow and a TCP program's flow, before writing either

## Prerequisites

- Module 02, Topic 1: [Network Application Architectures and the Socket Interface](../02-application-layer/01-network-application-architectures-and-the-socket-interface.md)
- Module 03 in full (especially Topic 5's connection setup, and Topic 2's UDP characteristics)

## Motivation

Module 02 introduced the socket as a concept — "a door between an application and the transport layer." This topic makes that concept concrete and mechanical: the exact sequence of operations every socket program performs, in a specific order, and why that order is what it is. Once this lifecycle is clear, Topics 2–3's actual code will read as a direct, literal implementation of ideas you already understand, not new material.

## Problem Statement

An operating system needs to expose the abstract idea of "a socket" as an actual, callable API that a program can use — with concrete operations for creating one, telling it what protocol and addressing to use, and actually sending/receiving data through it. Because UDP (Module 03, Topic 2) and TCP (Module 03, Topics 5–7) are such different services — one connectionless and message-oriented, one connection-oriented and stream-oriented — the exact sequence of operations needed differs meaningfully between them, even though both start from the same basic socket API.

## Concept

### The socket lifecycle, in general

Regardless of protocol, a socket-based program follows some version of this sequence:

1. **Create** a socket — tell the operating system "I want a new communication endpoint," specifying the address family (e.g., IPv4) and the socket type (which protocol).
2. **Bind** (servers only, always; clients, only occasionally) — associate the socket with a specific local address and port number, so the operating system knows where to deliver incoming data addressed there.
3. **Establish communication** — this step is exactly where UDP and TCP diverge (see below).
4. **Send / receive data**.
5. **Close** the socket — release the operating system resources associated with it.

### `SOCK_DGRAM` vs. `SOCK_STREAM`

When creating a socket, a program specifies a socket type, and this single choice is precisely what selects UDP or TCP underneath:

| Socket type | Transport protocol | Behavior |
|---|---|---|
| **`SOCK_DGRAM`** | UDP (Module 03, Topic 2) | Connectionless; each `send`/`receive` operation transfers one discrete message (datagram); no guarantee of delivery or order |
| **`SOCK_STREAM`** | TCP (Module 03, Topics 5–7) | Connection-oriented; data is a continuous byte stream with no built-in message boundaries; reliable and in-order (within the limits Module 03 described) |

This single flag is the entire reason this course places socket programming *after* Module 03 rather than before it — without understanding what UDP and TCP each actually guarantee, `SOCK_DGRAM` vs. `SOCK_STREAM` would be an arbitrary-seeming choice between two constants, rather than a direct, meaningful selection between two transport services you already deeply understand the trade-offs of.

### Where UDP and TCP programs diverge: step 3

**For a `SOCK_DGRAM` (UDP) program**, there is no "establish communication" step at all, matching UDP's connectionless nature (Module 03, Topic 2) — a socket can send a message to any destination address immediately after being created, with no setup exchange first.

**For a `SOCK_STREAM` (TCP) program**, step 3 differs sharply between the client and the server, directly reflecting Module 03 Topic 5's three-way handshake:
- The **server** must `bind` to a known address/port, then `listen` (declare itself willing to accept incoming connection attempts), then `accept` (block, waiting for a client's connection attempt to complete the handshake, at which point it receives a *new*, separate socket specifically representing that one client's connection).
- The **client** calls `connect`, specifying the server's address — this single call is what actually triggers and completes the entire three-way handshake (Module 03, Topic 5) before returning control to the program, at which point the connection is fully established and ready for data.

```
UDP (SOCK_DGRAM):                      TCP (SOCK_STREAM):

 Client            Server               Client                Server
   │                  │                    │                      │
 create             create               create                 create
   │                  │                    │                      │
   │               bind, then              │                    bind
   │               just wait               │                      │
   │               to receive              │                    listen
   │                  │                    │                      │
 sendto ──────────▶ recvfrom            connect ─── (3-way    ─▶ accept
   │                  │                    │        handshake)     │
   │                  │                    │                       │
 (no setup            │                (connection now         (accept returns a NEW
  needed at            │                  fully open)            socket for THIS
  all)                                      │                    specific client)
                                            │                       │
                                          send/recv ◀────────────▶ send/recv
```

### Why the server gets a *new* socket on `accept`

A subtlety worth flagging before Topic 3's code makes it concrete: a TCP server's original listening socket is used **only** for accepting new connections — every time `accept` succeeds, it hands back a **separate, new socket** specifically representing that one client's connection, while the original listening socket keeps listening for *further* new clients. This is precisely why a single TCP server, listening on one port, can maintain many independent, simultaneous client connections at once — a direct, code-level manifestation of Module 03 Topic 1's explanation of TCP's 4-tuple-based demultiplexing (each accepted connection's socket is distinguished by its client's specific IP/port, even though they all arrived at the same server port).

## Real-World Analogy

A `SOCK_DGRAM` socket is like a mail slot in a door: you can just post a letter through it whenever you like, addressed to wherever you like, with no prior arrangement — and the recipient's own mail slot just receives whatever comes through, unable to tell in advance who exactly is about to send something next. A `SOCK_STREAM` server is like a receptionist at a business's front desk: the desk itself (the listening socket) never actually holds a conversation with anyone — its only job is greeting each new visitor and handing them off to a dedicated staff member (a newly `accept`-ed socket) who then has an actual, ongoing, private conversation with that one specific visitor, while the receptionist immediately goes back to watching the door for the next visitor.

## Advantages of This Design

- **A single, consistent API concept** (create → [bind] → establish → send/receive → close) covers both protocols, with the meaningful differences localized to exactly the "establish communication" step.
- **The listening-socket / per-connection-socket split (TCP)** lets a server handle many simultaneous clients cleanly, without any single socket needing to represent more than one conversation at a time.

## Limitations

- **The lifecycle is a general model, not a strict universal rule** — real socket APIs have additional options, error-handling requirements, and platform-specific quirks not covered by this simplified model, though the core sequence holds for the overwhelming majority of ordinary client/server programs.
- **Understanding the lifecycle doesn't yet tell you how to structure application-level data** — Topic 3 covers a real, practical consequence of TCP's byte-stream nature (no built-in message boundaries) that this topic's lifecycle description alone doesn't reveal.

## Best Practices

- Before writing any socket code, explicitly decide `SOCK_DGRAM` vs. `SOCK_STREAM` based on Module 03's requirements table (reliability, timing, ordering needs) — never default to one out of habit without that reasoning.
- Remember that a TCP server's listening socket and its per-client accepted sockets are genuinely different objects serving genuinely different roles — conflating them is a common source of confusion when first writing TCP server code (Topic 3).

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "A UDP program needs to call something like `connect` before sending data." | UDP is connectionless (Module 03, Topic 2) — a `SOCK_DGRAM` socket can send to any address immediately, with no setup step, matching UDP's lack of a handshake. |
| "A TCP server handles all its clients through one single socket." | The listening socket only accepts new connections; each successful `accept` call produces a separate, new socket dedicated to that one client's connection — the server typically ends up managing many sockets simultaneously, not one. |
| "`SOCK_DGRAM` and `SOCK_STREAM` are just naming conventions with no real behavioral difference." | They select fundamentally different transport protocols (UDP vs. TCP) with all the behavioral differences Module 03 described in depth — reliability, ordering, connection setup, and message vs. stream semantics. |

## Interview Questions

1. **Q: What determines whether a socket uses UDP or TCP underneath?**
   A: The socket type specified at creation — `SOCK_DGRAM` selects UDP (connectionless, message-oriented); `SOCK_STREAM` selects TCP (connection-oriented, byte-stream-oriented).

2. **Q: Why does a TCP server's `accept` call return a different socket than the one it called `listen` on?**
   A: The listening socket's sole job is accepting new incoming connection attempts; each accepted connection gets its own dedicated socket so the server can manage many simultaneous client connections independently, while the original listening socket remains free to accept further new clients.

3. **Q: Why doesn't a UDP-based program need anything resembling TCP's `connect`/`accept` step?**
   A: UDP is connectionless (Module 03, Topic 2) — there's no handshake or setup phase to perform; a `SOCK_DGRAM` socket can send a message to any destination address as soon as it exists.

## Summary

- Every socket program follows some version of: create → [bind] → establish communication → send/receive → close.
- **`SOCK_DGRAM`** selects UDP (no setup step at all); **`SOCK_STREAM`** selects TCP (a client `connect`s, triggering the three-way handshake; a server `bind`s, `listen`s, then `accept`s).
- A TCP server's listening socket and its per-client accepted sockets are distinct objects with distinct roles, enabling one server to serve many simultaneous clients.

# Building a UDP Client and Server

## Learning Objectives

By the end of this section you should be able to:
- Write, run, and explain a complete UDP client and server in Python
- Point to exactly which line of code corresponds to which concept from Module 03, Topic 2
- Explain what happens (and what doesn't happen) when the server isn't running when the client sends

## Prerequisites

- [The Socket API and the Programming Model](01-the-socket-api-and-the-programming-model.md)
- Module 03, Topic 2: [UDP: Connectionless Transport](../03-transport-layer/02-udp-connectionless-transport.md)

## Motivation

This is where UDP stops being a paragraph of theory and becomes something you run and watch work (or fail) on your own machine. Every line of this code is a direct, literal expression of a specific fact from Module 03, Topic 2 — by the end, you should be able to point at the code and say exactly which UDP property each line demonstrates.

## Setup

Save these as two separate files: `udp_server.py` and `udp_client.py`. Run the server first, in one terminal window; run the client afterward, in a second terminal window, while the server is still running.

## The Server: `udp_server.py`

```python
import socket

SERVER_ADDRESS = ('127.0.0.1', 12000)   # (1)

server_socket = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)   # (2)
server_socket.bind(SERVER_ADDRESS)                                 # (3)

print(f"UDP server listening on {SERVER_ADDRESS}")

while True:                                                         # (4)
    message, client_address = server_socket.recvfrom(2048)          # (5)
    print(f"Received from {client_address}: {message.decode()}")

    reply = message.decode().upper().encode()                       # (6)
    server_socket.sendto(reply, client_address)                     # (7)
```

**Line by line:**

1. `SERVER_ADDRESS` is a tuple of (IP address, port number) — exactly the two-part addressing scheme from Module 02, Topic 1 (host + process). `127.0.0.1` is the "loopback" address, meaning "this same machine" — used here so the example runs entirely locally, with no real network required.
2. `socket.socket(socket.AF_INET, socket.SOCK_DGRAM)` creates the socket. `AF_INET` means "use IPv4 addressing"; `SOCK_DGRAM`, per Topic 1, selects **UDP**.
3. `bind` associates this socket with the specific local address and port, so the operating system knows to deliver anything arriving at `127.0.0.1:12000` to this socket.
4. The server loops **forever**, ready to handle any number of incoming messages, one at a time, in the order they arrive.
5. `recvfrom` blocks (waits) until a UDP datagram arrives, then returns both the message's contents and the sender's own (IP, port) — notice the server never had to be told in advance who would contact it; this is exactly UDP's destination-only demultiplexing from Module 03, Topic 1: the server accepts a datagram from *any* sender, and only learns who sent it upon receipt.
6. A trivial "application-layer protocol" for this example: uppercase whatever text was received.
7. `sendto` sends the reply directly back to whichever address the incoming message came from — using the address `recvfrom` just handed back, with **no persistent connection state** required to do this (Module 03, Topic 2's connectionless nature, concretely).

## The Client: `udp_client.py`

```python
import socket

SERVER_ADDRESS = ('127.0.0.1', 12000)

client_socket = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)   # (1)

message = input("Enter a message to send: ")

client_socket.sendto(message.encode(), SERVER_ADDRESS)              # (2)

reply, server_address = client_socket.recvfrom(2048)                # (3)
print(f"Server replied: {reply.decode()}")

client_socket.close()                                               # (4)
```

**Line by line:**

1. The client creates its own `SOCK_DGRAM` socket — notice it does **not** call `bind` at all. The operating system silently assigns it an arbitrary, available local port automatically (an **ephemeral port**) — the client doesn't need a well-known, fixed port the way the server does, since nothing needs to find *it* by address in advance.
2. `sendto` sends the message directly to the server's known address — with **no prior setup call of any kind**. This is precisely Module 03, Topic 2's "no connection setup delay" advantage of UDP, made concrete: the very first line of network activity in this program is the actual data being sent, not a handshake.
3. The client then waits for a reply — but notice there is nothing in this program that **guarantees** a reply will ever come. If the server isn't running, or the reply is lost in transit, this line will simply block forever (or, on some systems/configurations, eventually raise a network-unreachable-style error) — the client itself has implemented **zero** reliability, exactly matching Module 03, Topic 2's description of what UDP does and does not guarantee.
4. Closing the socket releases its resources.

## What Happens If the Server Isn't Running

Try stopping the server, then running the client alone. Depending on your operating system, one of two things typically happens: the client hangs indefinitely at the `recvfrom` call (waiting for a reply that will genuinely never arrive, since nothing is listening), or — on many systems — the client eventually receives an ICMP-based "port unreachable" style error back from the operating system (a network-layer signal, previewing Module 06's ICMP topic, that something tried to reach a port nobody is listening on). Either way, **the UDP protocol itself does nothing to detect or report this failure** — any such error you observe is coming from the operating system/network layer noticing the problem, not from any reliability mechanism inside UDP itself, which (per Module 03, Topic 2) has none.

## What This Program Demonstrates, Concretely

| Module 03, Topic 2 concept | Where it shows up in this code |
|---|---|
| No connection setup | The client's very first network operation is `sendto` — no handshake call precedes it |
| Destination-only demultiplexing | The server's `recvfrom` accepts a message from *any* client without prior knowledge of who would send it |
| No reliability guarantee | Nothing in either program detects or recovers from a lost message — if the reply never arrives, the client simply waits forever |
| Message-oriented (not stream-oriented) | Each `sendto`/`recvfrom` pair transfers exactly one complete message, with clear boundaries — contrast this directly with Topic 3's TCP example, where message boundaries are notably absent |

## Best Practices

- Run this exact example with the server intentionally stopped, at least once, specifically to observe UDP's total lack of failure feedback for yourself — reading about it and watching your own client hang waiting for a reply that will never come are genuinely different levels of understanding.
- Never build a UDP-based application that silently assumes a reply will always come back — as demonstrated here, nothing prevents an indefinite, silent wait unless the application itself adds a timeout and retry mechanism (a miniature, from-scratch instance of Module 03, Topic 3's reliability principles, if your application actually needs them).

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "The client's `recvfrom` call proves UDP guarantees a reply." | It proves nothing of the sort — that line will simply block forever if no reply ever arrives; UDP itself provides no mechanism to prevent or even detect this. |
| "The server needs to know which clients will contact it in advance." | The server's `bind` only reserves its *own* address/port; it accepts incoming messages from any sender, learning the sender's address only upon receiving each message via `recvfrom`. |
| "This program has message framing, the same way we'll need for TCP." | UDP inherently preserves message boundaries — each `sendto` call corresponds to exactly one `recvfrom` call on the other end, with no manual framing needed; Topic 3 shows exactly why this is *not* automatically true for TCP. |

## Interview Questions

1. **Q: In this UDP example, what indicates that no connection setup occurs before data is sent?**
   A: The client's first and only network operation before sending is `sendto` — there's no preceding handshake or `connect` call, unlike the TCP example in Topic 3.

2. **Q: Why doesn't the UDP server need to call anything like `listen` or `accept`?**
   A: Those calls exist specifically to manage TCP's connection-oriented semantics (Module 03, Topic 5); UDP is connectionless, so a socket simply calls `recvfrom` to receive whatever datagram arrives next, from whichever sender happens to send it.

3. **Q: If the server is stopped and the client sends a message, what does UDP itself do to inform the client?**
   A: Nothing — UDP has no built-in mechanism to detect or report this. Any error the client observes (or the indefinite hang, if none occurs) comes from the operating system/network layer noticing the destination is unreachable, not from any feature of UDP itself.

## Summary

- This UDP client/server pair demonstrates, in real running code, exactly what Module 03 Topic 2 described conceptually: no connection setup, destination-only demultiplexing, complete lack of built-in reliability, and message-oriented (not stream-oriented) transfer.
- Running this with the server deliberately stopped is the clearest possible demonstration of "UDP provides zero guarantees" — the client simply waits, because nothing in the protocol will ever tell it otherwise.

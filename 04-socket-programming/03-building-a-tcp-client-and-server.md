# Building a TCP Client and Server

## Learning Objectives

By the end of this section you should be able to:
- Write, run, and explain a complete TCP client and server in Python
- Point to exactly which line of code corresponds to the three-way handshake and connection lifecycle from Module 03, Topic 5
- Explain, with a concrete demonstration, why TCP has no built-in message boundaries and what an application must do about it

## Prerequisites

- [The Socket API and the Programming Model](01-the-socket-api-and-the-programming-model.md)
- [Building a UDP Client and Server](02-building-a-udp-client-and-server.md) — the contrast with this topic is a large part of the point
- Module 03, Topics 5–6: [TCP Connection Management](../03-transport-layer/05-tcp-connection-management.md), [TCP Reliable Delivery and Flow Control](../03-transport-layer/06-tcp-reliable-delivery-and-flow-control.md)

## Motivation

If Topic 2 made UDP's connectionless, message-oriented nature concrete, this topic does the same for TCP's connection-oriented, byte-stream nature — including one genuinely surprising, very commonly misunderstood consequence: TCP will happily deliver your data correctly and in order, while still completely scrambling where one "message" ends and the next begins, unless your application does something about it.

## Setup

Save these as `tcp_server.py` and `tcp_client.py`. Run the server first; run the client afterward, while the server is still running.

## The Server: `tcp_server.py`

```python
import socket

SERVER_ADDRESS = ('127.0.0.1', 12000)

listening_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)   # (1)
listening_socket.bind(SERVER_ADDRESS)                                  # (2)
listening_socket.listen(5)                                             # (3)

print(f"TCP server listening on {SERVER_ADDRESS}")

while True:
    connection_socket, client_address = listening_socket.accept()      # (4)
    print(f"Accepted connection from {client_address}")

    data = connection_socket.recv(2048)                                 # (5)
    print(f"Received: {data.decode()}")

    reply = data.decode().upper().encode()
    connection_socket.send(reply)                                       # (6)

    connection_socket.close()                                           # (7)
```

**Line by line:**

1. `SOCK_STREAM` selects TCP (Topic 1).
2. `bind` reserves the server's well-known address/port, same as the UDP example.
3. `listen(5)` declares this socket willing to *accept* incoming connection attempts, with `5` specifying how many pending connections may queue up waiting to be accepted — this is the point where the server becomes ready to participate in Module 03 Topic 5's three-way handshake, but no handshake has happened yet.
4. `accept` **blocks** until a client completes a three-way handshake with this server. When it returns, the handshake (Module 03, Topic 5) has already fully completed — `connection_socket` is a **new**, separate socket dedicated entirely to this one client's connection (Topic 1's key distinction), while `listening_socket` remains free to accept further clients.
5. `recv` reads bytes that have arrived on this established connection — notice this is fundamentally different from UDP's `recvfrom`: there's no sender address returned here at all, because the connection itself (this specific socket) already implicitly identifies exactly who the sender is, for the entire lifetime of the connection.
6. `send` writes bytes back on the same established connection.
7. Closing `connection_socket` begins TCP's teardown process (Module 03, Topic 5's FIN/ACK exchange) for **this specific client's connection only** — the listening socket is unaffected and keeps accepting others.

## The Client: `tcp_client.py`

```python
import socket

SERVER_ADDRESS = ('127.0.0.1', 12000)

client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)   # (1)
client_socket.connect(SERVER_ADDRESS)                                # (2)

message = input("Enter a message to send: ")
client_socket.send(message.encode())                                 # (3)

reply = client_socket.recv(2048)                                     # (4)
print(f"Server replied: {reply.decode()}")

client_socket.close()                                                # (5)
```

**Line by line:**

1. `SOCK_STREAM` again selects TCP.
2. `connect` is the single call that actually **triggers and completes the entire three-way handshake** (Module 03, Topic 5) before returning — by the time this line finishes executing, both sides have exchanged SYN, SYN-ACK, and ACK, and the connection is fully established. This is the single clearest code-level contrast with Topic 2's UDP client, which had no equivalent call at all.
3. `send` writes bytes onto the now-open connection.
4. `recv` reads the server's reply.
5. `close` begins this client's side of the teardown exchange.

## The Critical Difference: TCP Has No Message Boundaries

Run both programs and send a short message — it will work exactly as you'd expect, and it's easy to walk away thinking TCP behaves just like UDP, just "with a connection." **It does not.** Here is the exact, concrete problem, previewed conceptually in Module 03's introduction to byte streams (Topic 6):

Suppose the client instead called `send` **twice in a row**, quickly, with two separate short messages: `client_socket.send(b"Hello")` followed immediately by `client_socket.send(b"World")`. On the receiving end, a single `recv` call might return `b"HelloWorld"` as one chunk — or it might return `b"Hell"` and then `b"oWorld"` in two separate chunks — **TCP makes absolutely no promise about how your `send` calls line up with the receiver's `recv` calls.** It guarantees only that the *bytes themselves* arrive correctly and in order (Module 03, Topics 3–4's reliability guarantee) — it treats the data as one continuous, undifferentiated stream, with **no concept of "messages" at all**, exactly as Module 03, Topic 6 stated.

This is the single most common, most consequential mistake beginners make with TCP sockets: assuming that because UDP's `sendto`/`recvfrom` preserved message boundaries (Topic 2), TCP's `send`/`recv` must too. **It does not**, and any real TCP-based application protocol (including HTTP, Module 02, Topic 2) has to solve this itself, typically using one of:

| Framing strategy | How it works | Real-world example |
|---|---|---|
| **Length-prefixing** | Send the message's length first (in a fixed-size field), then the message itself; the receiver reads the length, then reads exactly that many bytes | Many binary protocols |
| **Delimiters** | Use a special character/sequence (like a newline) to mark the end of a message; the receiver reads until it sees the delimiter | Line-based text protocols |
| **Explicit end markers in the format itself** | The message format itself defines where it ends (e.g., an HTTP response's `Content-Length` header, Module 02, Topic 2) | HTTP |

This is precisely why Module 02, Topic 2's HTTP response header included a `Content-Length` field — that field is HTTP's own answer to exactly this problem: since the underlying TCP connection has no concept of message boundaries, HTTP itself must tell the receiver exactly how many bytes of body to read before considering the response complete.

## Real-World Analogy

UDP is like a series of separate, sealed envelopes, each one arriving with its contents clearly bounded by the envelope itself — you always know exactly where one letter ends and the next begins. TCP is like a single, continuous scroll of paper being fed through a slot, one word at a time, over an ongoing conversation — if the sender wrote two separate short notes, one right after another, onto that same continuous scroll, the reader on the other end sees an unbroken stream of text and has no built-in way to know where the first note ended and the second began, unless the notes themselves included something explicit (a line break, a stated word count) marking that boundary.

## Advantages of This Design

- **Byte-stream abstraction is simpler and more flexible** for applications that genuinely want to send a continuous flow of data (e.g., a large file transfer) without needing to think in terms of discrete messages at all.
- **Reliability guarantees (Module 03, Topics 3–4, 6) apply uniformly to the whole stream**, without needing special handling per message.

## Limitations / Failure Modes

- **Every TCP-based application protocol must implement its own framing** — this is genuinely extra work compared to UDP, and a real, common source of bugs (partial reads, unexpectedly merged messages) for anyone who assumes otherwise.
- **A single `recv` call may return a partial message, a whole message, multiple messages, or a partial-plus-whole combination** — application code must be written to handle all of these possibilities in a loop, not assume any single `recv` call maps cleanly onto any single logical message.

## Best Practices

- Never assume a single `send` call on the sender's side corresponds to a single `recv` call on the receiver's side over TCP — always implement explicit framing (length-prefixing, delimiters, or a self-describing format) for any real TCP-based application protocol.
- When debugging a TCP-based application that seems to "randomly" merge or split messages, suspect missing or incorrect framing logic first — this is almost always the actual cause, not a network fault.

## Common Mistakes

| Mistake | Why it's wrong |
|---|---|
| "TCP preserves message boundaries the same way UDP does, since it's more reliable overall." | Reliability (correct, in-order bytes) and message-boundary preservation are entirely separate properties — TCP provides the former but explicitly not the latter; UDP happens to provide the latter (each `sendto` maps to one `recvfrom`) despite providing none of the former. |
| "A single `recv` call always returns exactly one message." | It returns however many bytes happen to be available at that moment, with no relationship to how the sender's `send` calls were divided — an application must implement its own framing to recover message boundaries reliably. |
| "The three-way handshake happens somewhere inside `send`, on the first message." | It's entirely completed inside the `connect` call (client) / by the time `accept` returns (server) — by the time any `send`/`recv` call happens, the handshake is long finished. |

## Interview Questions

1. **Q: Which single line of this TCP client code triggers the three-way handshake, and when does it complete?**
   A: The `connect` call — it blocks until the entire three-way handshake (SYN, SYN-ACK, ACK) has completed, and only returns once the connection is fully established.

2. **Q: If a sender calls `send` twice in quick succession with two short messages, can the receiver be certain a single `recv` call will return exactly one of those messages?**
   A: No — TCP provides no message-boundary guarantee at all; a single `recv` call might return part of one message, both messages concatenated together, or any other split, since TCP treats the data as one continuous byte stream.

3. **Q: Name two general strategies an application can use to recover message boundaries over a TCP connection.**
   A: Length-prefixing (send the message's length before the message itself, so the receiver knows exactly how many bytes to read) and delimiter-based framing (mark the end of each message with a special character/sequence, like a newline, that the receiver scans for) — HTTP (Module 02) uses a closely related strategy via its `Content-Length` header.

## Summary

- This TCP client/server pair demonstrates the three-way handshake happening concretely inside `connect`/`accept`, and the server's listening socket vs. per-connection socket split from Topic 1.
- TCP's `send`/`recv` provide **no message-boundary guarantee** — only correct, in-order bytes — which is a genuinely different property from UDP's message-preserving `sendto`/`recvfrom` (Topic 2).
- Any real TCP-based application protocol must implement its own framing (length-prefixing, delimiters, or a self-describing format like HTTP's `Content-Length`) to recover message boundaries.

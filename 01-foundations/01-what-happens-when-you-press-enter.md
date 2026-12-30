# What happens when you press Enter

[Home](../README.md) › [Part 1: Foundations](README.md) › Chapter 1

**In this chapter you'll learn:**

- what each part of a URL means
- the main steps between pressing Enter and seeing a page
- where the time goes while you wait
- how to watch those steps happen on your own computer

**Helpful to know first:** nothing. This is the starting point, and it's meant to be a rough map. Every step here gets its own chapter later, so don't worry if some details feel thin.

## The problem

You type `https://www.example.com` and press Enter. A moment later, a page appears.

The page was stored on another computer, called a **server**, which might be on the other side of the world. In that moment, your browser had to:

1. work out **where** that computer is
2. **connect** to it
3. make sure nobody in between can **read or change** what is sent
4. **ask** for the page, and receive it
5. turn what came back into something you can **see**

## An everyday analogy

Imagine ordering a book by phone from a shop you've only heard of by name:

| Ordering a book | Loading a page |
|---|---|
| Look up the shop's phone number | **DNS** finds the server's address |
| Call, and wait for someone to pick up | **TCP** opens a connection |
| Check it's really the shop, and switch to a private line | **TLS** checks the server's identity and encrypts the conversation |
| Ask for the book you want | **HTTP** asks for the page |
| The book arrives and you read it | The browser displays the page |

**Where the analogy breaks down:** a book arrives in one parcel. A web page is cut into many small pieces that travel separately and are put back together at your end. One page also usually means dozens of orders, not one.

## First, read the address

A **URL** (Uniform Resource Locator) is the full address of something on the web. Your browser starts by splitting it into parts:

![The URL https://www.example.com:443/notes/page.html?lang=en#summary, split into scheme, host, port, path, query and fragment.](images/01-what-happens-when-you-press-enter-url-parts.svg)

| Part | Example | What it tells the browser |
|---|---|---|
| **Scheme** | `https` | Which rules to use for the conversation |
| **Host** | `www.example.com` | The name of the server to contact |
| **Port** | `443` | Which "door" to use on that server. It's usually left out, because HTTPS uses 443 by default |
| **Path** | `/notes/page.html` | Which page you want |
| **Query** | `lang=en` | Extra details for the server |
| **Fragment** | `summary` | Which section to scroll to. The browser keeps this to itself and never sends it to the server |

If what you typed doesn't look like an address, the browser sends it to a search engine instead.

## The journey, step by step

```mermaid
sequenceDiagram
    participant B as Your<br/>browser
    participant D as DNS<br/>server
    participant S as Web<br/>server
    B->>D: Where is www.example.com?
    D->>B: At 203.0.113.80
    Note over B,S: TCP: open a connection
    B->>S: Can we talk?
    S->>B: Yes. Can you hear me?
    B->>S: Yes
    Note over B,S: TLS: make it private
    B->>S: Let's agree on secret keys
    S->>B: Agreed, and here is proof of who I am
    Note over B,S: HTTP: get the page
    B->>S: GET /notes/page.html
    S->>B: 200 OK, here it is
```

### Step 1: Find the server (DNS)

Computers find each other using numbers called **IP addresses**, such as `203.0.113.80`. People prefer names. **DNS** (Domain Name System) turns the name into the number.

Your browser and computer remember recent answers, so this step is often skipped. Keeping a copy of an answer to reuse it later is called **caching**.

### Step 2: Open a connection (TCP)

Your computer and the server exchange three short messages to agree that they can hear each other. This is the **TCP handshake**. From here on, TCP makes sure that everything arrives complete and in the right order.

### Step 3: Make it private (TLS)

The "s" in `https` stands for "secure". **TLS** (Transport Layer Security) does two jobs:

- it checks that the server really is `www.example.com`, using a **certificate**
- it agrees on secret keys, so that anyone in between sees only scrambled data

### Step 4: Ask for the page (HTTP)

Now the browser can finally ask for what you wanted, using **HTTP** (Hypertext Transfer Protocol). Simplified, the request looks like this:

```http
GET /notes/page.html?lang=en HTTP/1.1
Host: www.example.com
```

The server replies with a **status code** and the page itself. `200` means "OK", and `404` means "not found".

### Step 5: Build the page

The reply is **HTML**, a text file that describes the page. As the browser reads it, it finds that it also needs images, styles, fonts and scripts, and requests each of those too. It reuses the open connection where it can, so it doesn't have to repeat steps 1 to 3 every time.

## A worked example: where does the time go?

Suppose the DNS lookup takes 20 ms (milliseconds, or thousandths of a second), a message takes 50 ms to reach the server and come back, and the server needs 30 ms to prepare the page.

![A timeline: DNS from 0 to 20 ms, TCP from 20 to 70, TLS from 70 to 120, the HTTP round trip from 120 to 170, and server time for the last 30 ms.](images/01-what-happens-when-you-press-enter-timeline.svg)

| Step | Time | Running total |
|---|---|---|
| DNS lookup | 20 ms | 20 ms |
| TCP handshake | 50 ms | 70 ms |
| TLS handshake | 50 ms | 120 ms |
| HTTP request and reply travelling | 50 ms | 170 ms |
| Server preparing the page | 30 ms | 200 ms |

The first piece of the page arrives after **200 ms**, and only 30 ms of that was the server doing any work. Most of the rest was spent on **round trips**: messages going there and back.

If you then ask for a second page on the same connection, you skip the first three steps. That takes only 50 + 30 = **80 ms**.

## Try it yourself

### 1. Watch the steps go by

```bash
curl -4 -sv -o /dev/null https://example.com
```

`curl` fetches web pages from the terminal, and `-v` (verbose) makes it explain what it's doing. There will be a lot of output. Look for lines like these, shortened here, with addresses that will differ on your computer:

```text
* Host example.com:443 was resolved.               <- DNS
*   Trying 203.0.113.80:443...                     <- TCP
* SSL connection using TLSv1.3                     <- TLS
*  SSL certificate verify ok.                      <- TLS: identity checked
> GET / HTTP/2                                     <- HTTP: your request
< HTTP/2 200                                       <- HTTP: the reply
```

Lines starting with `>` were sent by you, and lines starting with `<` came from the server. "SSL" is the old name for TLS, and many tools still use it.

### 2. Time each step

```bash
curl -4 -s -o /dev/null -w 'DNS lookup done:  %{time_namelookup}s\nTCP connected:    %{time_connect}s\nTLS ready:        %{time_appconnect}s\nFirst byte:       %{time_starttransfer}s\nFinished:         %{time_total}s\n' https://example.com
```

Each number is the time since the **start**, so subtract the one above it to see how long a step took. Run it a few times. The numbers will jump around, and the DNS step may get quicker once the answer is cached.

> [!TIP]
> **On Windows**, run these in Command Prompt, replace `/dev/null` with `NUL`, and use double quotes instead of single quotes.

### 3. Ask DNS a question

```bash
nslookup example.com
```

This shows the IP addresses behind the name. There may be more than one.

### 4. See how many requests one page makes

1. Open your browser's developer tools: `F12`, or `Cmd+Option+I` on a Mac. In Safari, you need to turn on its developer features in Settings first.
2. Choose the **Network** tab.
3. Load a news website and watch the list grow.

Each row is a separate request. Click one to see its status code and timing.

## Common misconceptions

**"The internet and the web are the same thing."**
The **internet** is the worldwide network that carries data. The **web** is one thing that uses it. Email, video calls and online games use it too.

**"The page is sent in one go."**
It's cut into many small **packets**, and most pages need many separate requests.

**"The padlock or `https` means a website is trustworthy."**
It means your connection is private and you're talking to the site named in the address bar. A scam website can have that too.

**"A slow page means a slow server."**
Sometimes. In our example, though, most of the wait was round trips.

## Going deeper (optional)

<details>
<summary><b>What else might happen before the first step?</b></summary>

<br/>

- **The browser may already have the page.** If a saved copy is still fresh, it might not need the network at all.
- **It may switch you to HTTPS.** Browsers remember sites that have asked to be visited only over HTTPS, and change `http` to `https` before sending anything.
- **It may already be connected.** Some browsers guess where you're going as you type, and do the DNS lookup or even open the connection early.

</details>

<details>
<summary><b>Does every page load follow exactly these steps?</b></summary>

<br/>

No. The newest version of HTTP, **HTTP/3**, doesn't use TCP. It runs over a protocol called **QUIC**, which opens the connection and sets up the encryption at the same time, saving a round trip.

The server that answers may not be the website's own, either. Many sites use a **CDN** (content delivery network), which keeps copies of pages in lots of cities so that one is close to you.

</details>

## Key terms

| Term | Meaning |
|---|---|
| **Client** | The computer or program that asks for something, such as your browser |
| **Server** | The computer or program that answers |
| **URL** | The full address of something on the web |
| **IP address** | A number that identifies a computer on a network |
| **Protocol** | An agreed set of rules for communicating |
| **DNS** | Turns names into IP addresses |
| **TCP** | Opens a connection and delivers data complete and in order |
| **TLS** | Encrypts the conversation and checks the server's identity |
| **HTTP** | The rules for asking for web pages and sending them back |
| **Cache** | A saved copy, kept to avoid asking again |

## Summary

- The browser splits the URL into parts to learn **where** to go and **what** to ask for.
- **DNS** finds the address, **TCP** connects, **TLS** makes it private, and **HTTP** fetches the page.
- One page usually needs **many requests**.
- Much of the waiting is **round trips**, so reusing answers and connections makes pages faster.

## Quiz

**1. Put these in the usual order for an `https` page: HTTP, DNS, TLS, TCP.**

<details>
<summary>Show answer</summary>

<br/>

**DNS, TCP, TLS, HTTP.** Find it, connect to it, make it private, then ask.

</details>

**2. In `https://shop.example.com/books?sort=price`, which part is the host and which is the path?**

<details>
<summary>Show answer</summary>

<br/>

The host is **`shop.example.com`** and the path is **`/books`**. `sort=price` is the query.

</details>

**3. A DNS lookup takes 10 ms, a round trip takes 40 ms, and the server needs 20 ms. How long until the first piece of an HTTPS page arrives?**

<details>
<summary>Show answer</summary>

<br/>

**150 ms:** 10 (DNS) + 40 (TCP) + 40 (TLS) + 40 (HTTP) + 20 (server).

</details>

**4. Why does a second page from the same site often load faster?**

<details>
<summary>Show answer</summary>

<br/>

The connection is already open, so the DNS, TCP and TLS steps can be skipped. Shared items such as logos and styles may also be cached.

</details>

---

[Contents](../README.md#contents) · **Next:** [Networks and packets](02-networks-and-packets.md)

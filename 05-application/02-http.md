# HTTP

[Home](../README.md) › [Part 5: Application](README.md) › Chapter 2

**In this chapter you'll learn:**

- what an HTTP request and response look like
- what the common methods and status codes mean
- how a website remembers you, although HTTP doesn't
- how your browser avoids downloading the same thing twice

**Helpful to know first:** the parts of a URL, from [What happens when you press Enter](../01-foundations/01-what-happens-when-you-press-enter.md), and that TCP delivers a reliable stream of bytes, from [TCP reliability and flow](../04-transport/04-tcp-reliability-and-flow.md).

## The problem

Your browser has a connection to a web server. TCP can carry bytes in both directions, but it doesn't say what they **mean**. The two sides need to agree on:

1. how to ask for something in particular
2. how to say whether it worked
3. how to describe what's being sent: is it a page, a picture or a video?

**HTTP** (Hypertext Transfer Protocol) is that agreement. It was designed for web pages, and now carries most of the data that apps exchange too.

## An everyday analogy

Think of ordering at a counter using a standard form:

- You fill in **what you want** and any special requests: "Soup. No onions. In English, please."
- You get back a tray with a **slip** saying how it went, and the food itself.

Every order starts from scratch. If you come back five minutes later, the person at the counter doesn't remember you, unless you show them a **ticket** they gave you earlier.

**Where the analogy breaks down:** at a counter, you order a whole meal in one go. A browser places a separate order for each item on the page, often a hundred or more.

## Request and response

HTTP is always a **request** from the client, followed by a **response** from the server:

![A request with a request line and headers, and a response with a status line, headers and a body.](images/02-http-messages.svg)

Both have the same three parts:

| Part | In a request | In a response |
|---|---|---|
| **First line** | What you want | How it went |
| **Headers** | Extra details, one per line | Extra details, one per line |
| **Body** | Data you're sending, if any | The page, picture or other data |

An empty line separates the headers from the body.

### Methods: what you want to do

| Method | Meaning | Example |
|---|---|---|
| **GET** | Give me this | Opening a page |
| **POST** | Here's something new to process | Sending a form |
| **PUT** | Replace this with what I'm sending | Saving a complete document |
| **PATCH** | Change part of this | Updating just your phone number |
| **DELETE** | Remove this | Deleting a photo |
| **HEAD** | Like GET, but only send the headers | Checking whether something exists |

A GET should never **change** anything on the server. Browsers may repeat one or send it early, so a link that deletes something would be a disaster.

### Status codes: how it went

The first digit tells you the kind of result:

| Code | Kind | Ones you'll meet |
|---|---|---|
| **2xx** | It worked | `200` OK, `201` Created, `204` No content |
| **3xx** | Look elsewhere | `301` Moved permanently, `302` Found (moved for now), `304` Not modified |
| **4xx** | **You** made a mistake | `400` Bad request, `401` Please sign in, `403` Not allowed, `404` Not found, `429` Too many requests |
| **5xx** | **The server** has a problem | `500` Internal error, `502` Bad gateway, `503` Unavailable, `504` Gateway timeout |

This helps when something breaks. With a 4xx, check what you sent. With a 5xx, the problem is on their side.

### Headers worth knowing

| Header | Sent by | Meaning |
|---|---|---|
| `Host` | Client | Which website I want. One server often holds many |
| `User-Agent` | Client | Which browser or program I am |
| `Accept` | Client | Which formats I understand |
| `Content-Type` | Both | What the body is, such as `text/html` or `image/png` |
| `Content-Length` | Both | How long the body is, in bytes |
| `Location` | Server | Where to go instead, used with 3xx codes |
| `Cache-Control` | Both | Whether this may be saved, and for how long |

## Remembering you: cookies

HTTP is **stateless**: each request stands alone, and the server doesn't connect it with earlier ones. That keeps servers simple, but how does a shop know what's in your basket?

With a **cookie**. The server gives your browser a small piece of text, and the browser sends it back with every later request to that site:

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    B->>S: POST /login (name and password)
    S->>B: 200 OK, Set-Cookie: session=abc123
    Note over B: Save the cookie
    B->>S: GET /basket, Cookie: session=abc123
    Note over S: abc123 is Asha
    S->>B: 200 OK, here is Asha's basket
```

The cookie usually holds just a random **session ID**. The server looks up the rest. Anyone who steals that ID can pretend to be you, which is one reason why encryption matters so much. The [next chapter](03-tls-and-https.md) covers this.

## Not downloading twice: caching

A site's logo rarely changes, so downloading it on every page would be a waste. The server can say how long a copy stays fresh:

| Header | Meaning |
|---|---|
| `Cache-Control: max-age=3600` | Use your copy for an hour, without asking |
| `Cache-Control: no-cache` | Keep a copy, but check with me before each use |
| `Cache-Control: no-store` | Never save this, for example a bank statement |

When a copy is no longer fresh, the browser doesn't have to start again. It can ask, "Has this changed since Tuesday?" If not, the server answers **`304 Not Modified`** with no body, and the browser uses its copy.

## A worked example: following a visit

You type `http://shop.example/bags`. This is what might happen:

| # | Request | Response | Why |
|---|---|---|---|
| 1 | `GET /bags` over HTTP | `301`, `Location: https://shop.example/bags` | The site wants you to use HTTPS |
| 2 | `GET /bags` over HTTPS | `200`, HTML, 20 KB | The page itself |
| 3 | `GET /style.css` | `200`, `max-age=86400`, 30 KB | First visit, so it isn't saved yet |
| 4 | `GET /logo.png` | `200`, `max-age=86400`, 50 KB | The same |

You then open `/shoes` on the same site:

| # | Request | Response | Why |
|---|---|---|---|
| 5 | `GET /shoes` | `200`, HTML, 20 KB | A new page |
| - | (no request) | | The style and logo are still fresh |

The first page needed about 100 KB, and the second only 20 KB. That's an **80% saving**, thanks to one header.

## Try it yourself

### 1. See the headers

```bash
curl -sI https://example.com
```

`-I` sends a HEAD request, so you see only the headers. Look for the status, `content-type` and anything about caching. On Windows, use `curl.exe` in PowerShell.

### 2. Follow a redirect

```bash
curl -sI http://github.com
```

```text
HTTP/1.1 301 Moved Permanently
Location: https://github.com/
```

`curl` normally stops here. Add `-L`, and it goes where `Location` points, as a browser would.

### 3. Ask for something that isn't there

```bash
curl -si https://example.com/nothing-here
```

The first line should show **404**. There's still a body: the "not found" page.

### 4. See "not modified" for yourself

If you have Python 3, go to an empty folder, create a small file and start a test server:

```bash
echo hello > index.html
python3 -m http.server 8765 --bind 127.0.0.1
```

In a second terminal window, ask for the file and note the `Last-Modified` line:

```bash
curl -si http://127.0.0.1:8765/index.html
```

Now ask again, but only if it's newer than that. Replace the date with the one you got:

```bash
curl -si -H 'If-Modified-Since: Wed, 30 Dec 2026 16:32:26 GMT' http://127.0.0.1:8765/index.html
```

This time you should get **`304 Not Modified`**, with no body. Press `Ctrl+C` in the first window to stop the server.

### 5. Watch your browser

Open the **Network** tab in your browser's developer tools (`F12`, or `Cmd+Option+I` on a Mac) and load a page twice. The second time, many files will probably be marked as coming from the cache.

## Common misconceptions

**"A 404 means the server is down."**
The opposite. The server is working, and told you it doesn't have that page.

**"Cookies are programs, or viruses."**
They're just small pieces of text. The real concern is privacy, because some are used to follow you from site to site.

**"POST is secure because the data isn't in the URL."**
Without HTTPS, anyone in between can read the body just as easily.

**"HTTP is only for web pages."**
Most mobile apps and online services use it to exchange data too, through what's called an **API**.

## Going deeper (optional)

<details>
<summary><b>What is an API, and what does REST mean?</b></summary>

<br/>

An **API** lets programs ask a service for data instead of pages. A weather app might send `GET /forecast?city=Pune` and receive:

```json
{ "city": "Pune", "high": 31, "low": 18 }
```

**REST** is a popular style for designing these. Each thing has its own URL, and the HTTP method says what to do with it: `GET /orders/42` reads order 42, and `DELETE /orders/42` removes it.

</details>

<details>
<summary><b>Does HTTP open a new connection each time?</b></summary>

<br/>

The first versions did, and paid for a new TCP handshake for every file. Since HTTP/1.1, connections stay open by default and are reused. This is called **keep-alive**.

There's still a limit: HTTP/1.1 can only handle one request at a time on each connection. Browsers get around that by opening about six at once. [Chapter 4](04-http2-and-http3.md) shows how newer versions solve it properly.

</details>

<details>
<summary><b>What protects a cookie?</b></summary>

<br/>

The server can add rules when it sets one:

| Rule | Effect |
|---|---|
| `Secure` | Only send it over HTTPS |
| `HttpOnly` | Scripts on the page can't read it |
| `SameSite` | Limits sending it with requests that come from other websites |

A good session cookie normally uses all three.

</details>

## Key terms

| Term | Meaning |
|---|---|
| **Request** | A message from the client asking for something |
| **Response** | The server's answer |
| **Method** | What the client wants to do, such as GET or POST |
| **Status code** | A three-digit number that says how it went |
| **Header** | One line of extra detail |
| **Body** | The data itself |
| **Stateless** | Each request stands alone |
| **Cookie** | Text that a site asks your browser to keep and send back |
| **Redirect** | An answer that sends you to another address |

## Summary

- HTTP is a **request** followed by a **response**, each with a first line, headers and sometimes a body.
- The **method** says what you want. The **status code** says how it went.
- **4xx** means a problem with the request, and **5xx** a problem at the server.
- HTTP doesn't remember you. **Cookies** do that job.
- **Caching** headers save a lot of repeated downloads.

## Quiz

**1. A site returns `503`. Is the problem with your request or with the server?**

<details>
<summary>Show answer</summary>

<br/>

**The server.** 5xx codes mean the problem is on their side. 503 means it's unavailable at the moment, so try again later.

</details>

**2. Which method does a browser use when you simply open a link?**

<details>
<summary>Show answer</summary>

<br/>

**GET.**

</details>

**3. How does a website know you're still signed in on the next page?**

<details>
<summary>Show answer</summary>

<br/>

Your browser sends back the **cookie** that the site set when you signed in.

</details>

**4. What does the browser do when it gets `304 Not Modified`?**

<details>
<summary>Show answer</summary>

<br/>

It uses the **copy it already has**. The server confirmed that nothing has changed, so there's nothing to download.

</details>

---

**Previous:** [DNS](01-dns.md) · [Contents](../README.md#contents) · **Next:** [TLS and HTTPS](03-tls-and-https.md)

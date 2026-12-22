# Request lifecycle and HTTP basics

**Day 1** · **Status:** 🟨 In progress (quick check pending)

## Study first

- Watch: [What happens when you type a URL: all 6 steps](https://www.youtube.com/watch?v=-ynxNpYqcYI)
- Skim: [MDN: Overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview)

## Questions to answer

1. What does DNS give the browser, and why does it need it?
2. What does TCP provide, and what does TLS add on top?
3. What are the main parts of an HTTP request, and of a response?
4. HTTP is stateless, so how does a website remember you're logged in?
5. What's the difference between a `401` and a `403`? And between a `4xx` and a `5xx`?

## Notes

### 1. What problem does it solve?

HTTP gives any client and any server a shared format for asking for something and replying.
In one line: the client sends a **text request**, the server sends back a **text response**, and the
server remembers nothing afterwards (HTTP is **stateless**).

### 2. How does it work internally?

**The lifecycle**

| Step | What it does |
|---|---|
| DNS | Turns the domain name into an IP address |
| TCP | Opens a reliable, ordered connection to that IP |
| TLS | Encrypts the connection and proves the server's identity (the "S" in HTTPS) |
| HTTP request | Asks for something |
| Server | Does the work |
| HTTP response | Returns the status, headers and body |

**Request: "do this, to this thing"**

```
POST /papers HTTP/1.1              <- method + path
Host: api.example.com              <- headers (info about the request)
Content-Type: application/json
Authorization: Bearer abc123

{"title": "Attention Is All You Need"}   <- body (the data)
```

**Response: "here's what happened"**

```
HTTP/1.1 201 Created               <- status code
Content-Type: application/json     <- headers

{"id": 42, "title": "Attention Is All You Need"}   <- body
```

**URL vs URI**

- **URI** (Uniform Resource Identifier): any string that **identifies** a resource.
- **URL** (Uniform Resource Locator): a URI that also tells you **where it is and how to reach it**.

Every URL is a URI, but not every URI is a URL.

| Example | URI? | URL? | Why |
|---|---|---|---|
| `https://api.example.com/products/42` | Yes | Yes | Gives the protocol and the location |
| `urn:isbn:9780131103627` | Yes | No | Names a book, but doesn't say where to get it |

Parts of a URL:

```
https://api.example.com:443/products/42?currency=INR#reviews
scheme  host            port path       query        fragment (stays in the browser)
```

### 3. How would you implement or use it?

**Methods: what you want to do**

| Method | Meaning |
|---|---|
| GET | Read |
| POST | Create |
| PUT | Replace the whole thing |
| PATCH | Change part of it |
| DELETE | Remove |

**Status codes: what happened**

| Range | Meaning | Know these |
|---|---|---|
| 2xx | It worked | 200 OK, 201 Created, 204 No Content |
| 3xx | Look elsewhere | 301 Moved Permanently, 304 Not Modified (use your cached copy) |
| 4xx | **Client's** mistake | 400 bad request, 401 not logged in, 403 not allowed, 404 not found, 409 conflict, 422 invalid data, 429 too many requests |
| 5xx | **Server's** problem | 500 crashed, 503 unavailable |

**401 vs 403:** 401 = "I don't know who you are." 403 = "I know who you are, but you can't do this."

**Cookies: how a forgetful server remembers you**

1. You log in, and the server replies with `Set-Cookie: session_id=xyz`.
2. The browser stores it and sends `Cookie: session_id=xyz` with every later request to that site.
3. The server looks up `xyz` and knows it's you.

HTTP stays stateless, because each request carries the reminder itself.

**HTTP is stateless, but not sessionless**

- **Stateless:** HTTP itself keeps no link between two requests, even on the same connection.
- **Why that's a problem:** in a shopping site, "add to basket" and "checkout" are separate requests.
  On its own, HTTP gives the server no way to tell they came from the same person.
- **Not sessionless:** HTTP lets us add extra headers. Cookies use this (`Set-Cookie` and `Cookie`) to
  tie separate requests into one **session**, meaning a series of requests that share the same context.

How it works, using a shopping basket:

```
1. Browser -> POST /basket  (add a book)            no cookie yet
2. Server  -> creates session abc, saves {abc: [book]}
              replies with  Set-Cookie: session_id=abc
3. Browser -> stores the cookie
4. Browser -> POST /basket  (add a pen)
              Cookie: session_id=abc                sent automatically
5. Server  -> looks up abc, now {abc: [book, pen]}
6. Browser -> GET /checkout
              Cookie: session_id=abc
7. Server  -> looks up abc, shows book + pen
```

The cookie usually holds only the **session ID**. The basket itself (the state) lives on the server side,
in a database or Redis. The protocol still remembers nothing; the application does the remembering.

**Without the cookie:** at step 6 the server sees an unknown visitor and shows an empty basket.

### 4. Limitations and trade-offs

- **Stateless:** simple, and any server can handle any request, but identity must be sent every time.
- **Setup cost:** DNS, TCP and TLS add delay before the first request, so connections are reused.
- **Client starts everything:** the server can't send a message unprompted (WebSockets help; see backlog).

### 5. Where does it fit in a real application?

Websites, mobile apps calling a backend, and services calling each other's APIs.

**Skipped for now:** proxies, HTTP/2 framing, caching details, CORS.

## Quick check (answer from memory)

1. Put these in order and say what each does: TLS, HTTP request, DNS, TCP.
2. You request a paper that doesn't exist. Which status code do you get?
3. You're logged in and try to delete someone else's paper. Which code, and why not the similar one?
4. The server's database is down and your request fails. Is that 4xx or 5xx, and why?
5. After you log in, how does the server know the next request is from you?

## My doubts

## Interview questions

**1. What happens when you type a URL and press Enter?**

The browser finds the server's IP address using DNS, unless it's already cached. It opens a TCP connection
to that IP, and for HTTPS a TLS handshake sets up encryption and checks the server's certificate. The browser
then sends an HTTP request, the server processes it and returns a response, and the browser renders the page,
making more requests for CSS, JavaScript and images.

**2. What is the difference between HTTP and HTTPS?**

HTTPS is HTTP sent over a TLS connection. TLS adds three things: encryption (others can't read the data),
integrity (they can't change it unnoticed) and authentication (you're talking to the real server).

**3. What does it mean that HTTP is stateless? How do websites keep you logged in?**

Each request is independent, and the protocol remembers nothing between them. To keep you logged in, the
server creates a session and sends its ID in a `Set-Cookie` header. The browser returns that cookie with each
later request, and the server uses the ID to look up the session.

**4. If HTTP is stateless, where does the state live?**

Usually on the server side, in a database or a shared store such as Redis, with the cookie carrying only an ID.
With a shared store, any server instance can handle any request.

**5. What is the difference between 401 and 403?**

401 means the server doesn't know who you are: credentials are missing or invalid, so log in. 403 means it knows
who you are, but you don't have permission, so logging in again won't help.

**6. What is the difference between 4xx and 5xx? Why does it matter?**

4xx means the request was wrong; 5xx means the server failed on a request that may have been fine. It matters for
retries: repeating the same 4xx request usually fails again (429 is an exception: wait, then retry), while a
5xx may be temporary and work later.

**7. What are the main parts of an HTTP request and response?**

Request: method, path, headers and an optional body. Response: status code, headers and an optional body.

**8. What is the difference between a URL and a URI?**

A URI identifies a resource. A URL is a type of URI that also says how and where to reach it, such as
`https://example.com/products/42`. `urn:isbn:9780131103627` is a URI but not a URL: it names a book without
locating it. In everyday API work, people use the two terms interchangeably.

## Sources

- [MDN: Overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview)

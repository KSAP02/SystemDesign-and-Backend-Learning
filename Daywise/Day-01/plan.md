# Day 1: HTTP, REST APIs and backend architecture

**Status:** 🟨 In progress · **Date:** 2026-12-22
**Legend:** (+) = added to the original plan · ★ = essential (covered in the 90-min session) · unmarked = later backlog

## Today's session (90 min · essentials only · hard stop)

| Time | Block |
|---|---|
| 0:00–0:20 | Request lifecycle (DNS → TCP → TLS → HTTP) + HTTP basics: methods, status codes, headers, cookies |
| 0:20–0:45 | REST principles, endpoint + schema design, consistent error responses, idempotency (+ idempotency keys for POST) |
| 0:45–1:10 | Functional vs non-functional requirements; latency, throughput, availability, reliability, scalability; stateless handling |
| 1:10–1:30 | Design sketch: REST API for a paper-sharing app (resources, endpoints, status codes, 3 FR + 3 NFR) |

## Study checklist (5 topics)

Change ⬜ to ✅ when a topic is done.

| Done | # | Topic | Subject | Watch | Read |
|---|---|---|---|---|---|
| 🟨 | 1 | Request lifecycle + HTTP | BE | [What happens when you type a URL: all 6 steps](https://www.youtube.com/watch?v=-ynxNpYqcYI) | [MDN: Overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview), up to "HTTP Messages" |
| 🟨 | 2 | REST API design + error responses | BE | [ByteByteGo: What Is REST API?](https://www.youtube.com/watch?v=-mN3VyJuCjM) | None |
| ⬜ | 3 | Idempotency + idempotency keys | BE | [Idempotency: what it is and how to implement it](https://www.youtube.com/watch?v=XAccGbtl3Z8) | [Stripe: idempotency](https://stripe.com/blog/idempotency) |
| ⬜ | 4 | Requirements + latency, throughput, availability, reliability, scalability | SD | [Latency, throughput, availability, reliability and p99](https://www.youtube.com/watch?v=c9FHf2ahMYQ) | None |
| ⬜ | 5 | Stateless request handling | SD | None | [ByteByteGo: scale from zero to millions](https://bytebytego.com/courses/system-design-interview/scale-from-zero-to-millions-of-users), "Stateless web tier" only |

Tick the ★ items below as they are covered. Everything **not** ★, the hands-on build and the full
design exercise are **Later (backlog)**, collected in `../../Backlog.md`: do them whenever there is spare time, after the 10 days if needed.

## Warm-up

No recall quiz today (first day).

## Backend Engineering (implementation: how a component works)

- [ ] ★ Client-server request/response lifecycle (DNS → TCP → TLS → HTTP request → server → response)
- [ ] ★ HTTP and HTTPS basics: methods, status codes, headers, cookies, request bodies
- [ ] ★ REST principles and resource-oriented API design
- [ ] ★ Designing endpoints, request/response schemas and consistent error responses
- [ ] ★ Idempotent HTTP methods; making `POST` idempotent (idempotency keys)
- [ ] Input validation and serialization with Pydantic
- [ ] FastAPI routing, dependency injection, middleware, exception handling
- [ ] API pagination, filtering, sorting and versioning
- [ ] (+) Beyond request/response: WebSockets, Server-Sent Events (SSE), long polling, gRPC (when to use each)

## System Design (architecture: how components fit together)

- [ ] ★ Functional vs non-functional requirements
- [ ] ★ Latency, throughput, availability, reliability, scalability (and how they differ)
- [ ] ★ Stateless request handling
- [ ] Monolith vs modular monolith vs microservices: trade-offs
- [ ] High-level design (HLD) vs low-level design (LLD)
- [ ] Reverse proxy vs API gateway (vs load balancer)

## Later: (+) Hands-on mini build: Papers API, step 1

In `Build/`: a FastAPI app with CRUD for `/papers` (in-memory storage for now).
- Pydantic request/response models, consistent error format (`{"error": {"code", "message"}}`)
- Correct status codes (201, 204, 404, 409, 422)
- Pagination (`?limit=&offset=`), filtering and sorting on the list endpoint
- One middleware (request-ID + timing header) and one dependency (e.g. a fake current user)

## (+) Design exercise (15-min sketch in session; full version later)

Design the REST API for a paper-sharing app (users upload papers, add notes, share with others).
List the resources, endpoints, methods, status codes, and 3 functional + 3 non-functional requirements.

## Expected understanding (self-check)

- [ ] Trace a request from client through a FastAPI app and back
- [ ] Design a clean REST API for a resource
- [ ] Explain common status codes and pick the right method
- [ ] Explain monolith vs modular monolith vs microservices, and why to start with a modular monolith
- [ ] Turn a product requirement into functional + non-functional requirements
- [ ] Explain latency, throughput, availability and scalability without mixing them up

## Videos & reading

Channel + search terms (search the exact phrase on YouTube). Watch at 1.25–1.5x.

| Topic | Source | Search for | Focus on |
|---|---|---|---|
| Request lifecycle | ByteByteGo | "What happens when you type a URL into your browser" | DNS → TCP → TLS → HTTP chain |
| HTTP basics | Hussein Nasser | "HTTP crash course" / "HTTP/1.1 vs HTTP/2 vs HTTP/3" | headers, keep-alive, versions (skip deep protocol internals) |
| REST | ByteByteGo | "What is REST API" / "API design best practices" | resources, methods, status codes, idempotency |
| Idempotency | ByteByteGo | "idempotency API design" | idempotency keys for POST |
| FastAPI | FastAPI docs (fastapi.tiangolo.com): Tutorial | sections: Path/Query params, Request Body, Dependencies, Middleware, Handling Errors | hands-on reference while building |
| Monolith vs microservices | ByteByteGo / Gaurav Sen | "monolith vs microservices" / "modular monolith" | trade-offs, when to split |
| Proxy / gateway | ByteByteGo | "Proxy vs Reverse Proxy vs Load Balancer" and "What is an API Gateway" | what each does and how they differ |
| Quality words | ByteByteGo / Gaurav Sen | "latency vs throughput" / "availability nines" | definitions + numbers |
| (+) Real-time | ByteByteGo / Hussein Nasser | "WebSockets vs SSE vs long polling" / "gRPC explained" | when to use each |

### Reading (full list: `../../Resources.md`)

**Backend Engineering**

- [MDN: Overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview)
- [MDN: HTTP messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Messages)
- [MDN: HTTP reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference) (status codes, headers)
- [Stripe: Designing robust APIs with idempotency](https://stripe.com/blog/idempotency)
- [Microsoft REST API guidelines](https://github.com/microsoft/api-guidelines)
- Later: [FastAPI tutorial](https://fastapi.tiangolo.com/tutorial/)

**System Design**

- [Hello Interview: core concepts](https://www.hellointerview.com/learn/system-design/in-a-hurry/core-concepts)
- [System Design Primer](https://github.com/donnemartin/system-design-primer): performance vs scalability, latency vs throughput, availability
- [ByteByteGo system-design-101](https://github.com/ByteByteGoHq/system-design-101): API and web sections

## Notes files (one per topic)

- [Request lifecycle + HTTP](learnings/01-request-lifecycle-and-http.md)
- [REST API design + error responses](learnings/02-rest-api-design.md)
- [Idempotency + idempotency keys](learnings/03-idempotency.md)
- [Requirements + latency, throughput, availability, reliability, scalability](learnings/04-requirements-and-quality-attributes.md)
- [Stateless request handling](learnings/05-stateless-request-handling.md)

# Day 10: Architecture patterns and system design interview practice

**Status:** ⬜ Not started · **Date:**
**Legend:** (+) = added to the original plan · ★ = essential (covered in the 90-min session) · unmarked = later backlog

## Today's session (90 min · essentials only · hard stop)

| Time | Block |
|---|---|
| 0:00–0:10 | Recall quiz on Day 9 |
| 0:10–0:25 | Separation of concerns, layered architecture, repository + service layer |
| 0:25–0:45 | The 8-step interview framework + capacity estimation (RPS, storage, bandwidth) |
| 0:45–1:30 | Timed mock interview: design a file upload and processing service (40 min + 5 min review) |

## Study checklist (4 topics)

Text in `code` is a YouTube search phrase: pick a short video (5–15 min). Change ⬜ to ✅ when a topic is done.

| Done | # | Topic | Subject | Watch | Read |
|---|---|---|---|---|---|
| ⬜ | 1 | Layered architecture | BE | `layered architecture controller service repository` | Your own notes |
| ⬜ | 2 | Repository pattern + service layer | BE | `ArjanCodes repository pattern` | None |
| ⬜ | 3 | System design interview framework | SD | `system design interview framework` | [Hello Interview: System Design in a Hurry](https://www.hellointerview.com/learn/system-design/in-a-hurry/introduction): delivery framework |
| ⬜ | 4 | Capacity estimation | SD | `back of the envelope estimation system design` | [Latency numbers](https://gist.github.com/jboner/2841832) |

Tick the ★ items below as they are covered. Everything **not** ★, the hands-on build and the full
design exercise are **Later (backlog)**, collected in `../../Backlog.md`: do them whenever there is spare time, after the 10 days if needed.

## Warm-up

- [ ] 10–15 min recall quiz on Day 9 (retries, circuit breakers, CAP, sagas)

## Backend Engineering (implementation)

- [ ] ★ Separation of concerns; layered architecture (API/controller → service → data access)
- [ ] ★ Repository pattern and service layer
- [ ] Dependency injection
- [ ] Modular monolith design
- [ ] Configuration and environment separation
- [ ] Revision: API and DB design, testing, error handling
- [ ] Choosing abstractions without overengineering

## System Design (architecture)

- [ ] ★ The interview framework:
  1. Clarify functional requirements
  2. Non-functional requirements and constraints
  3. Estimate traffic and storage
  4. Define APIs and data models
  5. Draw the high-level architecture
  6. Deep-dive important components
  7. Bottlenecks and failure modes
  8. Trade-offs and alternatives
- [ ] ★ Capacity estimation: RPS, storage, bandwidth (+ latency numbers every engineer should know)
- [ ] Scaling and reliability revision
- [ ] Trade-offs: simplicity, cost, latency, consistency, maintainability
- [ ] (+) Search basics: inverted index, BM25, keyword vs vector vs hybrid search
- [ ] (+) RAG system design: ingestion pipeline, chunking, vector store, retrieval, reranking, LLM, caching, evaluation

## Later: (+) Hands-on mini build: Papers API, step 10

Refactor `Build/` into layers (routers → services → repositories), and write a short README
architecture section with a diagram.

## Mock interviews (practice designs)

Already practised during Days 1–9: REST API, bookstore schema, URL shortener, LLM proxy, multi-tenant auth,
rate limiter, notification system, deployment, checkout saga.

Today, timed (≈40 min each, using the framework above):
- [ ] Design a file upload and processing service
- [ ] Design a multi-tenant research/document management platform
- [ ] Design a search service for a large document collection
- [ ] (+) Design a RAG-based Q&A system for a company's documents

## Expected understanding (self-check)

- [ ] Structure a codebase into sensible layers and explain why
- [ ] Approach an unfamiliar design question step by step
- [ ] Identify requirements before choosing technologies
- [ ] Sketch APIs, data models and high-level architecture
- [ ] Place caches, queues, databases and load balancers correctly
- [ ] Identify bottlenecks and failure scenarios
- [ ] Defend decisions and discuss alternatives

## Videos & reading

_Videos: see the "Study checklist" table above._

### Reading (full list: `../../Resources.md`)

**Backend Engineering**

- Revision: your own notes in `Backend Engineering/`

**System Design**

- [Hello Interview: System Design in a Hurry](https://www.hellointerview.com/learn/system-design/in-a-hurry/introduction): delivery framework
- [Latency numbers every programmer should know](https://gist.github.com/jboner/2841832)
- [System Design Primer](https://github.com/donnemartin/system-design-primer): back-of-the-envelope calculations, practice designs

## Notes files (one per topic)

- [Layered architecture](learnings/01-layered-architecture.md)
- [Repository pattern + service layer](learnings/02-repository-and-service-layer.md)
- [System design interview framework](learnings/03-interview-framework.md)
- [Capacity estimation](learnings/04-capacity-estimation.md)

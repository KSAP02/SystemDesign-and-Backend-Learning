# Day 9: Distributed systems, reliability and failure handling

**Status:** ⬜ Not started · **Date:**
**Legend:** (+) = added to the original plan · ★ = essential (covered in the 90-min session) · unmarked = later backlog

## Today's session (90 min · essentials only · hard stop)

| Time | Block |
|---|---|
| 0:00–0:10 | Recall quiz on Day 8 |
| 0:10–0:30 | Timeouts, bounded retries, backoff + jitter, idempotency keys |
| 0:30–0:45 | Circuit breaker pattern |
| 0:45–1:00 | Distributed systems basics: network partitions, partial failures |
| 1:00–1:15 | Graceful degradation; consistency vs availability (CAP in practice) |
| 1:15–1:30 | Design sketch: checkout when the payment provider times out |

## Study checklist (5 topics)

Text in `code` is a YouTube search phrase: pick a short video (5–15 min). Change ⬜ to ✅ when a topic is done.

| Done | # | Topic | Subject | Watch | Read |
|---|---|---|---|---|---|
| ⬜ | 1 | Timeouts, retries, backoff + jitter | BE | `retry exponential backoff jitter explained` | [AWS: Timeouts, retries, backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) |
| ⬜ | 2 | Idempotency keys (revision from Day 1) | BE | None | Your Day 1 notes |
| ⬜ | 3 | Circuit breaker + graceful degradation | BE + SD | `circuit breaker pattern explained` | None |
| ⬜ | 4 | Distributed systems: partitions + partial failures | SD | `Martin Kleppmann distributed systems lecture 1` | None |
| ⬜ | 5 | Consistency vs availability (CAP) | SD | `ByteByteGo CAP theorem` | [System Design Primer](https://github.com/donnemartin/system-design-primer): CAP theorem |

Tick the ★ items below as they are covered. Everything **not** ★, the hands-on build and the full
design exercise are **Later (backlog)**, collected in `../../Backlog.md`: do them whenever there is spare time, after the 10 days if needed.

## Warm-up

- [ ] 10–15 min recall quiz on Day 8 (Docker, tests, LB, health checks, observability)

## Backend Engineering (implementation)

- [ ] ★ Timeouts and bounded retries
- [ ] ★ Exponential backoff and jitter
- [ ] ★ Idempotency keys
- [ ] ★ Circuit breaker pattern
- [ ] Bulkhead pattern
- [ ] Graceful shutdown
- [ ] Distributed locks: purpose and risks
- [ ] Handling partial failures
- [ ] Safe external API integration
- [ ] Database transaction boundaries
- [ ] (+) LLM provider fallback: primary/secondary providers, model tiering, degraded responses

## System Design (architecture)

- [ ] ★ Distributed systems fundamentals; network partitions and partial failures
- [ ] ★ Circuit breakers, retries and graceful degradation
- [ ] ★ Consistency vs availability trade-offs
- [ ] CAP theorem and its practical limits (and PACELC)
- [ ] Consistency models: strong, eventual, read-your-writes
- [ ] Redundancy, failover, disaster recovery basics (RPO/RTO)
- [ ] Single points of failure
- [ ] Distributed transactions: why they are hard
- [ ] Saga pattern and compensating actions (and the outbox pattern)
- [ ] Service discovery basics

## Later: (+) Hands-on mini build: Papers API, step 9

- Wrap the external call with timeout + retry (backoff + jitter) + a simple circuit breaker
- Idempotency-Key header on `POST /papers` stored in Redis
- Graceful shutdown for API and worker

## (+) Design exercise (15-min sketch in session; full version later)

Design a payment/checkout flow across order, payment and inventory services: idempotency,
saga with compensations, what the user sees when the payment provider times out.

## Expected understanding (self-check)

- [ ] Explain why network calls fail even when both services are up
- [ ] Design bounded retries without retry storms
- [ ] Explain idempotency and duplicate operations
- [ ] Describe circuit breakers and bulkheads
- [ ] Explain CAP practically, not as a slogan
- [ ] Explain eventual consistency with an example
- [ ] Describe behaviour when a dependency is unavailable

## Videos & reading

_Videos: see the "Study checklist" table above._

### Reading (full list: `../../Resources.md`)

**Backend Engineering**

- [AWS Builders' Library: Timeouts, retries and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [AWS Builders' Library](https://aws.amazon.com/builders-library/) (other reliability articles, later)

**System Design**

- [System Design Primer](https://github.com/donnemartin/system-design-primer): CAP theorem, consistency and availability patterns
- [Kleppmann: Cambridge distributed systems course](https://www.cl.cam.ac.uk/teaching/2122/ConcDisSys/materials.html): notes + lecture videos (pick 1–2)

## Notes files (one per topic)

- [Timeouts, retries, backoff + jitter](learnings/01-timeouts-retries-backoff.md)
- [Idempotency keys (revision from Day 1)](learnings/02-idempotency-keys-revision.md)
- [Circuit breaker + graceful degradation](learnings/03-circuit-breaker-and-degradation.md)
- [Distributed systems: partitions + partial failures](learnings/04-partitions-and-partial-failures.md)
- [Consistency vs availability (CAP)](learnings/05-consistency-vs-availability.md)

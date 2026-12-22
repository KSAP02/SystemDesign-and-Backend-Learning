# Day 7: Celery, background jobs and message queues

**Status:** ⬜ Not started · **Date:**
**Legend:** (+) = added to the original plan · ★ = essential (covered in the 90-min session) · unmarked = later backlog

## Today's session (90 min · essentials only · hard stop)

| Time | Block |
|---|---|
| 0:00–0:10 | Recall quiz on Day 6 |
| 0:10–0:30 | Why background jobs; queues, brokers, producer/consumer |
| 0:30–0:50 | Celery architecture; Redis as broker; broker vs result backend |
| 0:50–1:10 | Retries + backoff, idempotent tasks; at-most-once vs at-least-once, deduplication |
| 1:10–1:20 | Sync vs async workflows; queue vs direct API call |
| 1:20–1:30 | Design sketch: notification system flow |

## Study checklist (5 topics)

Text in `code` is a YouTube search phrase: pick a short video (5–15 min). Change ⬜ to ✅ when a topic is done.

| Done | # | Topic | Subject | Watch | Read |
|---|---|---|---|---|---|
| ⬜ | 1 | Why background jobs; queues, brokers, workers | BE | `message queue explained producer consumer` | [System Design Primer](https://github.com/donnemartin/system-design-primer): asynchronism |
| ⬜ | 2 | Celery architecture + Redis as broker | BE | `Celery Redis Python explained` | [Celery docs](https://docs.celeryq.dev/en/stable/): introduction |
| ⬜ | 3 | Retries, backoff + idempotent tasks | BE | `idempotent consumer message queue retries` | None |
| ⬜ | 4 | Delivery guarantees + deduplication | SD | `at most once at least once exactly once delivery` | None |
| ⬜ | 5 | Sync vs async workflows; queue vs direct call | SD | `synchronous vs asynchronous communication microservices` | [Hello Interview: key technologies](https://www.hellointerview.com/learn/system-design/in-a-hurry/key-technologies): queues |

Tick the ★ items below as they are covered. Everything **not** ★, the hands-on build and the full
design exercise are **Later (backlog)**, collected in `../../Backlog.md`: do them whenever there is spare time, after the 10 days if needed.

## Warm-up

- [ ] 10–15 min recall quiz on Day 6 (Redis structures, cache patterns, invalidation, rate limiting)

## Backend Engineering (implementation)

- [ ] ★ Why background processing is needed
- [ ] ★ Task queues and message brokers; producer, broker, consumer/worker roles
- [ ] ★ Celery architecture: app, broker, workers, result backend
- [ ] ★ Redis as broker; broker vs result backend
- [ ] ★ Retry policies and exponential backoff
- [ ] ★ Idempotent task design
- [ ] Task states and result handling
- [ ] Task time limits and failure handling
- [ ] Scheduling recurring jobs (Celery beat)
- [ ] Dead-letter queues and failed-task handling
- [ ] Monitoring queues and workers (Flower)

## System Design (architecture)

- [ ] ★ Synchronous vs asynchronous workflows; producer-consumer pattern
- [ ] ★ At-most-once vs at-least-once delivery; why exactly-once is hard; deduplication
- [ ] ★ When to use a queue vs a direct API call
- [ ] Event-driven architecture basics
- [ ] Queue depth, worker concurrency, scaling consumers
- [ ] Poison messages and retry storms
- [ ] Eventual consistency in async workflows
- [ ] (+) Kafka vs Celery/RabbitMQ: log (replayable stream) vs task queue
- [ ] (+) Object storage and presigned URLs: uploading large files straight to S3, then processing them

## Later: (+) Hands-on mini build: Papers API, step 7

- Upload a PDF → store file → enqueue Celery task → return `job_id` (202 Accepted)
- Worker extracts text / page count, updates status in Postgres
- `GET /jobs/{id}` status endpoint; retries with backoff; make the task idempotent

## (+) Design exercise (15-min sketch in session; full version later)

Design a notification system (email, SMS, push): queues per channel, retries, deduplication,
user preferences, rate limits, and what happens when a provider is down.

## Expected understanding (self-check)

- [ ] Explain why long work should not hold an HTTP request open
- [ ] Draw API → broker → worker → DB/status flow
- [ ] Explain Celery vs Redis roles, and broker vs result backend
- [ ] Describe what happens when a worker crashes or a task fails
- [ ] Explain retries, idempotency and duplicate execution
- [ ] Reason about scaling workers when the backlog grows

## Videos & reading

_Videos: see the "Study checklist" table above._

### Reading (full list: `../../Resources.md`)

**Backend Engineering**

- [Celery docs](https://docs.celeryq.dev/en/stable/): Getting started / introduction

**System Design**

- [System Design Primer](https://github.com/donnemartin/system-design-primer): asynchronism (message queues, task queues, back pressure)
- [Hello Interview: key technologies](https://www.hellointerview.com/learn/system-design/in-a-hurry/key-technologies): queues / Kafka

## Notes files (one per topic)

- [Why background jobs; queues, brokers, workers](learnings/01-background-jobs-and-queues.md)
- [Celery architecture + Redis as broker](learnings/02-celery-architecture.md)
- [Retries, backoff + idempotent tasks](learnings/03-retries-and-idempotent-tasks.md)
- [Delivery guarantees + deduplication](learnings/04-delivery-guarantees.md)
- [Sync vs async workflows; queue vs direct call](learnings/05-sync-vs-async-workflows.md)

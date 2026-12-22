# Day 4: Python async, concurrency and request handling

**Status:** ⬜ Not started · **Date:**
**Legend:** (+) = added to the original plan · ★ = essential (covered in the 90-min session) · unmarked = later backlog

## Today's session (90 min · essentials only · hard stop)

| Time | Block |
|---|---|
| 0:00–0:10 | Recall quiz on Day 3 |
| 0:10–0:35 | Sync vs async, `async`/`await`, event loop; I/O-bound vs CPU-bound; concurrency vs parallelism |
| 0:35–0:55 | Threads vs processes, the GIL; blocking calls inside async endpoints |
| 0:55–1:15 | Many concurrent users, stateless instances, horizontal scaling; in-request vs background job |
| 1:15–1:30 | Design sketch: LLM proxy (concurrency limits, timeouts, slow upstream) |

## Study checklist (5 topics)

Text in `code` is a YouTube search phrase: pick a short video (5–15 min). Change ⬜ to ✅ when a topic is done.

| Done | # | Topic | Subject | Watch | Read |
|---|---|---|---|---|---|
| ⬜ | 1 | Sync vs async, `async`/`await`, event loop | BE | `python asyncio event loop explained` | [Real Python: Async IO](https://realpython.com/async-io-python/) |
| ⬜ | 2 | I/O vs CPU-bound, concurrency vs parallelism | BE | `concurrency vs parallelism ByteByteGo` | [FastAPI: Concurrency and async/await](https://fastapi.tiangolo.com/async/) |
| ⬜ | 3 | Threads vs processes + the GIL | BE | `python GIL threading vs multiprocessing` | None |
| ⬜ | 4 | Blocking calls in async endpoints | BE | `FastAPI async def vs def blocking` | [FastAPI: Concurrency and async/await](https://fastapi.tiangolo.com/async/): "Very Technical Details" |
| ⬜ | 5 | Many concurrent users + horizontal scaling; request vs background job | SD | `stateless horizontal scaling load balancer system design` | [System Design Primer](https://github.com/donnemartin/system-design-primer): horizontal scaling |

Tick the ★ items below as they are covered. Everything **not** ★, the hands-on build and the full
design exercise are **Later (backlog)**, collected in `../../Backlog.md`: do them whenever there is spare time, after the 10 days if needed.

## Warm-up

- [ ] 10–15 min recall quiz on Day 3 (indexes, query plans, replication, sharding)

## Backend Engineering (implementation)

- [ ] ★ Synchronous vs asynchronous execution
- [ ] ★ `async`/`await`, coroutines, tasks; event loop basics
- [ ] ★ I/O-bound vs CPU-bound work; concurrency vs parallelism
- [ ] ★ Threading vs multiprocessing; what the GIL does and does not affect
- [ ] ★ Blocking calls inside async endpoints (and how to offload them)
- [ ] Async HTTP and database clients (httpx, asyncpg / SQLAlchemy async)
- [ ] Timeouts, cancellation and resource cleanup
- [ ] Connection pools and limiting concurrent work (semaphores)
- [ ] (+) Concurrent LLM/API calls: `asyncio.gather` with limits, token/rate budgets, streaming responses

## System Design (architecture)

- [ ] ★ Handling many concurrent users; stateless instances and horizontal scaling
- [ ] ★ Long-running operations: synchronous response vs asynchronous job
- [ ] Resource contention: CPU, memory, DB connections, external APIs
- [ ] Backpressure and concurrency limits
- [ ] Request timeouts and slow dependencies
- [ ] Capacity bottlenecks in an application server (workers, event loop, pool sizes)

## Later: (+) Hands-on mini build: Papers API, step 4

- Make DB access async; add an endpoint that calls an external API with `httpx` + timeout
- Deliberately put `time.sleep` in an async endpoint, load test it, then fix it
- Limit concurrent outbound calls with a semaphore

## (+) Design exercise (15-min sketch in session; full version later)

Design an "LLM proxy" service that many internal apps call: concurrency limits per app,
timeouts, streaming responses, and what happens when the upstream provider slows down.

## Expected understanding (self-check)

- [ ] Explain what happens when an async endpoint awaits I/O
- [ ] Explain why async does not speed up CPU-heavy work
- [ ] Choose between async I/O, threads and processes
- [ ] Explain how blocking code stalls the event loop
- [ ] Explain concurrent request handling and why connection limits matter
- [ ] Decide when work belongs in the request vs a background job

## Videos & reading

_Videos: see the "Study checklist" table above._

### Reading (full list: `../../Resources.md`)

**Backend Engineering**

- [Real Python: Async IO in Python](https://realpython.com/async-io-python/)
- [FastAPI docs: Concurrency and async/await](https://fastapi.tiangolo.com/async/)

**System Design**

- [System Design Primer](https://github.com/donnemartin/system-design-primer): horizontal scaling, application layer
- [ByteByteGo system-design-101](https://github.com/ByteByteGoHq/system-design-101)

## Notes files (one per topic)

- [Sync vs async, `async`/`await`, event loop](learnings/01-async-await-event-loop.md)
- [I/O vs CPU-bound, concurrency vs parallelism](learnings/02-io-vs-cpu-bound-and-concurrency.md)
- [Threads vs processes + the GIL](learnings/03-threads-processes-gil.md)
- [Blocking calls in async endpoints](learnings/04-blocking-calls-in-async-endpoints.md)
- [Many concurrent users + horizontal scaling; request vs background job](learnings/05-concurrent-users-and-background-jobs.md)

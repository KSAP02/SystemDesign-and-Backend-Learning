# Day 6: Redis, caching and performance

**Status:** ⬜ Not started · **Date:**
**Legend:** (+) = added to the original plan · ★ = essential (covered in the 90-min session) · unmarked = later backlog

## Today's session (90 min · essentials only · hard stop)

| Time | Block |
|---|---|
| 0:00–0:10 | Recall quiz on Day 5 |
| 0:10–0:30 | Redis: what it is, data structures, key design, TTL |
| 0:30–0:55 | Caching patterns (cache-aside, write-through, write-behind); invalidation and stale data |
| 0:55–1:15 | Where caching belongs (client/CDN/app/DB); shared cache across instances |
| 1:15–1:30 | Design sketch: caching layer for a read-heavy feed |

## Study checklist (5 topics)

Text in `code` is a YouTube search phrase: pick a short video (5–15 min). Change ⬜ to ✅ when a topic is done.

| Done | # | Topic | Subject | Watch | Read |
|---|---|---|---|---|---|
| ⬜ | 1 | Redis basics + data structures | BE | `Redis explained data structures` | [Redis docs](https://redis.io/docs/latest/): data types |
| ⬜ | 2 | Key design + TTL | BE | None | [Redis docs](https://redis.io/docs/latest/): key expiration |
| ⬜ | 3 | Caching patterns: cache-aside, write-through, write-behind | BE | `caching strategies cache aside write through write behind` | [System Design Primer](https://github.com/donnemartin/system-design-primer): cache section |
| ⬜ | 4 | Cache invalidation + stale data | BE | `cache invalidation explained` | None |
| ⬜ | 5 | Where caching belongs + shared cache | SD | `ByteByteGo caching system design` | [Hello Interview: core concepts](https://www.hellointerview.com/learn/system-design/in-a-hurry/core-concepts): caching |

Tick the ★ items below as they are covered. Everything **not** ★, the hands-on build and the full
design exercise are **Later (backlog)**, collected in `../../Backlog.md`: do them whenever there is spare time, after the 10 days if needed.

## Warm-up

- [ ] 10–15 min recall quiz on Day 5 (JWT, OAuth, RBAC, tenant isolation)

## Backend Engineering (implementation)

- [ ] ★ What Redis is; how an in-memory store works at a high level
- [ ] ★ Data structures: strings, hashes, lists, sets, sorted sets
- [ ] ★ Key design, expiration and TTL
- [ ] ★ Caching patterns: cache-aside, write-through, write-behind
- [ ] ★ Cache invalidation and stale data
- [ ] Cache hits, misses, eviction policies (LRU, LFU)
- [ ] Redis for rate limiting and temporary state
- [ ] Redis connection management
- [ ] Persistence basics (RDB vs AOF)
- [ ] Cache stampede prevention basics (locks, jittered TTL, early refresh)
- [ ] (+) Rate-limiting algorithms: fixed window, sliding window, token bucket, leaky bucket

## System Design (architecture)

- [ ] ★ Where caching belongs: client, CDN, application, database/query layer
- [ ] ★ Distributed/shared cache across application instances
- [ ] Cache consistency and invalidation trade-offs
- [ ] Hot keys and cache stampedes
- [ ] Cache vs database: what belongs where
- [ ] CDN basics and static content delivery
- [ ] When caching helps vs adds unnecessary complexity
- [ ] (+) Semantic caching for LLM responses (cache by meaning, not exact key)

## Later: (+) Hands-on mini build: Papers API, step 6

- Add Redis (Docker); cache-aside on `GET /papers/{id}` with TTL; invalidate on update
- Token-bucket rate limiter per user as a dependency/middleware

## (+) Design exercise (15-min sketch in session; full version later)

Design a distributed rate limiter for a public API (per user and per IP), plus a caching layer
for a news-feed read path. Cover hot keys and what happens when Redis is down.

## Expected understanding (self-check)

- [ ] Explain what Redis is used for and why it is fast
- [ ] Walk through a cache-aside read flow
- [ ] Explain TTL, invalidation and stale data
- [ ] Identify when caching helps and when it is risky
- [ ] Explain why a shared cache matters with multiple instances
- [ ] Discuss cache stampedes and how to reduce them

## Videos & reading

_Videos: see the "Study checklist" table above._

### Reading (full list: `../../Resources.md`)

**Backend Engineering**

- [Redis docs](https://redis.io/docs/latest/): data types, key expiration

**System Design**

- [System Design Primer](https://github.com/donnemartin/system-design-primer): cache section (cache-aside, write-through, write-behind), CDN
- [Hello Interview: core concepts](https://www.hellointerview.com/learn/system-design/in-a-hurry/core-concepts): caching

## Notes files (one per topic)

- [Redis basics + data structures](learnings/01-redis-basics-and-data-structures.md)
- [Key design + TTL](learnings/02-key-design-and-ttl.md)
- [Caching patterns: cache-aside, write-through, write-behind](learnings/03-caching-patterns.md)
- [Cache invalidation + stale data](learnings/04-cache-invalidation.md)
- [Where caching belongs + shared cache](learnings/05-where-to-cache.md)

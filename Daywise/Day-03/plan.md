# Day 3: Indexing, query performance and database scaling

**Status:** ⬜ Not started · **Date:**
**Legend:** (+) = added to the original plan · ★ = essential (covered in the 90-min session) · unmarked = later backlog

## Today's session (90 min · essentials only · hard stop)

| Time | Block |
|---|---|
| 0:00–0:10 | Recall quiz on Day 2 |
| 0:10–0:35 | Indexes: why they exist, B-tree, composite/unique/partial, column order |
| 0:35–0:50 | `EXPLAIN` / `EXPLAIN ANALYZE` (seq scan vs index scan); N+1 problem |
| 0:50–1:15 | Vertical vs horizontal scaling; primary-replica, read replicas, replication lag, read-after-write |
| 1:15–1:30 | Design sketch: URL shortener (data model, key generation, read scaling) |

## Study checklist (5 topics)

Text in `code` is a YouTube search phrase: pick a short video (5–15 min). Change ⬜ to ✅ when a topic is done.

| Done | # | Topic | Subject | Watch | Read |
|---|---|---|---|---|---|
| ⬜ | 1 | Indexes: B-tree, composite, column order | BE | `Hussein Nasser database indexing explained` | [Use The Index, Luke](https://use-the-index-luke.com/): anatomy of an index |
| ⬜ | 2 | `EXPLAIN` and `EXPLAIN ANALYZE` | BE | `Postgres EXPLAIN ANALYZE explained` | None |
| ⬜ | 3 | N+1 query problem | BE | `N+1 query problem explained ORM` | None |
| ⬜ | 4 | Vertical vs horizontal DB scaling | SD | `vertical vs horizontal scaling database` | [Hello Interview: core concepts](https://www.hellointerview.com/learn/system-design/in-a-hurry/core-concepts): scaling |
| ⬜ | 5 | Read replicas + replication lag | SD | `database replication read replicas replication lag` | [System Design Primer](https://github.com/donnemartin/system-design-primer): replication |

Tick the ★ items below as they are covered. Everything **not** ★, the hands-on build and the full
design exercise are **Later (backlog)**, collected in `../../Backlog.md`: do them whenever there is spare time, after the 10 days if needed.

## Warm-up

- [ ] 10–15 min recall quiz on Day 2 (schemas, joins, ACID, isolation levels)

## Backend Engineering (implementation)

- [ ] ★ Why indexes exist and how they speed up reads
- [ ] ★ B-tree indexes; basics of hash indexes
- [ ] ★ Single-column, composite, unique, partial indexes; column order in composite indexes
- [ ] ★ Reading query plans: `EXPLAIN` and `EXPLAIN ANALYZE` (seq scan vs index scan)
- [ ] ★ N+1 query problem and ORM query efficiency (eager loading)
- [ ] Selectivity and the cost of maintaining indexes
- [ ] Common causes of slow queries
- [ ] Connection pooling and connection lifecycle
- [ ] Offset vs cursor/keyset pagination
- [ ] (+) Vector indexes at a conceptual level (HNSW, IVF): approximate nearest neighbour vs exact B-tree lookup

## System Design (architecture)

- [ ] ★ Vertical vs horizontal database scaling
- [ ] ★ Primary-replica architecture and read replicas
- [ ] ★ Replication lag and read-after-write consistency
- [ ] Partitioning vs sharding; range vs hash partitioning
- [ ] When database scaling is actually needed
- [ ] Database bottlenecks and workload-based design
- [ ] (+) Consistent hashing: why plain `hash % N` breaks when nodes change

## Later: (+) Hands-on mini build: Papers API, step 3

- Seed ~100k rows; find a slow query with `EXPLAIN ANALYZE`, add the right index, compare
- Reproduce an N+1 on papers → notes, then fix it with eager loading
- Switch the list endpoint to cursor pagination

## (+) Design exercise (15-min sketch in session; full version later)

Design a URL shortener: API, data model, key generation, read-heavy scaling (replicas, caching later), sharding key.

## Expected understanding (self-check)

- [ ] Explain how an index works and why it is not free
- [ ] Choose an index for a query pattern; explain read vs write trade-off
- [ ] Read a basic query plan (seq scan vs index scan)
- [ ] Explain N+1 and how to avoid it
- [ ] Explain replication vs partitioning vs sharding
- [ ] Explain read replicas and replication lag
- [ ] Explain why cursor pagination beats large offsets

## Videos & reading

_Videos: see the "Study checklist" table above._

### Reading (full list: `../../Resources.md`)

**Backend Engineering**

- [Use The Index, Luke](https://use-the-index-luke.com/): anatomy of an index, the WHERE clause
- [CMU 15-445 Database Systems](https://15445.courses.cs.cmu.edu/): B+tree lecture if time

**System Design**

- [System Design Primer](https://github.com/donnemartin/system-design-primer): replication, federation, sharding, denormalization
- [Hello Interview: core concepts](https://www.hellointerview.com/learn/system-design/in-a-hurry/core-concepts): scaling / sharding

## Notes files (one per topic)

- [Indexes: B-tree, composite, column order](learnings/01-indexes.md)
- [`EXPLAIN` and `EXPLAIN ANALYZE`](learnings/02-explain-query-plans.md)
- [N+1 query problem](learnings/03-n-plus-1-problem.md)
- [Vertical vs horizontal DB scaling](learnings/04-vertical-vs-horizontal-scaling.md)
- [Read replicas + replication lag](learnings/05-read-replicas-and-replication-lag.md)

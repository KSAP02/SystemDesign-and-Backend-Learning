# Day 2: SQL, relational data modelling and transactions

**Status:** ⬜ Not started · **Date:**
**Legend:** (+) = added to the original plan · ★ = essential (covered in the 90-min session) · unmarked = later backlog

## Today's session (90 min · essentials only · hard stop)

| Time | Block |
|---|---|
| 0:00–0:10 | Recall quiz on Day 1 |
| 0:10–0:30 | Relational basics: tables, keys, constraints; 1-1, 1-N, N-N relationships |
| 0:30–0:50 | SQL: joins, grouping/aggregation, subqueries (write a few queries) |
| 0:50–1:15 | Transactions, ACID, isolation levels and concurrency anomalies |
| 1:15–1:30 | SQL vs NoSQL by access pattern; transaction boundaries; quick bookstore schema sketch |

## Study checklist (5 topics)

Text in `code` is a YouTube search phrase: pick a short video (5–15 min). Change ⬜ to ✅ when a topic is done.

| Done | # | Topic | Subject | Watch | Read |
|---|---|---|---|---|---|
| ⬜ | 1 | Tables, keys, constraints, relationships | BE | `relational database primary key foreign key relationships explained` | [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html): "The SQL Language" |
| ⬜ | 2 | SQL joins, grouping, subqueries | BE | `SQL joins and group by explained` | [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html): joins, aggregate functions |
| ⬜ | 3 | Transactions and ACID | BE | `Hussein Nasser ACID` | [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html): "Transactions" |
| ⬜ | 4 | Isolation levels and anomalies | BE | `database isolation levels dirty read phantom read explained` | None |
| ⬜ | 5 | SQL vs NoSQL + strong consistency | SD | `ByteByteGo SQL vs NoSQL` | [System Design Primer](https://github.com/donnemartin/system-design-primer): database section |

Tick the ★ items below as they are covered. Everything **not** ★, the hands-on build and the full
design exercise are **Later (backlog)**, collected in `../../Backlog.md`: do them whenever there is spare time, after the 10 days if needed.

## Warm-up

- [ ] 10–15 min recall quiz on Day 1 (HTTP, REST, requirements, architecture styles)

## Backend Engineering (implementation)

- [ ] ★ Relational database basics and PostgreSQL
- [ ] ★ Tables, rows, columns, primary keys, foreign keys, constraints
- [ ] ★ Relationships: one-to-one, one-to-many, many-to-many (junction tables)
- [ ] ★ SQL queries: `SELECT`, filtering, joins, grouping, aggregation, subqueries
- [ ] ★ Transactions and ACID
- [ ] ★ Isolation levels and concurrency problems (dirty read, non-repeatable read, phantom, lost update)
- [ ] Normalization: 1NF, 2NF, 3NF; when to denormalize
- [ ] ORM concepts: SQLAlchemy sessions, relationships, transactions
- [ ] Database migrations and schema evolution (Alembic)

## System Design (architecture)

- [ ] ★ SQL vs NoSQL: choosing based on access patterns and relationships
- [ ] ★ Strong consistency needs and transaction boundaries
- [ ] Database types: relational, document, key-value, graph, wide-column (use cases)
- [ ] Data modelling from application access patterns
- [ ] Read-heavy vs write-heavy workloads
- [ ] Database connection limits and connection pooling
- [ ] (+) OLTP vs OLAP: transactional DBs (Postgres) vs analytical warehouses (Redshift, BigQuery); row vs column storage

## Later: (+) Hands-on mini build: Papers API, step 2

Replace in-memory storage with PostgreSQL (Docker container) + SQLAlchemy.
- Tables: `users`, `papers`, `notes`, `paper_shares` (many-to-many)
- First Alembic migration
- One endpoint that needs a transaction (e.g. share a paper + write an audit row together)

## (+) Design exercise (15-min sketch in session; full version later)

Design the schema for an online bookstore (users, books, orders, order items, reviews).
Justify keys, constraints, normalization level, and which operations need transactions.

## Expected understanding (self-check)

- [ ] Design a relational schema for users, projects, papers and notes
- [ ] Write and explain common joins and aggregations
- [ ] Explain why normalization reduces duplication and when denormalization helps reads
- [ ] Explain ACID and why multi-step changes need transactions
- [ ] Describe what a transaction and an ORM session do
- [ ] Justify PostgreSQL for structured, relational data

## Videos & reading

_Videos: see the "Study checklist" table above._

### Reading (full list: `../../Resources.md`)

**Backend Engineering**

- [PostgreSQL tutorial (official)](https://www.postgresql.org/docs/current/tutorial.html): SQL language, joins, aggregates, transactions
- [CMU 15-445 Database Systems](https://15445.courses.cs.cmu.edu/): single lecture on concurrency control / transactions if time

**System Design**

- [System Design Primer](https://github.com/donnemartin/system-design-primer): database section (RDBMS, NoSQL, SQL vs NoSQL)
- [Hello Interview: core concepts](https://www.hellointerview.com/learn/system-design/in-a-hurry/core-concepts): data modeling / databases

## Notes files (one per topic)

- [Tables, keys, constraints, relationships](learnings/01-tables-keys-relationships.md)
- [SQL joins, grouping, subqueries](learnings/02-sql-joins-grouping-subqueries.md)
- [Transactions and ACID](learnings/03-transactions-and-acid.md)
- [Isolation levels and anomalies](learnings/04-isolation-levels.md)
- [SQL vs NoSQL + strong consistency](learnings/05-sql-vs-nosql.md)

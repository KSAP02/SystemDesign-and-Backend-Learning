# Backlog: topics deferred from the 10-day essentials sprint

Everything not covered in the 90-min sessions lives here. Pick items up whenever there is spare time,
during or after the 10 days. Tick them here (this file is the source of truth for later items).

Suggested priority after Day 10: the (+) topics and remaining non-★ topics first, then the full design
exercises and mock interviews. **Hands-on build steps are paused** and only start if the learner asks.

## Day 1: HTTP, REST APIs and backend architecture

**Backend Engineering**

- [ ] Input validation and serialization with Pydantic
- [ ] FastAPI routing, dependency injection, middleware, exception handling
- [ ] API pagination, filtering, sorting and versioning
- [ ] (+) Beyond request/response: WebSockets, Server-Sent Events (SSE), long polling, gRPC (when to use each)

**System Design**

- [ ] Monolith vs modular monolith vs microservices: trade-offs
- [ ] High-level design (HLD) vs low-level design (LLD)
- [ ] Reverse proxy vs API gateway (vs load balancer)

**Hands-on build (Papers API, step 1)**

- [ ] Build step:
  In `Build/`: a FastAPI app with CRUD for `/papers` (in-memory storage for now).
  - Pydantic request/response models, consistent error format (`{"error": {"code", "message"}}`)
  - Correct status codes (201, 204, 404, 409, 422)
  - Pagination (`?limit=&offset=`), filtering and sorting on the list endpoint
  - One middleware (request-ID + timing header) and one dependency (e.g. a fake current user)

**Full design exercise**

- [ ] Design the REST API for a paper-sharing app (users upload papers, add notes, share with others). List the resources, endpoints, methods, status codes, and 3 functional + 3 non-functional requirements.

## Day 2: SQL, relational data modelling and transactions

**Backend Engineering**

- [ ] Normalization: 1NF, 2NF, 3NF; when to denormalize
- [ ] ORM concepts: SQLAlchemy sessions, relationships, transactions
- [ ] Database migrations and schema evolution (Alembic)

**System Design**

- [ ] Database types: relational, document, key-value, graph, wide-column (use cases)
- [ ] Data modelling from application access patterns
- [ ] Read-heavy vs write-heavy workloads
- [ ] Database connection limits and connection pooling
- [ ] (+) OLTP vs OLAP: transactional DBs (Postgres) vs analytical warehouses (Redshift, BigQuery); row vs column storage

**Hands-on build (Papers API, step 2)**

- [ ] Build step:
  Replace in-memory storage with PostgreSQL (Docker container) + SQLAlchemy.
  - Tables: `users`, `papers`, `notes`, `paper_shares` (many-to-many)
  - First Alembic migration
  - One endpoint that needs a transaction (e.g. share a paper + write an audit row together)

**Full design exercise**

- [ ] Design the schema for an online bookstore (users, books, orders, order items, reviews). Justify keys, constraints, normalization level, and which operations need transactions.

## Day 3: Indexing, query performance and database scaling

**Backend Engineering**

- [ ] Selectivity and the cost of maintaining indexes
- [ ] Common causes of slow queries
- [ ] Connection pooling and connection lifecycle
- [ ] Offset vs cursor/keyset pagination
- [ ] (+) Vector indexes at a conceptual level (HNSW, IVF): approximate nearest neighbour vs exact B-tree lookup

**System Design**

- [ ] Partitioning vs sharding; range vs hash partitioning
- [ ] When database scaling is actually needed
- [ ] Database bottlenecks and workload-based design
- [ ] (+) Consistent hashing: why plain `hash % N` breaks when nodes change

**Hands-on build (Papers API, step 3)**

- [ ] Build step:
  - Seed ~100k rows; find a slow query with `EXPLAIN ANALYZE`, add the right index, compare
  - Reproduce an N+1 on papers → notes, then fix it with eager loading
  - Switch the list endpoint to cursor pagination

**Full design exercise**

- [ ] Design a URL shortener: API, data model, key generation, read-heavy scaling (replicas, caching later), sharding key.

## Day 4: Python async, concurrency and request handling

**Backend Engineering**

- [ ] Async HTTP and database clients (httpx, asyncpg / SQLAlchemy async)
- [ ] Timeouts, cancellation and resource cleanup
- [ ] Connection pools and limiting concurrent work (semaphores)
- [ ] (+) Concurrent LLM/API calls: `asyncio.gather` with limits, token/rate budgets, streaming responses

**System Design**

- [ ] Resource contention: CPU, memory, DB connections, external APIs
- [ ] Backpressure and concurrency limits
- [ ] Request timeouts and slow dependencies
- [ ] Capacity bottlenecks in an application server (workers, event loop, pool sizes)

**Hands-on build (Papers API, step 4)**

- [ ] Build step:
  - Make DB access async; add an endpoint that calls an external API with `httpx` + timeout
  - Deliberately put `time.sleep` in an async endpoint, load test it, then fix it
  - Limit concurrent outbound calls with a semaphore

**Full design exercise**

- [ ] Design an "LLM proxy" service that many internal apps call: concurrency limits per app, timeouts, streaming responses, and what happens when the upstream provider slows down.

## Day 5: Authentication, authorization and API security

**Backend Engineering**

- [ ] CORS and CSRF: what each protects against
- [ ] SQL injection and parameterized queries
- [ ] Input validation, secrets management
- [ ] (+) API keys for service clients; opaque tokens vs JWTs

**System Design**

- [ ] Identity provider vs application authorization
- [ ] Stateless token validation vs centralized sessions
- [ ] Enforcing authorization at API, service and data-access layers
- [ ] Trust boundaries and service-to-service authentication
- [ ] Security vs usability: token expiry and revocation

**Hands-on build (Papers API, step 5)**

- [ ] Build step:
  - Register/login with hashed passwords; issue JWT access + refresh tokens
  - `get_current_user` dependency; roles (viewer/editor/admin)
  - Ownership check: users can only read papers they own or that are shared with them

**Full design exercise**

- [ ] Design auth for a multi-tenant SaaS: SSO via an identity provider, roles per workspace, how every query is scoped to a tenant, and how to revoke access immediately.

## Day 6: Redis, caching and performance

**Backend Engineering**

- [ ] Cache hits, misses, eviction policies (LRU, LFU)
- [ ] Redis for rate limiting and temporary state
- [ ] Redis connection management
- [ ] Persistence basics (RDB vs AOF)
- [ ] Cache stampede prevention basics (locks, jittered TTL, early refresh)
- [ ] (+) Rate-limiting algorithms: fixed window, sliding window, token bucket, leaky bucket

**System Design**

- [ ] Cache consistency and invalidation trade-offs
- [ ] Hot keys and cache stampedes
- [ ] Cache vs database: what belongs where
- [ ] CDN basics and static content delivery
- [ ] When caching helps vs adds unnecessary complexity
- [ ] (+) Semantic caching for LLM responses (cache by meaning, not exact key)

**Hands-on build (Papers API, step 6)**

- [ ] Build step:
  - Add Redis (Docker); cache-aside on `GET /papers/{id}` with TTL; invalidate on update
  - Token-bucket rate limiter per user as a dependency/middleware

**Full design exercise**

- [ ] Design a distributed rate limiter for a public API (per user and per IP), plus a caching layer for a news-feed read path. Cover hot keys and what happens when Redis is down.

## Day 7: Celery, background jobs and message queues

**Backend Engineering**

- [ ] Task states and result handling
- [ ] Task time limits and failure handling
- [ ] Scheduling recurring jobs (Celery beat)
- [ ] Dead-letter queues and failed-task handling
- [ ] Monitoring queues and workers (Flower)

**System Design**

- [ ] Event-driven architecture basics
- [ ] Queue depth, worker concurrency, scaling consumers
- [ ] Poison messages and retry storms
- [ ] Eventual consistency in async workflows
- [ ] (+) Kafka vs Celery/RabbitMQ: log (replayable stream) vs task queue
- [ ] (+) Object storage and presigned URLs: uploading large files straight to S3, then processing them

**Hands-on build (Papers API, step 7)**

- [ ] Build step:
  - Upload a PDF → store file → enqueue Celery task → return `job_id` (202 Accepted)
  - Worker extracts text / page count, updates status in Postgres
  - `GET /jobs/{id}` status endpoint; retries with backoff; make the task idempotent

**Full design exercise**

- [ ] Design a notification system (email, SMS, push): queues per channel, retries, deduplication, user preferences, rate limits, and what happens when a provider is down.

## Day 8: Docker, testing, deployment and observability

**Backend Engineering**

- [ ] Testing database interactions and external dependencies
- [ ] Environment-based configuration and secrets
- [ ] Basic CI/CD pipeline stages
- [ ] Logging and structured logs
- [ ] Metrics and health endpoints
- [ ] Distributed tracing basics (OpenTelemetry)
- [ ] Production vs development configuration

**System Design**

- [ ] High availability and redundancy; single points of failure
- [ ] Rolling vs blue-green deployments (and canary)
- [ ] Logs vs metrics vs traces
- [ ] SLIs, SLOs, SLAs
- [ ] Alerting and incident response basics

**Hands-on build (Papers API, step 8)**

- [ ] Build step:
  - Dockerfile + `docker-compose.yml` (api, postgres, redis, worker)
  - Pytest: unit tests for services, API tests with a test DB, mock the external call
  - `/health/live` and `/health/ready`; JSON structured logging with request IDs
  - Simple GitHub Actions workflow: lint + test

**Full design exercise**

- [ ] Design the production deployment for a 3-tier web app: load balancer, N API instances, DB primary + replica, Redis, workers. Identify every single point of failure and how to remove it; define 2 SLOs.

## Day 9: Distributed systems, reliability and failure handling

**Backend Engineering**

- [ ] Bulkhead pattern
- [ ] Graceful shutdown
- [ ] Distributed locks: purpose and risks
- [ ] Handling partial failures
- [ ] Safe external API integration
- [ ] Database transaction boundaries
- [ ] (+) LLM provider fallback: primary/secondary providers, model tiering, degraded responses

**System Design**

- [ ] CAP theorem and its practical limits (and PACELC)
- [ ] Consistency models: strong, eventual, read-your-writes
- [ ] Redundancy, failover, disaster recovery basics (RPO/RTO)
- [ ] Single points of failure
- [ ] Distributed transactions: why they are hard
- [ ] Saga pattern and compensating actions (and the outbox pattern)
- [ ] Service discovery basics

**Hands-on build (Papers API, step 9)**

- [ ] Build step:
  - Wrap the external call with timeout + retry (backoff + jitter) + a simple circuit breaker
  - Idempotency-Key header on `POST /papers` stored in Redis
  - Graceful shutdown for API and worker

**Full design exercise**

- [ ] Design a payment/checkout flow across order, payment and inventory services: idempotency, saga with compensations, what the user sees when the payment provider times out.

## Day 10: Architecture patterns and system design interview practice

**Backend Engineering**

- [ ] Dependency injection
- [ ] Modular monolith design
- [ ] Configuration and environment separation
- [ ] Revision: API and DB design, testing, error handling
- [ ] Choosing abstractions without overengineering

**System Design**

- [ ] Scaling and reliability revision
- [ ] Trade-offs: simplicity, cost, latency, consistency, maintainability
- [ ] (+) Search basics: inverted index, BM25, keyword vs vector vs hybrid search
- [ ] (+) RAG system design: ingestion pipeline, chunking, vector store, retrieval, reranking, LLM, caching, evaluation

**Hands-on build (Papers API, step 10)**

- [ ] Build step:
  Refactor `Build/` into layers (routers → services → repositories), and write a short README
  architecture section with a diagram.

**Remaining mock interviews** (file upload service is done in the session)

- [ ] Design a multi-tenant research/document management platform
- [ ] Design a search service for a large document collection
- [ ] (+) Design a RAG-based Q&A system for a company's documents

# 10-Day Backend Engineering (BE) & System Design (SD) Learning Plan

## Goal

Prepare for backend engineering and system design interviews for Applied
AI / AI Engineer roles. This plan focuses on commonly tested
fundamentals rather than trying to cover every backend or
distributed-systems topic.

You already have experience with Python, FastAPI, SQL, Docker, AWS, MCP,
RAG and retrieval systems. Use those experiences as examples when
learning. AI engineering topics are intentionally excluded except where
they connect to backend architecture.

For each day: - **BE (Backend Engineering):** implementation-level
knowledge --- how a backend component works. - **SD (System Design):**
architecture-level knowledge --- how components fit together and what
trade-offs they introduce. - **Expected understanding:** what you should
be able to explain or reason through by the end of the day.

------------------------------------------------------------------------

## Day 1 --- HTTP, REST APIs and backend architecture

### BE topics

-   Client-server request/response lifecycle.
-   HTTP and HTTPS fundamentals: methods, status codes, headers, cookies
    and request bodies.
-   REST principles and resource-oriented API design.
-   Designing endpoints, request/response schemas and consistent error
    responses.
-   Input validation and serialization with Pydantic.
-   FastAPI routing, dependency injection, middleware and exception
    handling.
-   API pagination, filtering, sorting and versioning.
-   Idempotent HTTP methods and when `POST` can be made idempotent.

### SD topics

-   Functional vs non-functional requirements.
-   Latency, throughput, availability, reliability and scalability.
-   Monolith, modular monolith and microservices: characteristics and
    trade-offs.
-   High-level design vs low-level design.
-   Reverse proxy and API gateway: what they do and how they differ.
-   Stateless request handling.

### Expected understanding

By the end of the day, you should be able to: - Trace a request from a
client through a FastAPI application and back. - Design a clean REST API
for a resource such as research projects or uploaded papers. - Explain
common HTTP status codes and choose suitable methods. - Explain the
difference between a monolith, modular monolith and microservices, and
why a modular monolith is often a sensible starting point. - Translate a
product requirement into functional and non-functional requirements. -
Explain latency, throughput, availability and scalability without mixing
them up.

### Connection to your experience

Relate this to your FastAPI services, MCP server endpoints and
integrations. Be ready to explain how a request enters your service,
gets validated, invokes application logic and returns a response.

------------------------------------------------------------------------

## Day 2 --- SQL, relational data modelling and transactions

### BE topics

-   Relational database fundamentals and PostgreSQL.
-   Tables, rows, columns, primary keys, foreign keys and constraints.
-   One-to-one, one-to-many and many-to-many relationships.
-   SQL queries: `SELECT`, filtering, joins, grouping, aggregation and
    subqueries.
-   Normalization: 1NF, 2NF and 3NF; when denormalization may be useful.
-   Transactions and ACID properties.
-   Isolation levels and common concurrency problems.
-   ORM concepts and SQLAlchemy sessions, relationships and
    transactions.
-   Database migrations and schema evolution.

### SD topics

-   Choosing SQL vs NoSQL based on access patterns and data
    relationships.
-   Relational, document, key-value, graph and wide-column database use
    cases.
-   Data modelling from application access patterns.
-   Read-heavy vs write-heavy workloads.
-   Strong consistency needs and transaction boundaries.
-   Database connection limits and connection pooling.

### Expected understanding

By the end of the day, you should be able to: - Design a relational
schema for users, research projects, papers and notes. - Write and
explain common SQL joins and aggregations. - Explain why normalization
reduces duplication and when denormalization can improve read
performance. - Explain ACID and why transactions matter when multiple
database changes must succeed or fail together. - Describe what a
database transaction and ORM session do. - Justify choosing PostgreSQL
for structured, relational application data.

### Connection to your experience

Relate this to your SQL work with Redshift, analytics queries,
application persistence and data models. Distinguish analytical data
warehouses such as Redshift from transactional application databases
such as PostgreSQL.

------------------------------------------------------------------------

## Day 3 --- Indexing, query performance and database scaling

### BE topics

-   Why indexes exist and how they speed up reads.
-   B-tree indexes and the basics of hash indexes.
-   Single-column, composite, unique and partial indexes.
-   How column order affects composite indexes.
-   Selectivity and the cost of maintaining indexes.
-   Reading query plans with `EXPLAIN` and the basics of
    `EXPLAIN ANALYZE`.
-   Common causes of slow queries.
-   N+1 query problem and ORM query efficiency.
-   Connection pooling and database connection lifecycle.
-   Offset vs cursor/keyset pagination.

### SD topics

-   Vertical vs horizontal database scaling.
-   Primary-replica architecture and read replicas.
-   Replication lag and read-after-write considerations.
-   Partitioning vs sharding.
-   Range and hash partitioning at a conceptual level.
-   When database scaling is actually needed.
-   Database bottlenecks and workload-based design.

### Expected understanding

By the end of the day, you should be able to: - Explain how an index
works conceptually and why indexes are not free. - Choose a sensible
index for a query pattern and explain the trade-off between read speed
and write overhead. - Read a basic query plan and identify a sequential
scan or index scan. - Explain the N+1 problem and ways to avoid it. -
Explain the difference between replication, partitioning and sharding. -
Describe why read replicas help read-heavy workloads and what
replication lag means. - Explain why cursor pagination can be more
stable and efficient than large offset pagination.

### Connection to your experience

Use your Redshift query experience and PostgreSQL work as examples. Be
prepared to discuss how you would investigate a slow query rather than
simply saying you would add an index.

------------------------------------------------------------------------

## Day 4 --- Python async, concurrency and request handling

### BE topics

-   Synchronous vs asynchronous execution.
-   `async` and `await`, coroutines and tasks.
-   Event loop fundamentals.
-   I/O-bound vs CPU-bound work.
-   Concurrency vs parallelism.
-   Threading vs multiprocessing.
-   Python GIL: what it affects and what it does not mean.
-   Async HTTP and database clients.
-   Blocking calls inside async endpoints.
-   Timeouts, cancellation and resource cleanup.
-   Connection pools and limiting concurrent work.

### SD topics

-   Handling concurrent requests and many simultaneous users.
-   Stateless application instances and horizontal scaling.
-   Resource contention: CPU, memory, database connections and external
    APIs.
-   Backpressure and concurrency limits.
-   Request timeouts and slow dependencies.
-   Long-running operations: synchronous response vs asynchronous job.
-   Capacity bottlenecks in an application server.

### Expected understanding

By the end of the day, you should be able to: - Explain what happens
when an async FastAPI endpoint awaits an I/O operation. - Explain why
`async` does not automatically make CPU-heavy work faster. - Choose
between async I/O, threads and processes for different workloads. -
Identify why blocking code can stall an event loop. - Explain how an
application handles concurrent requests and why connection limits
matter. - Decide when an operation should be handled during the request
and when it should become a background job.

### Connection to your experience

Relate this to FastAPI endpoints, external API calls, database calls and
long-running document or analytics operations. Be able to explain
whether the work is I/O-bound or CPU-bound.

------------------------------------------------------------------------

## Day 5 --- Authentication, authorization and API security

### BE topics

-   Authentication vs authorization.
-   Password hashing and salting; why passwords should not be stored in
    plaintext.
-   Session-based authentication vs token-based authentication.
-   JWT structure and validation.
-   Access tokens and refresh tokens.
-   OAuth 2.0 and OpenID Connect: purpose and basic flows.
-   Role-based access control (RBAC) and permissions.
-   Resource-level authorization and ownership checks.
-   CORS and CSRF: what they protect against.
-   SQL injection and parameterized queries.
-   Input validation, secrets management and basic API rate limiting.

### SD topics

-   Designing an authentication flow.
-   Identity provider vs application authorization.
-   Stateless token validation vs centralized sessions.
-   Multi-tenant architecture and tenant isolation.
-   Enforcing authorization at API, service and data-access layers.
-   Trust boundaries and service-to-service authentication.
-   Security and usability trade-offs, including token expiry and
    revocation.

### Expected understanding

By the end of the day, you should be able to: - Walk through
registration, login, token issuance and an authenticated API request. -
Explain what a JWT contains and what must be validated. - Explain the
difference between OAuth 2.0 and JWT; they are not competing
alternatives. - Design basic RBAC and resource ownership checks. -
Explain how to prevent one tenant or user from accessing another user's
records. - Identify common API security risks and describe practical
mitigations.

### Connection to your experience

Relate this to the RBAC and access controls in your MCP analytics
system. Be ready to explain how you enforced read-only SQL access and
differentiated viewer, analyst and admin permissions.

------------------------------------------------------------------------

## Day 6 --- Redis, caching and performance

### BE topics

-   What Redis is and how an in-memory data store works at a high level.
-   Redis data structures: strings, hashes, lists, sets and sorted sets.
-   Redis key design, expiration and TTL.
-   Caching patterns: cache-aside, write-through and write-behind.
-   Cache hits, misses and eviction basics.
-   Cache invalidation and stale data.
-   Redis for rate limiting and temporary state.
-   Redis connection management.
-   Basic Redis persistence concepts.
-   Cache stampede prevention basics.

### SD topics

-   Where caching belongs: client, CDN, application, database/query
    layer.
-   Distributed caching and shared cache across application instances.
-   Cache consistency and invalidation trade-offs.
-   Hot keys and cache stampedes.
-   Cache vs database: which data belongs where?
-   CDN fundamentals and static content delivery.
-   When caching helps and when it adds unnecessary complexity.

### Expected understanding

By the end of the day, you should be able to: - Explain what Redis is
used for and why it is often faster than querying a database for
repeatedly accessed data. - Implement conceptually a cache-aside read
flow: check cache, read database on miss, then populate cache. - Explain
TTL, cache invalidation and stale data. - Identify cases where caching
is useful and cases where it is risky. - Explain why a shared Redis
cache is useful when an application has multiple instances. - Discuss
cache stampedes and basic ways to reduce them.

### Connection to your experience

Think about caching frequently requested research metadata, user
settings or expensive query results. Also distinguish Redis as a cache
from Redis used as a message broker.

------------------------------------------------------------------------

## Day 7 --- Celery, background jobs and message queues

### BE topics

-   Why background processing is needed.
-   Task queues and message brokers.
-   Producer, broker and consumer/worker roles.
-   Celery architecture: application, broker, workers and result
    backend.
-   Redis as a Celery broker; broker vs result backend.
-   Task states and result handling.
-   Retry policies and exponential backoff.
-   Idempotent task design.
-   Task time limits and failure handling.
-   Scheduling recurring jobs.
-   Dead-letter queue concepts and failed-task handling.
-   Monitoring queues and workers.

### SD topics

-   Synchronous vs asynchronous workflows.
-   Producer-consumer pattern.
-   Event-driven architecture fundamentals.
-   At-most-once vs at-least-once delivery.
-   Why exactly-once processing is difficult; practical deduplication.
-   Queue depth, worker concurrency and scaling consumers.
-   Poison messages and retry storms.
-   Eventual consistency in asynchronous workflows.
-   When to use a queue vs a direct API call.

### Expected understanding

By the end of the day, you should be able to: - Explain why a
long-running operation should not keep an HTTP request open. - Draw the
flow from API request to broker to worker to database/status update. -
Explain the distinct roles of Celery and Redis. - Explain broker vs
result backend. - Describe what happens when a worker crashes or a task
fails. - Explain retries, idempotency and duplicate task execution. -
Reason about scaling workers when the queue backlog grows.

### Connection to your experience

Use PDF ingestion, embedding generation or large analytics jobs as
examples. Your Research Assistant could accept an upload, enqueue
processing and return a job ID while a Celery worker processes the
paper.

------------------------------------------------------------------------

## Day 8 --- Docker, testing, deployment and observability

### BE topics

-   Unit, integration and API testing.
-   Pytest, fixtures and mocking.
-   Testing database interactions and external dependencies.
-   Docker images, containers, volumes and networks.
-   Docker Compose for local multi-service environments.
-   Environment-based configuration and secrets.
-   Basic CI/CD pipeline stages.
-   Application logging and structured logs.
-   Metrics and health endpoints.
-   Distributed tracing fundamentals.
-   Production vs development configuration.

### SD topics

-   Application deployment architecture.
-   Reverse proxy and load balancer roles.
-   Horizontal application scaling.
-   Health checks and readiness vs liveness.
-   High availability and redundancy.
-   Rolling and blue-green deployment concepts.
-   Logs vs metrics vs traces.
-   SLIs, SLOs and SLAs.
-   Alerting and incident response fundamentals.
-   Identifying a single point of failure.

### Expected understanding

By the end of the day, you should be able to: - Explain the difference
between unit, integration and end-to-end tests. - Explain how Docker
packages an application and how Compose connects services such as an
API, database and Redis. - Describe a basic deployment path from code to
a running service. - Explain how multiple application instances sit
behind a load balancer. - Distinguish logs, metrics and traces and
explain when each is useful. - Explain health checks, high availability
and basic deployment strategies.

### Connection to your experience

Relate this to your Dockerized applications and AWS EC2 deployment. Be
ready to describe what was containerized, how configuration was supplied
and how services communicated.

------------------------------------------------------------------------

## Day 9 --- Distributed systems, reliability and failure handling

### BE topics

-   Timeouts and bounded retries.
-   Exponential backoff and jitter.
-   Idempotency keys.
-   Circuit breaker pattern.
-   Bulkhead pattern.
-   Graceful shutdown.
-   Distributed locks: purpose and risks.
-   Handling partial failures.
-   Safe external API integration.
-   Database transaction boundaries.

### SD topics

-   Distributed systems fundamentals.
-   CAP theorem and its practical limitations.
-   Strong, eventual and other consistency models at a high level.
-   Network partitions and partial failures.
-   Redundancy, failover and disaster recovery basics.
-   Circuit breakers, retries and graceful degradation.
-   Single points of failure.
-   Distributed transactions: why they are hard.
-   Saga pattern and compensating actions.
-   Service discovery fundamentals.
-   Consistency vs availability trade-offs.

### Expected understanding

By the end of the day, you should be able to: - Explain why network
calls can fail even when both services are running. - Design bounded
retry behaviour without creating retry storms. - Explain idempotency and
why retries can otherwise create duplicate operations. - Describe how
circuit breakers and bulkheads protect a system. - Explain CAP at a
practical level without reducing it to an oversimplified slogan. -
Explain eventual consistency and give an example. - Describe how a
system should behave when a dependency is unavailable.

### Connection to your experience

Relate this to LLM provider calls, external APIs, database connectivity
and MCP tool execution. Consider what happens when an external provider
times out, returns an error or responds slowly.

------------------------------------------------------------------------

## Day 10 --- Architecture patterns and system design interview practice

### BE topics

-   Separation of concerns.
-   Layered architecture: API/controller, service and data-access
    layers.
-   Repository pattern and service layer.
-   Dependency injection.
-   Modular monolith design.
-   Configuration and environment separation.
-   API and database design revision.
-   Testing and error-handling revision.
-   Choosing abstractions without overengineering.

### SD topics

-   System design interview approach:
    1.  Clarify functional requirements.
    2.  Identify non-functional requirements and constraints.
    3.  Estimate traffic and storage at a basic level.
    4.  Define APIs and data models.
    5.  Draw the high-level architecture.
    6.  Deep-dive into important components.
    7.  Identify bottlenecks and failure modes.
    8.  Explain trade-offs and alternatives.
-   Capacity estimation: requests per second, storage and bandwidth
    basics.
-   Scaling and reliability revision.
-   Architecture trade-offs: simplicity, cost, latency, consistency and
    maintainability.

### Practice designs

-   Design a URL shortener.
-   Design a notification system.
-   Design a file upload and processing service.
-   Design a multi-tenant research/document management platform.
-   Design a search service for a large document collection.

### Expected understanding

By the end of the day, you should be able to: - Structure a backend
codebase into sensible layers and explain why. - Approach an unfamiliar
system design question methodically. - Identify requirements before
choosing technologies. - Sketch APIs, data models and a high-level
architecture. - Explain where caching, queues, databases and load
balancers fit. - Identify likely bottlenecks and failure scenarios. -
Defend design decisions and discuss alternatives rather than presenting
one architecture as universally correct.

### Connection to your experience

Use your existing systems as implementation examples, but use the
Research Assistant or another familiar product as a design exercise.
Clearly distinguish what you have actually implemented from what you
would propose for a larger-scale system.

------------------------------------------------------------------------

# Cross-topic relationships to understand

These subjects should not be learned in isolation. The implementation
and architecture perspectives reinforce each other.

  -----------------------------------------------------------------------
  Topic                   Backend engineering     System design
                          perspective             perspective
  ----------------------- ----------------------- -----------------------
  APIs                    HTTP, REST, FastAPI,    API gateways,
                          validation              statelessness, service
                                                  boundaries

  Databases               SQL, schema, indexes,   Replication, sharding,
                          transactions            consistency, scaling

  Async                   asyncio, threads,       Concurrency, resource
                          processes               limits, backpressure

  Authentication          JWT, OAuth, RBAC        Identity architecture,
                                                  tenant isolation

  Redis                   Data structures, TTL,   Distributed caching,
                          cache operations        invalidation, cache
                                                  consistency

  Celery                  Tasks, workers,         Queue architecture,
                          retries, broker         delivery guarantees,
                                                  worker scaling

  Deployment              Docker, Compose, CI/CD  Load balancing,
                                                  availability,
                                                  deployment strategies

  Reliability             Timeouts, retries,      Failure isolation,
                          idempotency             failover, graceful
                                                  degradation

  Observability           Logs, metrics, traces   Monitoring, SLOs,
                                                  incident detection
  -----------------------------------------------------------------------

# What to prioritize if preparation time becomes limited

## Tier 1 --- Do not skip

-   HTTP and REST API design.
-   SQL, joins, transactions and ACID.
-   Indexing and query optimization.
-   Async Python and concurrency.
-   Authentication, JWT, OAuth and RBAC.
-   Redis and caching.
-   Celery, queues, workers, retries and idempotency.
-   Horizontal scaling and load balancing.
-   Database replication.
-   Reliability: timeouts, retries and circuit breakers.
-   System design requirements and trade-offs.

## Tier 2 --- Understand conceptually

-   Sharding and partitioning.
-   CAP theorem and eventual consistency.
-   Distributed locks.
-   Saga pattern.
-   CDN.
-   Service discovery.
-   Observability and SLOs.
-   Blue-green and rolling deployments.

## Defer for now

-   Kubernetes administration in depth.
-   Kafka cluster operations.
-   Raft and Paxos implementation.
-   Advanced database internals.
-   Complex microservices infrastructure.
-   Cloud certification preparation.

# How to judge whether you have learned a topic

For every topic, check whether you can answer these five questions:

1.  **What problem does it solve?**
2.  **How does it work internally at a high level?**
3.  **How would you implement or use it?**
4.  **What are its limitations and trade-offs?**
5.  **Where would it fit in a real application?**

You do not need to memorize every implementation detail. You should be
able to explain the concept clearly, reason about when to use it, and
connect it to a system you have worked on.

The goal of these 10 days is interview-ready fundamentals, not mastery
of every technology listed.

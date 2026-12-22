# Day 8: Docker, testing, deployment and observability

**Status:** ⬜ Not started · **Date:**
**Legend:** (+) = added to the original plan · ★ = essential (covered in the 90-min session) · unmarked = later backlog

## Today's session (90 min · essentials only · hard stop)

| Time | Block |
|---|---|
| 0:00–0:10 | Recall quiz on Day 7 |
| 0:10–0:25 | Unit vs integration vs end-to-end tests; pytest fixtures and mocking |
| 0:25–0:50 | Docker: images, containers, volumes, networks; Docker Compose |
| 0:50–1:15 | Deployment architecture; reverse proxy + load balancer; horizontal scaling; readiness vs liveness |
| 1:15–1:30 | Design sketch: 3-tier production deployment, find the single points of failure |

## Study checklist (5 topics)

Text in `code` is a YouTube search phrase: pick a short video (5–15 min). Change ⬜ to ✅ when a topic is done.

| Done | # | Topic | Subject | Watch | Read |
|---|---|---|---|---|---|
| ⬜ | 1 | Unit vs integration vs end-to-end tests | BE | `unit vs integration vs end to end testing` | None |
| ⬜ | 2 | Pytest fixtures + mocking | BE | `pytest fixtures and mocking tutorial` | None |
| ⬜ | 3 | Docker + Docker Compose | BE | `Docker images containers volumes networks compose explained` | Docker docs: search "Docker get started" |
| ⬜ | 4 | Deployment, reverse proxy, load balancer | SD | `ByteByteGo proxy vs reverse proxy vs load balancer` | [System Design Primer](https://github.com/donnemartin/system-design-primer): load balancer, reverse proxy |
| ⬜ | 5 | Health checks: readiness vs liveness | SD | `liveness vs readiness probe explained` | None |

Tick the ★ items below as they are covered. Everything **not** ★, the hands-on build and the full
design exercise are **Later (backlog)**, collected in `../../Backlog.md`: do them whenever there is spare time, after the 10 days if needed.

## Warm-up

- [ ] 10–15 min recall quiz on Day 7 (Celery, delivery guarantees, idempotent tasks)

## Backend Engineering (implementation)

- [ ] ★ Unit vs integration vs API/end-to-end tests
- [ ] ★ Pytest, fixtures, mocking
- [ ] ★ Docker images, containers, volumes, networks
- [ ] ★ Docker Compose for multi-service local environments
- [ ] Testing database interactions and external dependencies
- [ ] Environment-based configuration and secrets
- [ ] Basic CI/CD pipeline stages
- [ ] Logging and structured logs
- [ ] Metrics and health endpoints
- [ ] Distributed tracing basics (OpenTelemetry)
- [ ] Production vs development configuration

## System Design (architecture)

- [ ] ★ Application deployment architecture
- [ ] ★ Reverse proxy and load balancer roles; horizontal scaling
- [ ] ★ Health checks: readiness vs liveness
- [ ] High availability and redundancy; single points of failure
- [ ] Rolling vs blue-green deployments (and canary)
- [ ] Logs vs metrics vs traces
- [ ] SLIs, SLOs, SLAs
- [ ] Alerting and incident response basics

## Later: (+) Hands-on mini build: Papers API, step 8

- Dockerfile + `docker-compose.yml` (api, postgres, redis, worker)
- Pytest: unit tests for services, API tests with a test DB, mock the external call
- `/health/live` and `/health/ready`; JSON structured logging with request IDs
- Simple GitHub Actions workflow: lint + test

## (+) Design exercise (15-min sketch in session; full version later)

Design the production deployment for a 3-tier web app: load balancer, N API instances, DB primary + replica,
Redis, workers. Identify every single point of failure and how to remove it; define 2 SLOs.

## Expected understanding (self-check)

- [ ] Explain unit vs integration vs end-to-end tests
- [ ] Explain how Docker packages an app and how Compose wires services together
- [ ] Describe a deployment path from code to running service
- [ ] Explain multiple instances behind a load balancer
- [ ] Distinguish logs, metrics and traces
- [ ] Explain health checks, HA and deployment strategies

## Videos & reading

_Videos: see the "Study checklist" table above._

### Reading (full list: `../../Resources.md`)

**Backend Engineering**

- Docker docs: get started guide (search "Docker get started")

**System Design**

- [Google SRE book](https://sre.google/sre-book/table-of-contents/): Service Level Objectives, Monitoring Distributed Systems
- [System Design Primer](https://github.com/donnemartin/system-design-primer): load balancer, reverse proxy, availability patterns

## Notes files (one per topic)

- [Unit vs integration vs end-to-end tests](learnings/01-testing-types.md)
- [Pytest fixtures + mocking](learnings/02-pytest-fixtures-and-mocking.md)
- [Docker + Docker Compose](learnings/03-docker-and-compose.md)
- [Deployment, reverse proxy, load balancer](learnings/04-deployment-and-load-balancing.md)
- [Health checks: readiness vs liveness](learnings/05-health-checks.md)

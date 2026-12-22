# Backend Engineering & System Design — Learning Workspace

## Purpose

A 10-day, day-by-day study of Backend Engineering (BE) and System Design (SD) fundamentals,
aimed at Applied AI / AI Engineer interviews. The full syllabus is in
`10_day_backend_system_design_plan.md`. Read it at the start of each session before planning the day.

Learner background: MSc Data Science & AI; AI Product Engineer intern. Python, FastAPI, Pydantic, SQL
(Redshift, Supabase/Postgres, SQLite, SQLAlchemy), Docker, AWS EC2/Bedrock, Render/Railway, Caddy, MCP/FastMCP,
LangGraph, RAG, Milvus/FAISS, Neo4j, Pipecat voice pipelines, WebSockets. Full resume:
`Resume_December_2026.pdf` in this folder, kept **for reference only**.

End goal: after the 10 days, apply what we learned to build something innovative (see "Capstone" below).

## Folder structure

```
.
├── 10_day_backend_system_design_plan.md   # the syllabus (do not edit)
├── CLAUDE.md                              # this file: rules + progress tracker
├── Backlog.md                             # all non-essential topics deferred from the 10-day sprint
├── Resources.md                           # study material links (BE + SD), by day
├── Daywise/
│   └── Day-01/ ... Day-10/                # one folder per day
│       ├── plan.md                        # the day's topics split into BE / SD, build task, design
│       │                                  # exercise, videos, checklist (tick topics as covered)
│       ├── learnings/NN-<topic>.md        # one md file per topic in plan.md's Study checklist
│       ├── side-notes/<topic>.md          # doubts answered in the revision session, one file per doubt
│       └── recap.md                       # end-of-day summary, open questions, self-check answers
├── Backend Engineering/                   # topic-wise BE notes (consolidated knowledge)
│   └── <topic>.md                         # e.g. http-and-rest.md, sql-transactions.md
├── System Design/                         # topic-wise SD notes (consolidated knowledge)
│   └── <topic>.md                         # e.g. scalability-basics.md, caching.md
└── Build/                                 # hands-on "Papers API" mini project (created on Day 1)
```

### Conventions

- Day folders: `Daywise/Day-01`, `Daywise/Day-02`, … (two-digit numbers so they sort correctly).
- File names: lowercase-kebab-case, e.g. `fastapi-dependency-injection.md`.
- Daywise files are the **chronological journal** (what we learned that day, in the order we learned it).
- Subject folders are the **topic-wise reference**. At the end of each day, distil the day's notes into
  `Backend Engineering/` and `System Design/` by topic. If a topic file already exists, update/extend it
  rather than creating a duplicate. A topic spanning both (e.g. Redis) gets a BE file (implementation)
  and an SD file (architecture), cross-linked.
- Each topic file should answer the plan's five check questions:
  1. What problem does it solve?
  2. How does it work internally (high level)?
  3. How would you implement or use it?
  4. What are its limitations and trade-offs?
  5. Where would it fit in a real application (general examples)?
- Each topic file ends with a `## Interview questions` section and a `## Sources` section
  (videos, articles, docs used).

## My projects (from resume): reference only

**Teaching rule:** learn every topic on its own terms, from first principles. Do not force resume links
into explanations or topic notes. Project connections are for a separate **brainstorm** step (end of day
or after the 10 days) about how a topic could later be applied to or improve these projects. Record
those ideas in the Capstone idea backlog, not in the topic notes.

| Project | What it is | Key backend pieces |
|---|---|---|
| **Hindi Voice Survey Agent** (The Nudge Institute, pilot) | AI phone agent confirming livestock-service delivery | Pipecat real-time pipeline (VAD → STT → LLM → TTS), barge-in, WebSockets, Plivo calls, Render deploy, fixed phases + time limits, post-call LLM-as-judge → human review, per-call cost tracking, pre-recorded audio |
| **Ask the Table** (MoonfrogLabs, production) | NL analytics over Redshift via Claude | FastAPI + FastMCP on EC2, 20+ typed MCP tools, three-tier RBAC, 256-bit token auth, SELECT-only validation (sqlglot), human-in-the-loop, SQL correction store |
| **Ask the Frog** (prototype) | RAG over historical SQL | Milvus, OpenAI embeddings, reranking, MRR 0.857 |
| **MetricIQ** (hackathon, 3rd place) | Agentic experimentation analytics | Bedrock, Strands + LangGraph 5-role pipeline, cost-aware model tiering, structured tool-calling, deterministic Python stats, EC2 |
| **Hybrid paper retriever** (IAAIR research) | Vector search + citation graph | Milvus + Neo4j over ~10.5k papers / 13k links, eval harness (Recall@k, MRR, nDCG), compute-once/re-score-many |

### Possible brainstorm hooks (use only in the brainstorm step)

| Day | Possible hook |
|---|---|
| 1 HTTP/REST | Ask the Table's FastAPI/FastMCP request path and Pydantic validation; Caddy as reverse proxy; WebSockets/media streaming in the voice agent compared with REST |
| 2 SQL | Redshift (analytics/OLAP) vs Supabase/Postgres (transactional); schema for the SQL correction store; SQLAlchemy sessions |
| 3 Indexing | Redshift sort/dist keys vs Postgres B-tree; Milvus vector indexes (HNSW/IVF) vs B-tree; the slow-query story |
| 4 Async | Pipecat streaming pipeline and barge-in (cancellation!); concurrent LLM/tool calls in MetricIQ; blocking calls inside FastAPI |
| 5 Auth | Ask the Table's RBAC tiers and token auth (opaque token vs JWT); SELECT-only guardrail as defence in depth; multi-team access |
| 6 Caching | Pre-recorded audio = caching fixed outputs; caching Redshift query results / schema metadata; semantic caching of NL→SQL |
| 7 Queues | Post-call judge and human-review routing as async jobs; scheduling outbound survey calls; batch embedding of 10k papers |
| 8 Deploy/observability | EC2 vs Render/Railway; persona simulator and automated tests; per-call cost tracking and transcripts as metrics/logs |
| 9 Reliability | STT/LLM/TTS/telephony failing mid-call: timeouts, fallbacks, graceful degradation; Bedrock model tiering; LLM provider retries |
| 10 Design practice | Scale the voice agent to 100k calls/day; Ask the Table for many tenants; hybrid retrieval as a search service |

Interview rule: always state clearly what was **actually built** and what is **proposed at larger scale**.

## How Claude helps (workflow per day)

1. **Start of day**: open `Daywise/Day-XX/plan.md` (already written for all 10 days) and follow its
   90-min session table. Run the 10-min recall quiz on the previous day, fill in "Videos & reading"
   (short videos only, so they fit the timebox), and update the status tracker below. Tick ★ topics as covered.
2. **Video suggestions**: for each topic, suggest 1–3 videos (prefer the channels listed below),
   with what to focus on and roughly how long. Only give links that have been verified; otherwise give
   the channel + exact search terms. Prefer short, focused videos over long courses.
3. **Reading resources**: when the learner shares a link, PDF or doc, read it and summarise the
   parts relevant to the day's topics, then note it in the topic file's Sources.
4. **Learning**: explain each topic on its own from first principles, with general examples, then quiz the learner.
5. **End of day**: write `recap.md`, consolidate into the subject folders, and update the tracker.
6. **Optional brainstorm**: if the learner wants, brainstorm briefly how the day's topics could be used in
   the resume projects later, and add any good ideas to the Capstone idea backlog.

### Preferred video sources

| Channel / source | Good for |
|---|---|
| ByteByteGo | Short, visual SD concepts (caching, CAP, load balancing, queues) |
| Hussein Nasser | Deep backend/DB/networking internals (HTTP, indexes, connection pooling, proxies) |
| Gaurav Sen | SD fundamentals and interview-style designs |
| Arpit Bhayani | Real-world system internals and DB/Redis deep dives |
| Jordan has no life | SD interview prep, distributed systems |
| CMU Database Group (Andy Pavlo) | Indexing, transactions, query execution (pick single lectures) |
| Martin Kleppmann (Distributed Systems lectures) | Consistency, replication, CAP |
| ArjanCodes / mCoding | Python async, architecture patterns, testing |
| FastAPI / Celery / Redis / PostgreSQL official docs | Implementation reference |

Book reference: *Designing Data-Intensive Applications* (Kleppmann) for Days 2, 3, 7, 9.

## Plan adjustments (agreed additions to the original plan)

The original plan file stays unchanged. These additions are built into each day's `plan.md`, marked **(+)**.

1. **Missing topics added**, spread over the relevant days: WebSockets/SSE/gRPC (D1), OLTP vs OLAP (D2),
   vector indexes and consistent hashing (D3), LLM-call concurrency and token budgets (D4),
   rate-limiting algorithms (D6), Kafka vs Celery and object storage / presigned URLs (D7),
   LLM provider fallback (D9), inverted indexes and RAG system design (D10).
2. **Time-box each day**: 90 minutes, ★ topics only (see Time budget).
3. **Hands-on mini build: PAUSED.** The learner chose no hands-on build for now; doubts and questions
   during sessions take priority. Do not suggest or start build steps unless the learner asks. The steps
   ("Papers API") stay parked in `Backlog.md` for later.
4. **One design sketch per day** (15 min), so Day 10 becomes mock interviews instead of a first attempt.
5. **Daily recall quiz**: 10 min on the previous day before starting new material.

## Time budget (decided)

**Hard stop: 10 calendar days × one 90-minute session = essentials only.**

- Each day's `plan.md` starts with a timed **"Today's session (90 min)"** table covering only the ★ topics,
  plus a 15-minute design sketch (Day 10: one timed mock interview). Day 2 onward starts with a 10-min recall quiz.
- **Keep to the timeboxes.** If a block runs over, move the leftover point to the backlog rather than overrunning.
- **Later (backlog)**: unmarked (non-★) topics, the hands-on Papers API build, the full design exercises
  and the extra mock interviews. Done whenever time allows, during or after the 10 days.
  All of them are collected in **`Backlog.md`** (root), grouped by day and subject; tick items there.
  Anything from a session that overruns its timebox is also added to `Backlog.md`.
- Explanations should fit the timebox: give interview-level depth on ★ topics, not exhaustive coverage.
- **Doubts come first.** The learner asks many questions mid-session; answer them fully. If doubts use up
  a block's time, shorten the design sketch first, then move leftover ★ points to `Backlog.md`.

## Progress tracker

Status legend: ⬜ Not started · 🟨 In progress · ✅ Done

| Day | Topic | Status | Date | Notes |
|---|---|---|---|---|
| 1 | HTTP, REST APIs and backend architecture | 🟨 | 2026-12-22 | plan.md created |
| 2 | SQL, relational data modelling and transactions | ⬜ | | |
| 3 | Indexing, query performance and database scaling | ⬜ | | |
| 4 | Python async, concurrency and request handling | ⬜ | | |
| 5 | Authentication, authorization and API security | ⬜ | | |
| 6 | Redis, caching and performance | ⬜ | | |
| 7 | Celery, background jobs and message queues | ⬜ | | |
| 8 | Docker, testing, deployment and observability | ⬜ | | |
| 9 | Distributed systems, reliability and failure handling | ⬜ | | |
| 10 | Architecture patterns and SD interview practice | ⬜ | | |

**Current day:** Day 1 (in progress). `plan.md` exists for all 10 days.
**Schedule:** Day 1 = 2026-12-22 → Day 10 = 2026-12-31 (hard stop). Backlog continues after that.

### Topic notes index

Add a line here each time a topic file is created in a subject folder.

- Backend Engineering: _none yet_
- System Design: _none yet_

### Open questions / weak areas

Track concepts to revisit; tick them off once clear.

- _none yet_

## Capstone: build something innovative

After Day 10, use the learning to design and (if feasible) build a project that combines BE + SD
concepts with the learner's AI background. Keep a running list of ideas here as they come up during
the days; pick one after Day 10.

Idea backlog:
- _add ideas as they come up_

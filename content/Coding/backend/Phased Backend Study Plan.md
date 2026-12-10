- study-plan
- backend-engineering
- career-growth related:
- "[[Backend Engineering Roadmap]]"

# Phased Backend Engineering Study Plan

> [!info] How to Use This Plan This plan organizes the 12 stages of [[backend_engineering_roadmap]] into **5 progressive phases** (~6–9 months at 10–12 hours/week). Do not rush—each phase ends with a **Milestone Project** designed to solidify your understanding before moving on.

## Phase 1: Core Language, Networking & Resilient APIs

**Covers:** Stages 1, 2, and 3 | **Estimated Duration:** 6–8 weeks

### Focus Areas

1. **Language & Concurrency:** Pick one strongly typed backend language (Go, Java, C#, or Rust). Master thread pools/goroutines, mutexes, channels, and memory allocation.
2. **Under the Hood of the Web:** Trace a request from DNS lookup $\rightarrow$ TCP 3-way handshake $\rightarrow$ TLS negotiation $\rightarrow$ HTTP/2 framing. Compare REST vs. gRPC.
3. **Production-Grade APIs:** Implement JWT/OAuth2 auth, cursor pagination, Redis-backed rate limiting, and idempotency keys.

### Milestone Project 1: High-Throughput URL Shortener

- [ ] Build a URL shortener in your chosen language using both REST and gRPC endpoints.
- [ ] Add token-bucket rate limiting per IP/API key.
- [ ] Implement idempotent link creation so duplicate requests don't create duplicate records.
- [ ] Benchmark concurrency and inspect memory allocations under load (e.g., using `wrk` or `k6`).

## Phase 2: Database Mastery & Caching Layers

**Covers:** Stages 4, 5, and 6 | **Estimated Duration:** 6–8 weeks

### Focus Areas

1. **Storage Engines & Query Tuning:** Understand B-trees vs. LSM trees, isolation levels (and phenomena like phantom reads or write skew), and reading `EXPLAIN ANALYZE` plans.
2. **Scaling Data:** Practice normalization vs. denormalization trade-offs, table partitioning, read replicas, and sharding strategies.
3. **Caching Patterns:** Implement cache-aside and write-through with Redis, and solve cache stampede and invalidation edge cases.

### Milestone Project 2: High-Read Analytics & Leaderboard Engine

- [ ] Set up PostgreSQL with 10M+ synthetic rows and optimize slow queries using composite/covering indexes.
- [ ] Configure a primary-replica database setup and route read vs. write traffic appropriately.
- [ ] Add a Redis cache-aside layer with TTL jitter and explicit invalidation on writes.

## Phase 3: Asynchronous Processing & Event-Driven Systems

**Covers:** Stages 7 and 8 | **Estimated Duration:** 5–6 weeks

### Focus Areas

1. **Message Brokers:** Learn Kafka (partitions, consumer groups, offsets) vs. RabbitMQ (exchanges, routing keys).
2. **Failure Handling:** Build background worker pools with exponential backoff retries and Dead-Letter Queues (DLQs).
3. **System Architecture:** Practice load balancing, horizontal stateless scaling, and CQRS.

### Milestone Project 3: Multi-Channel Notification Platform

- [ ] Build an ingestion API that accepts notification requests (Email, SMS, Push) and publishes them to Kafka or RabbitMQ.
- [ ] Create independent consumer workers for each channel with rate-limit awareness.
- [ ] Route failed deliveries to a Dead-Letter Queue with a replay mechanism.

## Phase 4: Distributed Systems & Microservices Patterns

**Covers:** Stage 9 | **Estimated Duration:** 4–6 weeks

### Focus Areas

1. **Service Decomposition:** Define clean bounded contexts and put an API Gateway in front of internal services.
2. **Data Consistency Without 2PC:** Implement the **Transactional Outbox Pattern** (to guarantee dual-writes to DB + broker) and the **Saga Pattern** for multi-step workflows.

### Milestone Project 4: Fault-Tolerant Payment Processing System

- [ ] Split into `Order Service`, `Wallet/Ledger Service`, and `Payment Gateway Worker`.
- [ ] Use double-entry bookkeeping principles with strict database transactions and idempotency keys.
- [ ] Implement the Outbox pattern to reliably publish payment events and a Saga to handle refunds/rollbacks on failure.

## Phase 5: Cloud, Deployment & Production Observability

**Covers:** Stages 10, 11, and 12 | **Estimated Duration:** 6–8 weeks

### Focus Areas

1. **Containers & IaC:** Containerize services with multi-stage Dockerfiles, orchestrate with Kubernetes, and provision cloud infrastructure via Terraform.
2. **Observability & Reliability:** Instrument code with OpenTelemetry (logs, metrics, distributed traces), visualize in Prometheus/Grafana, and define SLIs/SLOs.
3. **Chaos & Profiling:** Inject network latency or kill pods to verify graceful degradation.

### Milestone Project 5: Distributed Job Scheduler OR Real-Time Messaging System

- [ ] Choose one capstone project from Stage 12:
    
    - **Option A (Distributed Job Scheduler):** Cron/one-off job execution across worker nodes with lease locking, heartbeats, and retries.
    - **Option B (Real-Time Messaging System):** WebSocket gateway cluster backed by Redis Pub/Sub and persistent message storage.
- [ ] Deploy the entire system using Docker/Kubernetes and Terraform.
- [ ] Set up distributed tracing across all hops and run a load + chaos test to verify your SLOs.

## Weekly Study Rhythm Template

- **Monday – Wednesday (4 hrs):** Deep reading (docs, _DDIA_, OSTEP, CMU 15-445) + taking atomic Obsidian notes.
- **Thursday – Friday (3 hrs):** Isolated coding drills (e.g., implementing a B-tree, rate limiter, or TCP server from scratch).
- **Weekend (4 hrs):** Building and load-testing the current Phase Milestone Project.
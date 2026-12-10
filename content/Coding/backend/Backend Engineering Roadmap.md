author: Nitin.nn (@NitinthisSide_)
tags: #roadmap 

- roadmap
- backend-engineering
- system-design
- software-architecture status: active

# Backend Engineering Roadmap Beyond CRUD

> [!quote] Core Philosophy "If you learn Backend Engineering beyond CRUD APIs, you become significantly harder to replace. Most developers learn frameworks. Great backend engineers understand databases, networks, concurrency, and failure."

See also: [[Phased Backend Study Plan]]

## Stage 1: Programming Foundations

- [ ] Choose a primary systems/backend language: **C#, Java, Go, or Rust**
- [ ] Data structures and algorithms
- [ ] Memory management (stack vs. heap, garbage collection, ownership)
- [ ] Concurrency (threads, goroutines/async, locks, race conditions)
- [ ] Design patterns

**Resources:**

- [Teach Yourself Computer Science](https://teachyourselfcs.com "null")
- [Refactoring Guru — Design Patterns](https://refactoring.guru/design-patterns "null")
- [Operating Systems: Three Easy Pieces (OSTEP)](https://pages.cs.wisc.edu/~remzi/OSTEP/ "null")

## Stage 2: Networking & Protocols

- [ ] TCP/IP
- [ ] HTTP internals (HTTP/1.1, HTTP/2, HTTP/3, headers, keep-alive)
- [ ] TLS (handshakes, certificates, encryption)
- [ ] DNS (resolution, records, caching)
- [ ] REST, GraphQL, and gRPC

**Resources:**

- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/ "null")
- [MDN Web Docs — HTTP & Web Protocols](https://developer.mozilla.org/en-US/docs/Web "null")
- [gRPC Official Documentation](https://grpc.io/docs/ "null")

## Stage 3: API Engineering

- [ ] API versioning
- [ ] Authentication and authorization (OAuth2, OIDC, JWT, RBAC)
- [ ] Rate limiting (token bucket, leaky bucket, sliding window)
- [ ] Pagination (cursor-based vs. offset-based)
- [ ] Idempotency

**Resources:**

- [roadmap.sh — API Design](https://roadmap.sh/api-design "null")
- [Google API Improvement Proposals (AIP)](https://google.aip.dev "null")
- [OWASP API Security Project](https://owasp.org/www-project-api-security/ "null")

## Stage 4: Database Internals

- [ ] Indexing (composite, covering, partial indexes)
- [ ] B-trees and LSM trees
- [ ] Transactions (ACID properties)
- [ ] Isolation levels (Read Uncommitted, Read Committed, Repeatable Read, Serializable)
- [ ] Query execution plans (`EXPLAIN ANALYZE`)

**Resources:**

- [CMU 15-445: Database Systems](https://15445.courses.cs.cmu.edu "null")
- [PostgreSQL Official Documentation](https://www.postgresql.org/docs/ "null")
- [Use The Index, Luke](https://use-the-index-luke.com "null")

## Stage 5: Advanced Data Modeling

- [ ] Normalization
- [ ] Denormalization
- [ ] Partitioning
- [ ] Sharding
- [ ] Read replicas

**Resources:**

- [PostgreSQL Official Documentation](https://www.postgresql.org/docs/ "null")
- [MongoDB Manual](https://www.mongodb.com/docs/manual/ "null")
- Book: _Designing Data-Intensive Applications_ by Martin Kleppmann

## Stage 6: Caching Systems

- [ ] Redis
- [ ] Cache-aside pattern
- [ ] Write-through pattern
- [ ] Cache invalidation strategies
- [ ] Distributed caching

**Resources:**

- [Redis Official Documentation](https://redis.io/docs/ "null")
- [Microsoft Azure Architecture Center — Caching](https://learn.microsoft.com/en-us/azure/architecture/ "null")

## Stage 7: Messaging & Async Processing

- [ ] Kafka
- [ ] RabbitMQ
- [ ] Azure Service Bus
- [ ] Background workers
- [ ] Dead-letter queues (DLQ)

**Resources:**

- [Apache Kafka Documentation](https://kafka.apache.org/documentation/ "null")
- [RabbitMQ Tutorials](https://www.rabbitmq.com/tutorials "null")
- [Confluent Developer](https://developer.confluent.io "null")

## Stage 8: System Design

- [ ] Horizontal scaling
- [ ] Load balancing (L4 vs. L7, algorithms)
- [ ] Service discovery
- [ ] CQRS (Command Query Responsibility Segregation)
- [ ] Event-driven architecture

**Resources:**

- [The System Design Primer](https://github.com/donnemartin/system-design-primer "null")
- [Amazon Builders' Library](https://aws.amazon.com/builders-library/ "null")
- [MIT 6.824: Distributed Systems](https://pdos.csail.mit.edu/6.824/ "null")

## Stage 9: Microservices

- [ ] Service boundaries (Domain-Driven Design)
- [ ] Saga pattern (orchestration vs. choreography)
- [ ] Outbox pattern
- [ ] Distributed transactions (2PC, eventual consistency)
- [ ] API gateways

**Resources:**

- [Microservices.io Patterns](https://microservices.io/patterns/ "null")
- [Microsoft Azure Architecture — Microservices](https://learn.microsoft.com/en-us/azure/architecture/ "null")
- [Martin Fowler — Microservices](https://martinfowler.com/microservices/ "null")

## Stage 10: Cloud & Infrastructure

- [ ] Docker
- [ ] Kubernetes
- [ ] Terraform
- [ ] CI/CD pipelines
- [ ] AWS, Azure, or GCP

**Resources:**

- [Docker Documentation](https://docs.docker.com "null")
- [Kubernetes Documentation](https://kubernetes.io/docs/ "null")
- [Terraform Documentation](https://developer.hashicorp.com/terraform "null")
- [roadmap.sh — DevOps](https://roadmap.sh/devops "null")

## Stage 11: Production Engineering

- [ ] Observability (logs, metrics, traces)
- [ ] Distributed tracing
- [ ] Chaos testing
- [ ] SLOs and SLIs
- [ ] Performance profiling

**Resources:**

- [Google SRE Books](https://sre.google/books/ "null")
- [OpenTelemetry Documentation](https://opentelemetry.io/docs/ "null")
- [Brendan Gregg's Performance Blog](https://www.brendangregg.com "null")
- [Prometheus Documentation](https://prometheus.io/docs/ "null")

## Stage 12: Build Real Systems

- [ ] URL shortener
- [ ] Payment processing system
- [ ] Notification platform
- [ ] Distributed job scheduler
- [ ] Real-time messaging system

**Resources:**

- [Coding Challenges](https://codingchallenges.fyi "null")
- [CodeCrafters — Build Your Own X](https://github.com/codecrafters-io/build-your-own-x "null")
- [The System Design Primer](https://github.com/donnemartin/system-design-primer "null")
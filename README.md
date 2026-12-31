# System Design: My Learning Journey

Learning system design from zero, one topic at a time.

**Started:** January 2027

## How I mark progress

A topic is done only when I can do all four without notes:

1. Explain it in 60 seconds
2. Draw the diagram
3. Say when NOT to use it
4. Answer "what if this part fails?"

## Phase 1: Foundations (weeks 1-2)

- [ ] How a web request travels: DNS, TCP, TLS, HTTP
- [ ] Functional and non-functional requirements
- [ ] Latency, throughput and availability
- [ ] Capacity estimation: requests per second, storage, bandwidth
- [ ] gRPC and WebSockets

## Phase 2: Building blocks (weeks 3-4)

- [ ] Vertical and horizontal scaling, stateless services
- [ ] Load balancing (L4 and L7) and autoscaling
- [ ] Caching and CDN
- [ ] API design, API gateway and rate limiting
- [ ] Queues, streams, retries, idempotency, dead-letter queues
- [ ] **Design:** URL shortener
- [ ] **Design:** Rate limiter

## Phase 3: Data (weeks 5-7)

- [ ] SQL and NoSQL, indexing
- [ ] Replication
- [ ] Partitioning, sharding, consistent hashing
- [ ] CAP theorem and consistency models
- [ ] Consensus (Raft)
- [ ] Transactions, sagas, change data capture
- [ ] **Design:** Notification system

## Phase 4: Reliability (weeks 8-11)

- [ ] SLIs, SLOs and error budgets
- [ ] Metrics, logs, traces and alert design
- [ ] Timeouts, backoff with jitter, circuit breakers, load shedding
- [ ] Cascading failures, thundering herd, hot partitions
- [ ] Multi-AZ, multi-region, RTO and RPO
- [ ] Canary, blue-green, zero-downtime database migrations
- [ ] Incident response, postmortems, chaos testing
- [ ] **Design:** Metrics and alerting platform
- [ ] **Design:** Log pipeline
- [ ] **Design:** Multi-region failover for a web app

## Phase 5: Platform and security (weeks 12-13)

- [ ] Kubernetes: scheduling, networking, autoscaling, upgrades
- [ ] GitOps, multi-tenancy, service mesh
- [ ] IAM, OAuth/OIDC, secrets, encryption, zero trust
- [ ] Cost design
- [ ] **Design:** CI/CD platform

## Phase 6: AI systems (weeks 14-16)

- [ ] RAG and vector search
- [ ] Agents, tools and MCP
- [ ] Model serving, GPU scheduling, batching, streaming
- [ ] Evals, guardrails, prompt injection
- [ ] Token cost and model fallback
- [ ] **Design:** RAG assistant for an enterprise customer
- [ ] Mock interviews

## Customer and architecture skills (practise in every design)

- [ ] Turning an unclear problem into a clear scope
- [ ] Integrating with old systems, SSO and private networks
- [ ] Writing a design document and defending trade-offs
- [ ] Migration planning, build or buy

## Learning log

| Date | Topic | What I got wrong | What I understand now | Post or video |
|---|---|---|---|---|
| | | | | |

---

## Template: topic page

Copy into `topics/<topic-name>.md`

```markdown
# Topic name

## What problem does it solve?
## How it works (diagram)
## Trade-offs: when NOT to use it
## What happens if it fails?
## AWS services that do this
## What I got wrong
## Explain it in 60 seconds
```

## Template: design page

Copy into `designs/<design-name>.md`

```markdown
# Design: name

## 1. Questions I asked, and assumptions
## 2. Requirements (functional and non-functional)
## 3. Rough numbers
## 4. High-level diagram
## 5. Deep dive on one or two parts
## 6. Failures, monitoring and scaling
## 7. Trade-offs, and what I would change
```

# 3-Year Systems Engineering Roadmap (Personalized)

> Calibrated on **2026-12-20** from [assessments/day-0-baseline.md](assessments/day-0-baseline.md).  
> Visual-first, zero coding, slow churn. Anchored to GCP, Cloud Run/GKE, local LLMs, and real-world traffic spikes.

## Year 1 — How a Single Machine & Request Actually Work
*Goal: Turn "black boxes" (memory, CPU, disk, network) into crystal-clear visual mental models.*

- [x] **Day 0:** Baseline assessment & learning profile
- [ ] **01 — Memory, Latency & Why Speed ≠ Size** *(In progress)*
  - CPU cache vs RAM vs VRAM vs SSD vs Network (visual scale)
  - Why Apple Silicon swap destroys speed even when you have 1 TB of disk
  - Why local LLM token speed is usually **memory-bandwidth bound**
- [ ] **02 — The Hidden Hops of a Request**
  - DNS, TCP handshake, TLS handshake, HTTP keep-alive, and speed-of-light latency (East vs West Coast)
- [ ] **03 — Queues vs Orchestrators (Fixing the Pub/Sub Mental Model)**
  - Pub/Sub as a shock absorber vs Workflows/Airflow as a conductor
  - Producer/consumer decoupling & handling bursty spikes
- [ ] **04 — Inside a Container / Pod**
  - Processes, threads, file descriptors, memory leaks, and *why* "restart the pod" works (and what it hides)
- [ ] **05 — Disk & Storage Under the Hood**
  - Sequential vs random I/O, SSD vs HDD, why databases obsess over disk layout

## Year 2 — Making Systems Fast & Reliable Under Load
*Goal: Move from "scale up the cluster" to pinpointing exact bottlenecks and absorbing spikes.*

- [ ] **06 — Why Autoscaling Loses to Instant Spikes (The Bot-Drop Problem)**
  - Cold starts, autoscaling lag, rate limiting, load shedding, and backpressure
- [ ] **07 — Finding the Real Bottleneck (1s → 8s)**
  - p50 vs p95 vs p99 tail latency, Little's Law, connection pools, and retry storms
- [ ] **08 — Databases by Access Pattern**
  - Relational (Postgres/Spanner) vs Key-Value (Redis) vs Document vs Columnar (BigQuery) vs Vector DBs
  - Indexes visually (why scanning beats searching? never — B-trees vs full scans)
- [ ] **09 — Caching Beyond "Same Question, Same Answer"**
  - Browser, CDN, API, Redis, DB buffer pool — plus invalidation & thundering herds
- [ ] **10 — Multi-Region Failover & Reliability**
  - Active-active vs active-passive, blast radius, DNS failover, and consistency trade-offs

## Year 3 — Distributed Systems & AI Systems Engineering
*Goal: Think like a Staff Systems Architect for both cloud platforms and AI workloads.*

- [ ] **11 — Distributed Systems Truths**
  - Partial failures, idempotency, clocks, replication, sharding, and CAP/PACELC
- [ ] **12 — GPU & LLM Inference Physics**
  - Prefill vs decode, VRAM sizing, KV cache, batching, quantization, and roofline intuition
- [ ] **13 — Multi-Agent System Performance**
  - Serial vs parallel tool calls, prompt caching, streaming UX, and cost-per-task engineering
- [ ] **14 — Capacity Planning & Architecture Trade-offs**
  - Back-of-the-envelope math, cost vs latency vs reliability triangles

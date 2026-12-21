# 3-Year Systems Engineering Roadmap (Draft)

> This is a **living draft**. After the Day 0 baseline questions in [assessments/day-0-baseline.md](assessments/day-0-baseline.md), we will tailor the depth, order, and visual topics to match what you already know.

## Year 1 — How a Single Machine Actually Works
*Goal: Build sharp intuition for what happens inside one server, container, or GPU box.*

- CPU, cores, threads, and why context switching costs time
- Memory hierarchy (registers → L1/L2/L3 cache → RAM → SSD → network) & latency numbers every engineer should know
- Storage, disk I/O, sequential vs random reads/writes, and why databases care
- OS basics: processes, syscalls, virtual memory, file descriptors, and bottlenecks
- Networking on the wire: TCP vs UDP, TLS handshakes, HTTP/2 & HTTP/3, keep-alive, connection pooling

## Year 2 — Making Systems Fast & Reliable at Scale
*Goal: Move from "it works" to "it's fast, cheap, and doesn't fall over."*

- Queues, backpressure, load shedding, rate limiting, and retry storms
- Caching strategies (CDN, in-memory, DB buffer pool), cache invalidation, and thundering herds
- Databases under the hood: indexes (B-trees vs LSM trees), read/write amplification, replication, sharding, transactions
- Load balancing, autoscaling, tail latency (p50 vs p95 vs p99), and Little's Law
- Observability & profiling: finding the *real* bottleneck instead of guessing

## Year 3 — Distributed Systems & AI Systems Engineering
*Goal: Understand complex multi-node architectures and modern AI/inference performance.*

- Consensus, consistency vs availability (CAP / PACELC), clocks, and partial failures
- Event-driven architectures, logs (Kafka/Pub/Sub), idempotency, and exactly-once illusions
- GPU & AI inference systems: VRAM, memory bandwidth vs compute (roofline model), KV cache, batching, quantization, speculative decoding
- Multi-agent system performance: orchestration latency, tool-call bottlenecks, context-window economics, caching prompts
- Capacity planning, cost-per-request optimization, and architecture trade-off reviews

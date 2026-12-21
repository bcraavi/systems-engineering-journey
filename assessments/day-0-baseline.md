# Day 0 — Baseline Systems Engineering Assessment

**Date:** 2026-12-20  
**Status:** Completed — Profile calibrated

## Starting Profile
- **Role / Background:** Business → DevOps / SRE → Forward Deployed Engineer
- **Learning Style:** Visual-first (diagrams, mental models, real-world analogies). **No coding.**
- **Target Pace:** Slow churn over ~3 years.

## Strengths (What You Already Intuitively Know)
1. **Cloud & Network Macro-Flow:** Solid big-picture view of request travel (packets → router → fiber → public internet → nearest GCP edge → region), load balancers, Secret Manager, API gateways (Apigee), and private cloud backbone vs public internet.
2. **AI / Agent Architecture:** Understands edge-vs-backend pipelines (local transcription + cloud refinement), multi-step agent behavior, and agent-specific failure modes like looping.
3. **Autoscaling & Capacity Awareness:** Knows cold starts, pre-allocated (warm) capacity, max scaling thresholds, and real-world bot traffic spikes (e.g., high-demand product drops).
4. **Hardware Awareness (Local LLMs):** Correctly distinguishes discrete GPU VRAM (Linux/Windows) from unified memory (Apple Silicon) and knows storage capacity isn't the bottleneck for model size.
5. **High-Level Data Roles:** Understands *why* caches exist (avoid recomputing repeated answers) and *why* object storage (GCS) exists (large blobs, cross-cloud transfers).
6. **Production Resilience Instincts:** Familiar with multi-region failover (East/Central → West latency trade-off), microservices, log inspection, pod restarts, and WAF/IP blocking.

## High-Leverage Gaps (Where We'll Focus First)
| Area | Current Mental Model | Next Unlock |
| --- | --- | --- |
| **Memory & Speed vs Size** | "Not sure about memory; disk is huge so it's fine" | Latency hierarchy (CPU cache → RAM/VRAM → SSD → Network) & **memory bandwidth** (why LLMs are limited by how fast bytes move, not disk size) |
| **Queues vs Orchestrators** | Views Pub/Sub as a rule-based orchestrator | **Decoupling & shock absorbers**: Pub/Sub/queues vs workflow orchestrators (and how they absorb Pokemon-drop-style spikes) |
| **Hidden Request Hops** | Packets → router → GCP | DNS, TCP/TLS handshakes, connection pooling, and speed-of-light latency across regions |
| **Inside a Bottleneck** | Check CPU/RAM, scale cluster, restart pod | Queuing delay, thread/worker pools, downstream timeouts, **autoscaling lag**, tail latency (p99), and *why* pod restarts temporarily fix bugs |
| **Databases by Design** | Knows they have pros/cons, fuzzy on details | Choosing SQL, NoSQL, Key-Value, Columnar, and Vector DBs based on **access patterns** |

## Calibration Decision
- **Start here:** **Year 1, Topic 1 — Memory, Latency, and Why Speed ≠ Size** (anchored directly to local LLMs on Mac/GPU and cloud containers).
- **Next up after that:** **Queues vs Orchestrators** (fixing the Pub/Sub mental model using the bot-drop spike scenario).

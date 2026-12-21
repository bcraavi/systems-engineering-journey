# Lesson 01b — Active Parameters, Spillover & Memory Bandwidth

> **Follow-up from Day 0 discussion:** Locking in two subtle AI-systems concepts before moving on to Lesson 02.

![Spillover & Memory Bandwidth](../images/01b-gpu-spillover-and-bandwidth.jpg)

## 1. Whole Model vs "Active Parameters"
Even in a **Mixture-of-Experts (MoE)** model where only a small slice of parameters are *active* for each word:
- **You still have to keep the *entire* model (all 18 GB) in memory**, because different words wake up different experts. You can't predict which tool you'll need next, so the **whole toolbox must sit on the workbench**.
- **Active parameters** decide how much work/data is *used per token* (faster generation).
- **Total parameters** decide how much *memory you need to fit the model*.

### What happens on Machine A (12 GB GPU) vs Machine B (48 GB Unified)?
- **Machine B (48 GB Unified):** All 18 GB fits with 30 GB to spare. CPU and GPU share the same fast pool — no bridge, no spillover, smooth tokens.
- **Machine A (12 GB GPU):** 12 GB fits on the fast GPU workbench, and the leftover **6 GB spills over** to System RAM (CPU side) over the slower **PCIe bridge** — or worse, to SSD swap. Every single token now hits a traffic jam crossing that bridge.

## 2. What Memory Bandwidth (GB/s) Really Is
Think of **memory bandwidth** as the **width of the highway** between memory (where weights sit) and the compute chip (where math happens):
- **Latency** = how long a single car takes to cross the road.
- **Bandwidth (GB/s)** = how many **lanes wide** the road is (how many GB can flood into the chip every second).

When Apple upgrades across M-series generations (or when you buy a higher-end GPU), they make that internal highway **wider** — so billions of model weights can pour through per second. That has nothing to do with SSD size.

## Check Yourself
Whenever you evaluate a machine for local LLMs, ask **three separate questions**:
1. **Disk (GB/TB):** Can I *save* the file?
2. **RAM / VRAM (GB):** Can the *whole model* fit without spilling over a slow bridge?
3. **Memory Bandwidth (GB/s):** How *wide is the highway* — how fast will tokens stream out?

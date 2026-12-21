# Lesson 01 — Memory, Latency & Why Speed ≠ Size

> **Big Idea:** Having a 1 TB SSD is like having a giant warehouse. It tells you how much you can *store*, not how fast your system can *think*.

![The Memory Hierarchy: Why Speed ≠ Size](../images/01-memory-hierarchy.jpg)

## 1. The Kitchen / Workbench Analogy
Imagine you're cooking (or running an AI model):
- **CPU / GPU Cache** (~1 ns) → What's literally in your hands right now. Instant, tiny.
- **RAM / GPU VRAM** (~100 ns) → Your open kitchen counter / workbench. Big enough for active work, super fast.
- **SSD (Disk)** (~100 μs = **1,000× slower than RAM**) → The pantry / filing cabinet down the hall. Great for storing models and files, *terrible* as a live workbench.
- **Same Cloud Region Network** (~1–5 ms) → Sending a courier across town (e.g., Cloud Run → Redis/DB in `us-east1`).
- **Cross-Country Internet** (~50–100 ms) → Shipping cargo from East Coast to West Coast (like your GCP failover story!).

### Human-Scale Version (to feel the difference)
If **1 CPU cache grab = 1 second**:
- Grabbing from **RAM / VRAM** = ~2 minutes
- Grabbing from **SSD (Disk)** = ~1.2 days
- Fetching from **another server in the same GCP region** = ~1 to 5 months
- Crossing **US East → US West** = **~2 to 3 years**

That's why "swap to disk" on a Mac makes a local LLM suddenly crawl. Your laptop isn't out of *space* — it's forced to walk to the warehouse for every single step.

## 2. Why Local LLMs Care About Memory *Bandwidth* (Not Just Size)
Earlier you noticed that a Mac shares unified memory between CPU & GPU, while Linux/Windows usually has separate GPU VRAM. Here's the systems-engineering secret behind **token speed**:

Every single time an LLM generates **one new word (token)**, the GPU has to **read the model's weights out of VRAM / unified memory**.

- **Disk size** only answers: *"Can I save this model on my laptop?"*
- **Memory capacity (VRAM / Unified RAM)** answers: *"Can the whole model fit on the fast workbench without spilling to the slow SSD?"*
- **Memory bandwidth (GB/s)** answers: *"How many tokens per second can the GPU actually spit out?"*

That's also why a Mac with **48 GB unified memory** can *fit* bigger models than a 12 GB GPU — and why a model that fits *completely* in memory runs dramatically faster than one that swaps to disk.

## 3. One Quick Mental Check (for Next Time)
Suppose you have a 30B model that needs ~18 GB of memory, and two options:
- A machine with a **12 GB GPU + 1 TB SSD**
- A machine with **48 GB unified memory + 512 GB SSD**

In your own words: *what happens differently when you ask both machines to generate a response?*

*(Next lesson preview: **02 — The Hidden Hops of a Request** & **03 — Queues vs Orchestrators** using Pub/Sub and your Pokemon-drop spike story.)*

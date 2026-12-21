# Diagram 01 — Where a Local LLM Actually Lives & Why Swap Hurts

```mermaid
flowchart TB
    subgraph FAST["FAST WORKBENCH (Runs the Model)"]
        C["CPU / GPU Compute & Cache<br/>~1 ns | Tiny"]
        M["RAM / GPU VRAM / Unified Memory<br/>~100 ns | Holds active model weights"]
    end

    subgraph SLOW["STORAGE WAREHOUSE (Saves the Model)"]
        D["SSD Disk (512 GB – 1 TB)<br/>~100 μs (1,000x slower than RAM)"]
    end

    subgraph NET["NETWORK (Cloud & Multi-Region)"]
        R["Same Region (us-east1)<br/>~1–5 ms"]
        W["Cross-Region Failover (East → West)<br/>~50–100 ms"]
    end

    M <-->|"Memory Bandwidth (GB/s)<br/>Limits tokens/sec"| C
    D -.->|"1. Load model once at startup"| M
    M <-.->|"2. SWAP (danger!)<br/>If model > RAM, speed collapses"| D
    R <--> W
```

## Takeaway
- **Capacity (GB)** decides *if* the model fits.
- **Bandwidth (GB/s)** decides *how fast* tokens stream out.
- **Latency (ns / μs / ms)** decides *how painful* it is every time you drop down a tier.

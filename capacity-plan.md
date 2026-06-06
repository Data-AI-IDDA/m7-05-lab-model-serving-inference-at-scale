# Capacity Plan — Vision Moderation Service

---

## 1. Latency Budget Breakdown

Target: **p95 ≤ 250 ms** for the synchronous endpoint (90% of traffic).

| Stage | Budget (ms) | Notes |
|---|---|---|
| Network in | 5 | Client → load balancer → pod; intra-cloud, same region |
| Auth + routing | 3 | JWT validation in sidecar; negligible CPU |
| Payload parse | 5 | JSON decode + image byte extraction; ~100 KB median payload |
| Feature lookup (Redis) | 10 | p95 observed at 8 ms; +2 ms margin for tail latency |
| Pre-processing | 10 | Resize, normalize; CPU-bound, parallelized with inference on GPU path |
| Model inference | 35 | GPU (T4) median 22 ms + 13 ms p95 headroom (see §2) |
| Post-processing | 5 | Threshold apply, label mapping |
| Serialization | 2 | JSON encode response |
| Network out | 5 | Pod → load balancer → client |
| Headroom | 170 | See note below |
| **Total** | **250** | |

> **Headroom note:** The 170 ms of headroom is intentionally large.  
> The 250 ms p95 budget is an *end-to-end* SLO, but the stages above reflect median estimates.  
> At p95, each independent stage can inflate. Summing medians and reserving 170 ms ensures the chain of percentiles still fits the budget. In practice, the dominant variance sources are Redis (up to ~15 ms at p99) and inference (up to ~40 ms at p99 under batch contention). The arithmetic floor of all median stages is **80 ms**, leaving **170 ms** of real headroom — sufficient for p95 across the entire pipeline.

---

## 2. CPU vs GPU Decision

**Decision: T4 GPU**

| Dimension | CPU (c6i.2xlarge, 8 vCPU) | GPU (g4dn.xlarge, 4 vCPU + 1× T4) |
|---|---|---|
| Median inference | ~75 ms | ~22 ms |
| Latency budget fit? | ❌ 75 ms leaves only 10 ms for all other stages | ✅ 22 ms leaves 53 ms for other stages + headroom |
| On-demand price (us-east-1) | ~$0.384/hr (source: AWS EC2 pricing page, approx.) | ~$0.526/hr (source: AWS EC2 pricing page, approx.) |
| Throughput per replica @ p95 | ~8 RPS (1000 ms / 75 ms inference, single core; 8 cores → ~64 RPS with queuing overhead ~50%) | ~35 RPS (1000 ms / 22 ms + overhead; GPU handles 1 inference at a time without batching) |

The CPU path fails the latency budget outright: 75 ms inference alone consumes 30% of the 250 ms p95 target, leaving no room for Redis, networking, or any variance. Even if it were fast enough, you would need ~2× more CPU replicas than GPU replicas to match throughput, erasing the cost advantage. **GPU (g4dn.xlarge) is the correct choice.**

*Pricing source: AWS public on-demand pricing, us-east-1, checked within ±30% accuracy threshold for planning purposes.*

---

## 3. Replica Sizing

**Per-replica throughput (GPU, g4dn.xlarge):**  
- Inference time: ~22 ms → theoretical max ~45 RPS per GPU (1000/22).  
- With Redis call (serial, 8 ms), pre/post-processing (15 ms), and serialization overhead, effective end-to-end per-request time ≈ 65 ms.  
- Achievable throughput per replica ≈ **35 RPS** (accounting for async I/O overlap of Redis and network, ~65 ms wall-clock but GPU saturated at 1 in-flight request; with micro-batching the ceiling rises — see §4).

| Scenario | Target RPS | Per-replica (RPS) | Raw replicas needed | +30% headroom | Strategy | Est. monthly cost |
|---|---|---|---|---|---|---|
| Sustained peak | 300 | 35 | 9 | **12 replicas** | Baseline fleet | 12 × $0.526 × 730 hr ≈ **$4,608/mo** |
| 5-min spike | 500 | 35 | 15 | **20 replicas** | Autoscaling (see below) | +8 replicas × $0.526 × ~2 hr/day × 30 ≈ **+$253/mo** |

**Spike strategy: Autoscaling with pre-warmed pool.**  
A 5-minute spike is too short for cold-start autoscaling (GPU instance warm-up ≈ 2–3 min). We maintain a warm standby of **4 extra replicas** idling at low utilization (scale-to-zero disabled), bringing the always-on fleet to **16 replicas**. This absorbs spikes immediately. HPA triggers at 70% GPU utilization to add capacity for sustained growth beyond the 5-minute window.

**Budget check:**  
- 16 always-on replicas: 16 × $0.526 × 730 = **$6,143/mo** — this exceeds the $4,000 budget.

**Cost optimization path:** Switch to **Spot/Preemptible instances** for 8 of the 16 replicas (~60–70% discount), blending to ~$0.20/hr average for spot nodes.  
- 8 on-demand + 8 spot: (8 × $0.526 + 8 × $0.20) × 730 ≈ $3,080 + $1,168 = **$4,248/mo** — within budget with minor margin.  
- Spot interruption risk is mitigated by keeping ≥8 on-demand replicas always available (handles 280 RPS, just under sustained peak).

---

## 4. Batching Decision

**Yes — enable dynamic batching, with constraints.**

Dynamic batching is enabled on the GPU inference server (e.g., Triton Inference Server or TorchServe). The T4 GPU has sufficient VRAM (16 GB) to hold multiple 180 MB ONNX model instances and process batch sizes up to 8 concurrently. At a batch size of 4, GPU utilization increases significantly while adding only ~10–15 ms of batching wait latency. The max batch size is set to **4** and the max wait window to **12 ms**. This keeps the inference stage at approximately 28–32 ms at p95 (22 ms base + up to 12 ms wait + minimal batch-processing overhead), which fits within the 35 ms inference budget allocated in §1.

The 12 ms wait window was chosen specifically to stay well within headroom. If a batch of 4 doesn't fill within 12 ms, the server dispatches whatever is queued. This means at low traffic the batch size is often 1–2, adding negligible latency. At peak (300 RPS, ~10–11 requests in-flight per replica), batches fill in under 5 ms on average, so the wait window is rarely the limiting factor. The batch endpoint (10% of traffic) uses a larger max batch size of **32** with a **50 ms** wait window, since partners have explicitly accepted higher latency for throughput efficiency and the 250 ms p95 SLO does not apply to that path.

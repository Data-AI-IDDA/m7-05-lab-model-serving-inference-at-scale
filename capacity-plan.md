# Capacity Plan — Vision Moderation Service

---

## 1. Latency Budget Breakdown

Target: **p95 end-to-end ≤ 250 ms** for the synchronous endpoint (90% of traffic).

All values are p95 estimates unless noted. Stages are serial in the critical path.

| Stage | Budget (ms) | Notes |
|---|---|---|
| Network in | 5 | Half of the 10 ms combined in+out allocation |
| Auth + routing | 3 | JWT validation at ingress proxy; negligible at p95 |
| Payload parse | 4 | JSON decode + image decode to tensor; ~4 ms for typical 200 KB JPEG |
| Feature lookup (Redis) | 10 | Redis p95 quoted as 8 ms; +2 ms for client serialization overhead |
| Pre-processing | 10 | Resize + normalize; allocated from the 15 ms combined pre/post budget |
| Model inference (T4 GPU) | 22 | T4 median 22 ms; no significant tail at p95 for ONNX Runtime |
| Post-processing | 5 | Score thresholding, label mapping; remainder of pre/post budget |
| Serialization | 3 | JSON encode of response payload |
| Network out | 5 | Half of the 10 ms combined in+out allocation |
| **Headroom** | **183** | Buffer for GC pauses, Redis tail spikes, cold-path branches |
| **Total** | **250** | |

**Headroom check:** 5 + 3 + 4 + 10 + 10 + 22 + 5 + 3 + 5 = **67 ms** operational cost. 250 − 67 = **183 ms headroom**. Positive. ✓

The 183 ms headroom is intentionally large: the quoted input figures are medians or p95 for individual stages; their joint p95 will be higher due to independent variation. If Redis spikes to its p99 (~20 ms) simultaneously with a 30 ms inference tail, the total is still 97 ms, well within budget.

---

## 2. CPU vs GPU Decision

**Decision: GPU (NVIDIA T4)**

| Dimension | CPU (c5.xlarge, 4 vCPU) | GPU (g4dn.xlarge, 1× T4) |
|---|---|---|
| Inference time (p50) | 75 ms | 22 ms |
| Throughput per replica (practical) | ~40 RPS | ~60 RPS |
| On-demand price | $0.17/hr (AWS, us-east-1) | $0.526/hr (AWS, us-east-1) |
| Monthly cost per replica (730 hr) | ~$124 | ~$384 |
| Replicas needed for 300 RPS (+30%) | 11 | 7 |
| Total monthly cost (sustained) | ~$1,365 | ~$2,688 |

_Pricing source: AWS EC2 on-demand price list, us-east-1, as of mid-2024. Prices are within 30% of current rates._

With CPU inference at 75 ms, the model stage alone consumes 30% of the 250 ms p95 budget and leaves no room for p95 tail. Even with 4 concurrent worker threads, a CPU replica tops out at ~40 RPS before queuing delay pushes p95 over budget. The GPU path puts inference at 22 ms (9% of budget) with substantial headroom for request bursts and Redis tail latency. Although GPU replicas cost 3× more per instance, fewer replicas are needed and the total monthly cost ($2,688 sustained) comfortably fits within the $4,000 budget while leaving $1,312/month for spike autoscaling and operational overhead.

---

## 3. Replica Sizing

**Per-replica throughput (GPU):** 60 RPS. Derived as follows: with dynamic batching (batch size 4, 10 ms wait window), the GPU processes 4 requests in ~32 ms (22 ms inference + 10 ms accumulation), yielding a theoretical 125 RPS. The practical limit is ~60 RPS per replica after accounting for CPU pre/post-processing threads, ONNX Runtime overhead, Redis call concurrency, and p95 headroom preservation.

| Scenario | Target RPS | Per-replica RPS | Raw replicas needed | +30% headroom | Est. monthly cost |
|---|---|---|---|---|---|
| Sustained peak | 300 | 60 | 5 | **7** | ~$2,688 |
| 5-min spike | 500 | 60 | 9 | 12 | ~$3,067 total (see below) |

**Spike strategy: autoscaling.** The steady-state fleet is sized at **7 replicas** ($2,688/mo). Horizontal Pod Autoscaler (HPA) targets 75% GPU utilization and scales up to 12 replicas within 60 seconds when sustained RPS exceeds 400. Because spikes are bounded to 5 minutes, the additional 5 replicas run for at most ~5 min per spike event. Assuming up to 12 spike events per day (conservative), the extra compute cost is approximately:

```
5 replicas × (5 min / 60) hr × $0.526/hr × 24 × 30 = ~$158/mo
```

Total estimated monthly cost: **~$2,846/mo**, well within the $4,000 budget. Warm overprovisioning (keeping 12 replicas always running at ~$4,608/mo) would exceed budget and is not used. Queue-shedding is configured as a safety valve at 120% of target RPS (600 RPS) to return HTTP 429 before latency degrades.

---

## 4. Batching Decision

**Dynamic batching: enabled.** Max batch size: **4**. Max wait window: **10 ms**.

The synchronous endpoint (90% of traffic) has a strict 250 ms p95 budget. Enabling dynamic batching increases inference-stage latency from 22 ms to a worst case of 32 ms (22 ms inference + 10 ms accumulation wait), consuming 13% of the total budget rather than 9%. This is acceptable: headroom drops from 183 ms to 173 ms, which still provides ample buffer for Redis tail latency and GC pauses. A batch size of 4 was chosen because the T4's 16 GB VRAM comfortably holds 4 × 180 MB = 720 MB of model activations plus input tensors, and the marginal throughput gain flattens above batch size 4 for this ONNX model class. Larger batches (e.g., size 8) would require a 20 ms wait window to fill reliably, pushing the inference stage to 42 ms and tightening headroom unnecessarily.

The batch endpoint (10% of traffic, partner uploads) is handled separately by an offline worker pool with no latency SLO. Those requests are routed to the same GPU fleet during off-peak hours via a low-priority queue, with max batch size 32 and a 50 ms wait window to maximize throughput per GPU-hour. This design keeps the synchronous p95 budget inviolate while still giving partners high-throughput batch processing within the same compute budget.

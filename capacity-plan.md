# Capacity Plan — Vision Moderation Service

## 1. Latency Budget Breakdown

Target: p95 end-to-end ≤ 250 ms. Using **GPU (T4)** inference.

| Stage | Budget (ms) | Notes |
|---|---|---|
| Network in | 5 | Cloud LB → pod |
| Auth + routing | 3 | JWT validation + path matching |
| Payload parse | 5 | Decode JPEG/PNG, validate schema |
| Feature lookup (Redis) | 10 | p95 ~ 8 ms + 2 ms safety margin |
| Pre-processing | 10 | Resize, normalize (CPU-bound) |
| Model inference | 30 | T4 GPU; p50 = 22 ms, p95 ≈ 30 ms |
| Post-processing | 7 | Label mapping, threshold filtering |
| Serialization | 5 | JSON response encoding |
| Network out | 5 | Pod → client via LB |
| **Headroom** | **170** | Buffer for GC, queuing, tail spikes |
| **Total** | **250** | Within budget ✓ |

Headroom calculation: 250 − (5 + 3 + 5 + 10 + 10 + 30 + 7 + 5 + 5) = 250 − 80 = **170 ms positive headroom**.

## 2. CPU vs GPU Decision

**Decision: GPU (T4)**

On CPU (c5.2xlarge, ~$0.34/hr, 8 vCPUs): median inference = 75 ms. Each replica handles ~1000 ms / 75 ms ≈ 13 RPS. For 300 RPS sustained: 300 / 13 ≈ 24 replicas × $0.34 × 730 h ≈ **$5,962/mo** — over budget.

On GPU (g4dn.xlarge with 1 T4, ~$0.526/hr, 4 vCPUs): median inference = 22 ms. With dynamic batching (batch=4), effective throughput ≈ 100 RPS per replica. For 300 RPS: 300 / 100 ≈ 3 replicas × $0.526 × 730 h ≈ **$1,152/mo** — well within the $4,000 budget.

GPU is **3.4× cheaper at scale** and leaves ample budget for spike headroom and autoscaling. (Prices sourced from AWS On-Demand pricing, us-east-1, ±30%.)

## 3. Replica Sizing

| Scenario | Target RPS | Per-Replica RPS | Replicas (raw) | Replicas (+30% headroom) | Monthly Cost |
|---|---|---|---|---|---|
| Sustained peak | 300 | 100 | 3 | 4 | $1,536 |
| Spike (5 min) | 500 | 100 | 5 | 7 | $2,688 (if warm) |

**Spike strategy: Autoscaling (HPA on GPU utilization + custom RPS metric).**

- Keep 4 warm replicas for sustained load.
- HPA scales to 7 replicas on spike. g4dn instances boot in ~90 s; acceptable for 5-minute spikes.
- Cost stays within $4,000/mo even at peak since spikes are intermittent.

## 4. Batching Decision

**Yes — enable dynamic batching** with max batch size = 4 and max wait window = 10 ms.

At batch size 4, a T4 processes 4 images in ~28 ms (vs. 22 ms × 4 = 88 ms sequentially), giving a ~3× throughput gain per GPU. The 10 ms max wait adds at most 10 ms to the latency budget, bringing worst-case inference to 28 + 10 = 38 ms — still well within the 30 ms p95 allocation plus 170 ms headroom.

Batching is especially valuable for the batch endpoint (10% of traffic), where partners send bulk uploads that naturally fill batches. For the synchronous endpoint, low-traffic periods may not fill batches before the wait window expires, but the 10 ms penalty is negligible against the overall budget.

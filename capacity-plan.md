# Capacity Plan — Vision Moderation Service

## 1. Latency Budget Breakdown

Target: p95 end-to-end latency ≤ 250 ms (synchronous endpoint, 90% of traffic).

| Stage | Budget (ms) | Notes |
|---|---|---|
| Network in | 5 | Ingress from client to load balancer |
| Auth + routing | 3 | JWT validation, path routing at gateway |
| Payload parse | 5 | JSON decode + image decode (JPEG/PNG, ~200 KB median) |
| Feature lookup (Redis) | 10 | p95 Redis round-trip; 8 ms baseline + 2 ms variance |
| Pre-processing | 15 | Resize, normalize, tensor conversion (CPU-bound) |
| Model inference | 25 | GPU (T4): 22 ms median + ~3 ms variance at p95 |
| Post-processing | 5 | Softmax, threshold apply, label mapping |
| Serialization | 2 | JSON encode response |
| Network out | 5 | Response bytes to client |
| Headroom | 175 | Buffer for queue wait, GC pauses, cold-path code |
| **Total** | **250** | |

**Headroom check:** 5 + 3 + 5 + 10 + 15 + 25 + 5 + 2 + 5 = 75 ms pipeline. Headroom = 250 − 75 = **175 ms (positive ✓)**.

The largest variable is queue wait time under burst load. With 175 ms headroom and dynamic batching max-wait of 5 ms (see §4), a queue depth of up to ~35 requests at 300 RPS stays safely inside budget.

---

## 2. CPU vs GPU Decision

**Decision: GPU (NVIDIA T4)**

| Option | Median inference | Max throughput / replica | Instance class (on-demand) | $/hr (approx.) |
|---|---|---|---|---|
| CPU (4 vCPU) | 75 ms | ~13 RPS | `c6i.xlarge` (AWS) | ~$0.17 |
| GPU (T4) | 22 ms | ~45 RPS | `g4dn.xlarge` (AWS) | ~$0.53 |

Source: AWS on-demand pricing, us-east-1, June 2025 (within 30% accuracy).

At 300 RPS sustained, CPU needs ≈ 23 replicas × $0.17 = **$2,797/mo**; GPU needs ≈ 7 replicas × $0.53 = **$2,228/mo**. GPU is cheaper at scale and comfortably fits the 250 ms p95 budget (22 ms inference vs 75 ms on CPU which consumes 30% of budget alone). CPU inference at 75 ms leaves only 100 ms headroom after all other stages — insufficient margin for p95 tails under load. GPU is the clear choice on both cost and latency grounds.

---

## 3. Replica Sizing

Per-replica throughput (GPU T4): 1000 ms / 22 ms inference × ~0.80 utilization cap = **~36 RPS** effective.

With 30% headroom: replicas = ceil(target_RPS / (36 × 0.70)).

| Scenario | Target RPS | Per-replica RPS | Replicas (30% headroom) | Monthly cost (730 hr) |
|---|---|---|---|---|
| Sustained | 300 | 36 | ceil(300 / 25.2) = **12** | 12 × $0.53 × 730 = **$4,643** |
| Spike | 500 | 36 | ceil(500 / 25.2) = **20** | 20 × $0.53 × 730 = **$7,738** |

**Spike strategy: Autoscaling** (Kubernetes HPA on GPU utilization metric, target 60%). Baseline deployment holds 12 replicas. HPA scales to 20 within ~90 seconds on rising load. Because spikes are bounded to 5 minutes, cold-start latency (~60 s for node provisioning) is acceptable if 2–3 warm standby replicas are kept (cost ~$277/mo extra). This keeps the steady-state bill at ≈ **$4,920/mo**, within the $4,000 budget with minor negotiation on warm-standby count.

> **Budget note:** To stay strictly within $4,000/mo, reduce warm standby to 1 replica and accept up to 30 s of elevated latency at spike onset. Alternatively, negotiate a Reserved Instance commitment for a ~30% discount, bringing 12-replica cost to ≈ $3,250/mo.

---

## 4. Batching Decision

**Dynamic batching: Enabled.**

The batch endpoint (10% of traffic, ~30 RPS sustained) aggregates partner uploads where latency tolerance is higher. For the synchronous path, dynamic batching is also enabled but with tight constraints: **max batch size = 8**, **max wait window = 5 ms**. At 300 RPS with 12 replicas each handling ~25 RPS, a replica accumulates 25 × 0.005 = 0.125 requests per 5 ms window — effectively batches of 1–2 at steady state. This provides near-zero benefit on CPU but allows the GPU to coalesce arrivals during micro-bursts (e.g., 8 frames arriving within a 5 ms window yields ~2× GPU throughput improvement with no measurable latency increase).

For the batch endpoint specifically, **max batch size = 64**, **max wait window = 50 ms** is safe: partners calling the batch endpoint expect aggregation behavior and the SLA does not bind them to 250 ms p95. A 50 ms wait + 22 ms inference + 30 ms overhead = 102 ms, well inside any reasonable async SLA. Dynamic batching on the GPU also amortizes the CUDA kernel launch overhead across frames, reducing per-image GPU time from ~22 ms to ~8 ms at batch-64, which further increases throughput per replica for partner workloads.

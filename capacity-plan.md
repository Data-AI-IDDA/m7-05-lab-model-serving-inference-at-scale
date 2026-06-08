# Capacity Plan — Vision Moderation Service

## 1. Latency Budget Breakdown

Scope: **synchronous endpoint** (90 % of traffic); p95 end-to-end budget = **250 ms**.
All stage budgets are drawn at the **p95 of that stage**; headroom absorbs simultaneous
tail hits across multiple stages.

| Stage | Budget (ms) | Notes |
|---|---|---|
| Network in | 5 | Half of 10 ms combined in+out; stable across load levels |
| Auth + routing | 3 | JWT signature verify (~1 ms) + LB routing decision (~2 ms) |
| Payload parse | 5 | Image bytes decode + JSON schema validation |
| Feature lookup (Redis) | 10 | p95 ≈ 8 ms per spec; +2 ms tail buffer |
| Pre-processing | 8 | Resize + normalise; majority of 15 ms combined pre/post |
| Model inference | 80 | **CPU path** — ONNX Runtime; median 75 ms, p95 budget 80 ms (see §2) |
| Post-processing | 7 | Threshold calc + label mapping; remainder of combined pre/post |
| Serialisation | 4 | JSON encode response body + headers |
| Network out | 5 | Half of 10 ms combined in+out |
| **Headroom** | **123** | Queue wait, GC pauses, OS scheduler jitter, cold-path branches |
| **Total** | **250** | |

**Column sum:** 5 + 3 + 5 + 10 + 8 + 80 + 7 + 4 + 5 + 123 = **250 ms** ✓

The 123 ms headroom is intentionally large. Each stage budget is its own p95 value;
the headroom ensures the *aggregate* p95 holds even when multiple stages simultaneously
reach their individual tails (queue wait under moderate load, occasional GC pauses,
Redis spikes beyond the p95 spec). It also provides a 250-vs-500 ms cushion before
the partner SLA refund threshold.

---

## 2. CPU vs GPU Decision

### Per-replica throughput estimate

| Hardware | Instance class | On-demand price (us-east-1) | Median inference | p95 inference | Effective RPS / replica |
|---|---|---|---|---|---|
| **CPU** | c5.xlarge (4 vCPU, 8 GB) | ~$0.170/hr  (~$124/mo) | 75 ms | ~80 ms | **44 RPS** |
| GPU | g4dn.xlarge (1× T4, 4 vCPU, 16 GB) | ~$0.526/hr (~$384/mo) | 22 ms | ~40 ms | ~45 RPS |

**CPU:** 4 workers × ⌊1 000 ms ÷ 90 ms service time⌋ = **44 RPS**.
Service time = 75 ms inference + 15 ms pre/post; Redis and network I/O (≈18 ms) is
overlapped with pre-processing via async workers, so it does not add to the serial path.

**GPU:** 1 000 ms ÷ 22 ms = **45.5 RPS** in single-stream mode (no dynamic batching on
the sync path — see §4). Batching would require a wait window that erodes the SLO
headroom without proportional throughput gain at these per-replica arrival rates.

Pricing source: AWS EC2 On-Demand, us-east-1, Linux, mid-2024
(aws.amazon.com/ec2/pricing/on-demand); estimates ±15 %.

### Decision: **CPU (c5.xlarge)**

Both options meet the 250 ms SLO comfortably — CPU has 123 ms of headroom, GPU
would have 163 ms — so latency does not differentiate them. The decisive factor is the
**$4 000/month serving budget**: 10 GPU replicas cost **$3 840/month**, consuming
96 % of the budget before a Redis cluster, load balancer, or observability stack are
provisioned. CPU at **$1 240/month** (10 replicas) leaves **$2 760** for supporting
infrastructure, redundancy, and monitoring. Choosing GPU would force either unsafe
under-replication or a stripped-down stack that violates the 99.5 % SLA; CPU delivers
the same SLO at 32 % of the GPU cost.

---

## 3. Replica Sizing

Per-replica throughput: **44 RPS** (c5.xlarge, 4 async workers, 90 ms service time).
Target utilisation: ≤ 70 % → max sustainable load per replica = 44 × 0.70 = **30.8 RPS**.

| Scenario | Target RPS | Per-replica RPS | Raw replicas | + 30 % headroom | Monthly cost | Spike strategy |
|---|---|---|---|---|---|---|
| Sustained | 300 | 44 | 6.8 | ⌈300 ÷ 30.8⌉ = **10** | 10 × $124 = **$1 240** | 10 warm replicas always |
| Spike (5-min) | 500 | 44 | 11.4 | ⌈500 ÷ 30.8⌉ = **17** | Autoscale to 17 | Autoscale + pre-warm (see below) |

**Spike strategy — autoscaling with warm standby:**
Kubernetes HPA triggers scale-out when requests-per-second per pod exceeds **35** (≈ 80 %
utilisation). c5.xlarge instances launch from a warm AMI pool in ≈ 90 s. To cover the
scale-out lag, **2 pre-warmed standby pods** are maintained at known partner batch windows
(schedule-based pre-scale 5 min before expected peak). For unscheduled spikes: during the
≤ 90 s window before additional pods join, per-replica load peaks at ≈ 50 RPS
(114 % utilisation); requests queue briefly but p99 latency stays below 500 ms (the
partner SLA refund threshold) given the 123 ms of headroom budgeted in §1. Once the
autoscaler delivers additional pods, load normalises to ≤ 30 RPS/replica.

---

## 4. Batching Decision

**Dynamic batching is disabled on the synchronous endpoint and enabled on the batch endpoint.**

On the sync path, each worker processes one image at a time using ONNX Runtime's
intra-op parallelism across 4 threads. Introducing a max-wait window to coalesce
images into CPU batches would add latency variance without a proportional throughput
gain — CPU BLAS vectorisation across a small batch (e.g. 4 images) yields a 1.5–2×
speedup at best, not the near-linear scaling achievable on GPU. More critically, any
wait window (even 5 ms) adds jitter that eats into the 123 ms of headroom and
complicates the p95 guarantee at high percentiles. With 10 replicas comfortably
handling 300 RPS at 68 % utilisation, batching is unnecessary for throughput.

The **batch endpoint** (10 % of traffic, partner-originated) is a different workload:
partners pre-aggregate uploads, so each inbound request already carries 8–32 images.
ONNX Runtime processes these as a single batched inference call; a batch of 8 takes
approximately 120–150 ms on CPU (sub-linear scaling due to BLAS matrix operations),
well within the separately-agreed partner batch SLO of ≤ 2 s. Recommended settings:
**max batch size = 32 images per ONNX call, max wait window = 0 ms** (no server-side
coalescing; batches arrive pre-formed). If a future iteration requires server-side
grouping of individual-image partner calls, a 50 ms wait window would safely accumulate
full batches without approaching the 2 s batch SLO.

# Vision Moderation — Capacity Plan

**Architecture:** Hybrid tiered serving. A GPU pool handles the synchronous
endpoint (90% of traffic, 250ms p95 budget). A CPU pool handles the batch
endpoint (10% of traffic, partner-aggregated uploads, latency-tolerant).

## 1. Latency budget breakdown (synchronous endpoint, p95 = 250 ms)

| Stage | Budget (ms) | Notes |
|---|---|---|
| Network in | 5 | Half of the given 10ms combined in+out |
| Auth + routing | 2 | API gateway / auth middleware |
| Payload parse | 3 | Decode multipart/JSON image payload |
| Feature lookup (Redis) | 8 | Given p95 |
| Pre-processing | 8 | Half of the given 15ms combined pre/post |
| Model inference (GPU, incl. batch wait) | 45 | T4 median 22ms + p95 tail (~10ms) + max 10ms dynamic-batch wait window |
| Post-processing | 7 | Remainder of the 15ms combined pre/post |
| Serialization | 3 | Encode response JSON |
| Network out | 5 | Remainder of the 10ms combined network |
| **Headroom** | **164** | Buffer for spike-induced queueing, p99 tail variance, runtime/GC pauses, and margin against the 500ms partner SLA |
| **Total** | **250** | |

Sum check: 5+2+3+8+8+45+7+3+5 = 86 → headroom = 250 − 86 = **164ms**.

The headroom is intentionally large (66% of the budget) for three reasons:
(1) the 500 RPS spike is 67% above sustained load — queueing delay before the
warm GPU pool absorbs it has to fit somewhere; (2) every line item above is
itself a p95 estimate, and percentiles don't simply add — stacking several
p95s produces a result worse than their sum at the *true* overall p95, so the
margin compensates for that; (3) it keeps real distance between our 250ms
internal target and the 500ms partner SLA refund threshold.

## 2. Compute tier decision

**Synchronous endpoint → GPU (`g4dn.xlarge`, 1× NVIDIA T4).** At 22ms median
inference vs 75ms on CPU, the GPU leaves the budget above with 164ms of
headroom. The same budget built around 75ms CPU inference — before any
batching-wait or p95 tail — would already consume ~115ms on inference alone,
leaving under 50ms of headroom against a 500 RPS spike, which is too thin
against the 500ms SLA. AWS describes G4dn/T4 instances as delivering up to
40x better low-latency inference throughput than CPUs and as the
cost-optimized tier for ML inference. On-demand pricing is $0.526/hr
($383.98/mo) in us-east-1 (economize.cloud, updated June 2026 — within the
lab's 30% tolerance).

**Batch endpoint → CPU (`c6i.2xlarge`, 8 vCPU).** The batch endpoint is
partner-driven aggregation, not bound by the 250ms p95 — it gets its own,
looser internal budget (p95 ≤ 5,000ms, see `slos.yaml`). At only 10% of total
traffic (30–50 RPS), CPU's 75ms inference fits comfortably even unbatched,
and at $0.34/hr ($248.20/mo) it's the cheaper instance. There's no reason to
spend GPU budget on a path that doesn't need GPU-class latency.

## 3. Replica sizing

| Tier | Case | Base RPS | RPS w/ 30% headroom | Per-replica throughput | Replicas | Monthly cost |
|---|---|---|---|---|---|---|
| GPU (`g4dn.xlarge`) | Sync, sustained (90% of 300 RPS) | 270 | 351 | 228 req/s (batch-of-8 @ ~35ms) | 2 | $767.96 |
| GPU (`g4dn.xlarge`) | Sync, spike (90% of 500 RPS) | 450 | 585 | 228 req/s | 3 | $1,151.94 |
| CPU (`c6i.2xlarge`) | Batch, sustained (10% of 300 RPS) | 30 | 39 | 80 req/s (6 workers × 13.3 req/s, unbatched) | 2* | $496.40 |
| CPU (`c6i.2xlarge`) | Batch, spike (10% of 500 RPS) | 50 | 65 | 80 req/s | 2* | — |

\* CPU replica count is driven by the redundancy minimum (2), not throughput
— 1 replica would cover both cases (39/80 and 65/80 are both < 1).

**Recommendation: run the GPU pool warm at 3 replicas continuously** rather
than reactively autoscaling for the spike. GPU instances have slow cold
starts — driver init plus loading a 180MB model into VRAM can take 1–3
minutes — and the spike window is only 5 minutes, so reactive autoscaling
likely wouldn't finish before the spike ends. The CPU batch pool stays at 2
replicas (redundancy-driven, not throughput-driven) and never needs to scale
for either case.

**Steady-state monthly cost:** 3 × $383.98 (GPU) + 2 × $248.20 (CPU) =
**$1,648.34**, leaving ~$2,350 of the $4,000 budget for observability, the
Redis tier, egress, and any further redundancy.

GPU throughput note: at 228 req/s per replica, the 15ms combined pre/post-processing
demands ~3.4 of the g4dn.xlarge's 4 vCPUs continuously — tight but workable.
If profiling shows pre/post-processing becoming the bottleneck rather than
the GPU itself, `g4dn.2xlarge` (8 vCPU, same T4, ~$548.96/mo) is the fallback.

## 4. Batching decision

**GPU/sync pool — yes, dynamic batching, max batch size 8, max wait window
10ms.** A batch of 8 images runs in ~35ms on a T4 vs 22ms for one image — far
better GPU utilization per request than serving requests one at a time. A
10ms wait window is small relative to the 250ms budget (it's already folded
into the 45ms "model inference" line item above), and at 228 req/s per
replica (≈4.4ms between arrivals) it's enough to typically fill 2–3 batch
slots at sustained load and most of the batch under spike load — without
making any single request wait long enough to threaten the SLA.

**CPU/batch pool — yes, dynamic batching, max batch size 16, max wait window
200ms.** The batch endpoint's own p95 budget (5,000ms) has enormous slack
compared to a 200ms wait, so there's effectively no latency risk. Partner
callers are already aggregating multiple images per call, so larger batches
amortize per-call fixed costs (pre-processing setup, model-load overhead)
across more images, improving cost-efficiency of the CPU pool without
affecting the sustained/spike replica counts above (which were sized
conservatively on unbatched throughput).

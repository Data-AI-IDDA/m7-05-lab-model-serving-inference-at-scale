# Capacity Plan — Vision Moderation Service

All latency values are in **milliseconds (ms)**. All throughput values are in **requests per second (RPS)**. Units are not mixed within any section; if a conversion is made it is called out explicitly.

---

## 1. Latency Budget Breakdown

Target: p95 end-to-end latency ≤ 250 ms for the synchronous endpoint (90% of traffic).

| Stage | Budget (ms) | Notes |
|---|---|---|
| Network in | 5 | Half of the 10 ms combined network budget from the scenario |
| Auth + routing | 5 | API gateway overhead; typical for a cloud load balancer + token validation |
| Payload parse | 3 | JSON decode of image URL or base64 payload; small fixed cost |
| Feature lookup (Redis) | 8 | Scenario specifies p95 ~8 ms; budgeted at p95, not median |
| Pre-processing | 10 | Image decode + resize; half of the 15 ms combined pre/post budget |
| Model inference (GPU) | 22 | T4 GPU median from scenario; used as p95 proxy — GPU inference variance is low |
| Post-processing | 5 | Score thresholding + label formatting; other half of the 15 ms combined budget |
| Serialization | 3 | JSON encode of moderation result; symmetric with parse |
| Network out | 5 | Other half of the 10 ms combined network budget |
| **Headroom** | **184** | Absorbs Redis tail spikes, GC pauses, cold-path branching, and p95 variance |
| **Total** | **250** | |

**Sum check:** 5 + 5 + 3 + 8 + 10 + 22 + 5 + 3 + 5 = 66 ms assigned. 66 + 184 = 250 ms. ✓

The 184 ms of headroom is intentionally large. The scenario gives median inference (22 ms) not p95 inference, and Redis is budgeted at its p95 (8 ms). Stacking two p95 values while leaving 184 ms of slack means the end-to-end p95 budget is comfortably achievable even when both components hit their tails simultaneously.

---

## 2. CPU vs GPU Decision

**Decision: GPU (g4dn.xlarge, 1× NVIDIA T4)**

The scenario gives 75 ms median inference on CPU vs 22 ms on a T4 GPU. On CPU, inference alone consumes 30% of the 250 ms p95 budget, leaving only 131 ms for every other stage plus all variance. On GPU, inference consumes 9% of the budget, leaving 184 ms of headroom.

**Per-replica throughput estimate:**

- GPU: 1000 ms / 22 ms = ~45 RPS per replica (single-request, no batching)
- CPU (4-vCPU instance, shared with pre/post-processing): ~37 RPS per replica (75 ms inference + contention on the same cores doing pre/post)

**Monthly cost comparison at sustained load (300 RPS):**

GPU replicas needed at 300 RPS with 30% headroom: 10 (see Section 3).
CPU replicas needed at 300 RPS with 30% headroom: ceil(300/37) = 9 raw → 9/0.70 = 13 replicas.

| Option | Instance | On-demand price | Replicas (sustained) | Monthly cost |
|---|---|---|---|---|
| GPU | g4dn.xlarge | ~$0.526/hr (AWS us-east-1, 2025) | 10 | ~$3,840 |
| CPU | c5.xlarge (4 vCPU) | ~$0.170/hr (AWS us-east-1, 2025) | 13 | ~$1,617 |

Source: AWS EC2 on-demand pricing page (us-east-1); figures used here are approximate and within 30% of current rates.

GPU costs ~$2,200/month more than CPU at sustained load but stays under the $4,000/month budget and provides 184 ms of latency headroom vs 131 ms on CPU. Given that the partner SLA carries a refund clause triggered by p95 > 500 ms over a rolling hour, the additional headroom materially reduces SLA breach risk. GPU is the correct choice.

---

## 3. Replica Sizing

**Per-replica throughput (GPU, g4dn.xlarge):** 45 RPS

### Arithmetic

**Sustained (300 RPS):**
- Raw replicas: 300 / 45 = 6.67 → ceil = 7
- With 30% headroom: 7 / 0.70 = 10.0 → **10 replicas**
- Monthly cost: 10 × $0.526 × 730 hr = **$3,840/month** ✓ under $4,000

**Spike (500 RPS, 5-minute bursts):**
- Raw replicas: 500 / 45 = 11.1 → ceil = 12
- With 30% headroom: 12 / 0.70 = 17.1 → **18 replicas needed**
- Monthly cost at 18 replicas: 18 × $0.526 × 730 = ~$6,912/month ✗ exceeds $4,000

### Sizing table

| Case | Target RPS | Per-replica RPS | Raw replicas | +30% headroom | Monthly cost | In budget? |
|---|---|---|---|---|---|---|
| Sustained | 300 | 45 | 7 | **10** | ~$3,840 | ✓ |
| Spike | 500 | 45 | 12 | 18 | ~$6,912 | ✗ |

### Spike strategy: queue-shedding with priority lanes

Full warm provisioning for the 500 RPS spike case is not feasible within the $4,000/month budget. Autoscaling is also insufficient — `g4dn.xlarge` GPU instances take 3–5 minutes to become ready, and spikes last only 5 minutes, meaning new capacity arrives after the spike has largely passed.

**Decision: queue-shedding with priority lanes.**

The service runs 10 GPU replicas at all times. Traffic is split into two priority lanes:

- **Synchronous endpoint (90% of traffic):** high-priority lane. Requests are served directly. During a spike, if all 10 replicas are saturated, excess synchronous requests receive a `503` immediately rather than queuing (fail fast).
- **Batch endpoint (10% of traffic):** low-priority lane. Requests enter a bounded queue (Redis-backed, max depth 500) and are processed as replica capacity becomes available. Batch callers are partners aggregating uploads; they tolerate higher latency and are informed of this behavior in the API contract.

This strategy caps the monthly cost at ~$3,840, protects the synchronous p95 SLO during spikes, and gives batch partners a predictable degraded-mode behavior rather than silent failures.

---

## 4. Batching Decision

**Decision: enable dynamic batching on the GPU replicas, with max batch size 8 and max wait window 15 ms.**

The GPU's throughput increases substantially with batching — a T4 can process a batch of 8 images in roughly the same wall-clock time as a single image (35–40 ms at batch size 8 vs 22 ms for a single image), giving roughly 4–5× the effective throughput per replica. This would reduce the replica count needed at sustained load, but we are already within budget at 10 replicas, so the primary benefit here is headroom, not cost reduction.

The constraint is the latency budget. The max wait window is the time the server holds a partial batch before dispatching it. A 15 ms wait window is safe because the latency budget has 184 ms of headroom, and 15 ms consumed by batching wait still leaves 169 ms. Batch size 8 is chosen as the point where GPU utilization is high but the incremental throughput gain from going to 16 diminishes. Batch size 16 would require a ~30 ms wait window to fill reliably at 300 RPS per replica, which starts eating into headroom more aggressively.

Batching applies to the **synchronous endpoint** as well as the batch endpoint. Requests arriving within the 15 ms window are grouped into a single GPU forward pass. This is transparent to callers — each request still receives its individual response. For the batch endpoint, the partner is already sending grouped payloads, so the dynamic batching layer stacks on top of that and further improves GPU utilization. The 15 ms wait window must be treated as an additional latency component; it is accounted for within the 184 ms headroom budget and does not require a separate line in the latency table because it overlaps with the pre-processing stage (requests arriving in the wait window are pre-processed in parallel while the batch fills).
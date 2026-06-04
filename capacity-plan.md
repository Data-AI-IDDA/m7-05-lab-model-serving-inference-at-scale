# Capacity Plan — Vision Moderation Service

## 1. Latency Budget Breakdown (p95, synchronous endpoint)

| Stage | Budget (ms) | Notes |
|---|---|---|
| Network in | 5 | Client → load-balancer → pod |
| Auth + routing | 3 | JWT validation + reverse-proxy hop |
| Payload parse | 2 | Decode JSON + base64 image |
| Feature lookup (Redis) | 8 | p95 from production Redis cluster |
| Pre-processing | 10 | Image resize, normalize, tensor conversion |
| Model inference | 22 | ONNX on T4 GPU (p95 ≈ median × 1.0; see GPU decision below) |
| Post-processing | 5 | Label mapping + confidence thresholding |
| Serialization | 2 | JSON encode response |
| Network out | 5 | Pod → load-balancer → client |
| **Headroom** | **188** | Buffer for GC pauses, GPU scheduling jitter, network variance |
| **Total** | **250** | Matches p95 latency budget |

> **Show-your-work:** 5 + 3 + 2 + 8 + 10 + 22 + 5 + 2 + 5 = 62 ms consumed → 250 − 62 = **188 ms headroom** (positive ✓).

*Note:* If we chose CPU inference (75 ms median, ~95 ms p95 at the tail), the consumed budget would be 62 − 22 + 95 = 135 ms, leaving only 115 ms headroom — still viable, but tighter under spike conditions with queuing delay.

---

## 2. CPU vs GPU Decision

**Decision: GPU (NVIDIA T4)**

A single T4 delivers ~22 ms median inference — roughly **45 inferences/s** per GPU at p95. A CPU core at 75 ms median (~95 ms p95) yields roughly **10–13 inferences/s** per core. To handle 300 RPS sustained we need ~7–8 T4 replicas vs ~25–30 CPU replicas.

**Cost comparison (AWS on-demand, us-east-1, approximate):**

| Option | Instance | $/hr (on-demand) | Replicas for 300 RPS (+30% headroom) | Monthly cost |
|---|---|---|---|---|
| GPU | g4dn.xlarge (1 × T4, 4 vCPU, 16 GB) | ~$0.526 | 9 | 9 × $0.526 × 730 h ≈ **$3,456** |
| CPU | c6i.2xlarge (8 vCPU, 16 GB) | ~$0.340 | 8 pods (3–4 workers each) ≈ 8 | 8 × $0.340 × 730 h ≈ **$1,985** |

CPU is cheaper at face value, but the **per-replica throughput is 3–4× lower**, which means:
- More pods to manage, higher operational overhead.
- Tighter latency headroom (115 ms vs 188 ms), leaving less room for tail-latency spikes under burst traffic.
- Spike handling (500 RPS) would require ~20+ CPU replicas vs ~13 GPU replicas.

GPU stays **within the $4,000/month budget** at $3,456 while giving generous latency headroom and simpler scaling. **We choose GPU.**

*Price source: AWS on-demand pricing page for g4dn and c6i families, us-east-1, as of mid-2025 (within ±30%).*

---

## 3. Replica Sizing

**Per-replica throughput estimate (GPU, g4dn.xlarge):**
- Inference at ~22 ms p95 → ~45 inferences/s raw GPU throughput.
- Including all overhead (pre/post-processing, Redis, network), a single replica handles ~38–40 RPS end-to-end (serialized pipeline; CPU pre/post can overlap across requests with async I/O).

| Scenario | Target RPS | Per-replica RPS | Replicas (raw) | +30% headroom | Monthly cost |
|---|---|---|---|---|---|
| Sustained peak | 300 | 40 | 8 | **10** | 10 × $0.526 × 730 ≈ $3,840 |
| Spike (5-min burst) | 500 | 40 | 13 | 17 | 17 × $0.526 × 730 ≈ $6,532 (burst only) |

**Spike strategy: Autoscaling with warm standby.**
- Run **10 replicas** at steady state ($3,840/mo, under $4K budget).
- Configure HPA (Kubernetes Horizontal Pod Autoscaler) with a GPU-utilization target of ~65%, scaling up to **17 replicas** within 60–90 seconds.
- Keep **2–3 warm standby pods** (scaled to zero GPU load but pre-loaded model) to absorb the first 30 seconds of a spike before autoscaler catches up.
- Spikes are 5-minute bursts; at $6,532/mo if sustained, the actual cost of occasional bursts is minimal (minutes per day → <$50/mo incremental).

---

## 4. Batching Decision

**Yes — enable dynamic batching on the batch endpoint only; keep the synchronous endpoint unbatched.**

The batch endpoint handles 10% of traffic (~30 RPS sustained, ~50 RPS spike), and clients already send multi-image payloads. Dynamic batching on the inference server (e.g., Triton or ONNX Runtime batching) lets us pad GPU utilization by grouping partner uploads into batches of up to **8 images**, with a **max wait window of 50 ms**. This keeps total added latency well within the batch endpoint's more relaxed latency expectations (partners accept multi-second turnaround for bulk moderation). The 50 ms wait is a small fraction of the total batch processing time and lets the GPU saturate its tensor cores.

For the **synchronous endpoint**, batching is not applied. Synchronous requests have a tight 250 ms p95 budget, and adding even 20–30 ms of wait-for-batch time erodes the 188 ms headroom unnecessarily. With 40 RPS per replica and comfortable headroom, there is no throughput motivation to batch single-request inference. If sustained traffic grows beyond 500 RPS in the future, we can revisit batching the sync path with a 10 ms max-wait micro-batch strategy.

# Capacity Plan — Vision Moderation

## 1. Latency budget breakdown

The synchronous endpoint owns the **250 ms p95** budget. Numbers below are
**p95 per stage**, not medians, so the column already accounts for tail
behavior. Inference is the chosen path (CPU — see §2), budgeted at p95 ≈ 95 ms
(median 75 ms + tail).

| Stage | Budget (ms) | Notes |
|---|---|---|
| Network in | 5 | half of the ~10 ms combined network |
| Auth + routing | 3 | token verify + ingress |
| Payload parse | 5 | decode image payload |
| Feature lookup (Redis) | 10 | scenario p95 ~8 ms; 10 ms gives margin |
| Pre-processing | 10 | resize/normalize (CPU) |
| Model inference | 95 | **CPU**, p95 (median 75 ms + tail) |
| Post-processing | 5 | thresholding / label mapping (CPU) |
| Serialization | 5 | response JSON |
| Network out | 5 | second half of ~10 ms network |
| **Headroom** | **107** | absorbs in-process queueing, GC pauses, p99 drift |
| **Total** | **250** | |

Sum of stages = 5+3+5+10+10+95+5+5+5 = **143 ms**; headroom = 250 − 143 =
**107 ms (positive)**. The large headroom is intentional: under load the
dominant tail risk is request queueing in front of CPU cores, not any single
stage, so the slack is held centrally rather than padded into each row.

## 2. CPU vs GPU decision

**Decision: CPU.** A 180 MB ONNX model with 75 ms median CPU inference is small
enough that CPU serving is both cheaper per RPS and operationally simpler here.

- **Per-replica throughput (CPU):** inference + pre/post is CPU-bound at ~90 ms
  of core time per request (75 ms infer + 15 ms pre/post). That is ~11 req/s per
  core. On a `c6i.2xlarge` (8 vCPU, ~$0.34/hr on-demand) reserve ~1 core for the
  runtime/OS → ~7 usable cores → **~75 RPS per replica**.
- **Per-replica throughput (GPU):** T4 at 22 ms ≈ 45 inferences/s single-stream;
  even with modest batching a `g4dn.xlarge` (1× T4, ~$0.53/hr) lands ~120–150 RPS
  but only by adding batch-wait latency.
- **Cost per RPS:** CPU = $0.34/hr ÷ 75 RPS = **$0.0045 per RPS-hour**. GPU
  un-batched = $0.53/hr ÷ 45 RPS = $0.0118; batched ~$0.0035–0.0044 — roughly a
  wash *only if* batching works perfectly, at the cost of tail latency.
- Given the refund SLA on p95 latency, the safer, cheaper choice is CPU: it meets
  the 250 ms budget with 107 ms headroom and needs no batch-wait gamble.

Price source: AWS EC2 on-demand us-east-1 list prices (c6i.2xlarge ≈ $0.34/hr,
g4dn.xlarge ≈ $0.526/hr), accurate to within ~30% as permitted.

## 3. Replica sizing

Per-replica throughput = **75 RPS**. Headroom = 30% (size for 1.3 × target).
Monthly = replicas × $0.34/hr × 730 hr.

| Case | Target RPS | Per-replica RPS | Raw replicas | With 30% headroom | Monthly cost |
|---|---|---|---|---|---|
| Sustained | 300 | 75 | 4 | **6** (⌈300×1.3 / 75⌉ = ⌈5.2⌉) | ~$1,489 |
| Spike | 500 | 75 | 7 | **9** (⌈500×1.3 / 75⌉ = ⌈8.67⌉) | ~$2,234 if always-on |

**Spike strategy:** keep **6 replicas warm** (covers sustained 300 RPS with
headroom) and use **HPA autoscaling** on RPS/CPU to burst to 9 for the 5-minute
spikes. Because spikes are short and rare, the realized bill sits near the
sustained baseline (~$1,500–1,700/mo), well under the **$4,000** budget. A small
request queue with shed-on-overflow protects p95 while new replicas warm up.

## 4. Batching decision

**Synchronous endpoint: no dynamic batching (batch size 1).** On CPU there is no
wide parallel execution unit to amortize across a batch, so batching mostly adds
a queue-wait penalty against a 250 ms budget without a matching throughput win.
The 90% sync traffic is latency-sensitive and tied to the refund SLA, so every
millisecond of deliberate batch-wait is pure risk. Throughput is scaled instead
by adding replicas (§3), which keeps tail latency flat.

**Batch endpoint: yes, dynamic batching, max batch 16, max wait 20 ms.** Partner
batch traffic (10%) is latency-tolerant and arrives in aggregated bursts, so it
benefits from amortizing per-request overhead. A 20 ms wait window is invisible
to partners but lets the server coalesce uploads; batch 16 keeps per-request
memory bounded and stays clear of the sync path's budget because the two
endpoints run on separate worker pools. This isolation ensures batch coalescing
never steals CPU time slices from the SLA-bound synchronous requests.

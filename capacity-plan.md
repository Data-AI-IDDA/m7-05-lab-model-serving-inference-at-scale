# Capacity Plan — Vision Moderation

> Scenario recap: 300 RPS sustained, 500 RPS for 5-min spikes. Sync path is 90% of
> traffic with a 250 ms p95 budget. Compute budget is $4,000/mo for serving.

## 1. Latency budget breakdown

These are **p95 per-stage** numbers for the synchronous endpoint, not medians — that's
why a few are padded above the "typical" figures in the brief (Redis p95 is 8 ms, the
8 ms below is the same number; pre/post is 15 ms combined, split 10/7 below).

I went with the **GPU (T4)** inference path — see section 2 for why.

| Stage | Budget (ms) | Notes |
|---|---|---|
| Network in | 5 | half of the ~10 ms in+out figure |
| Auth + routing | 3 | token check + ingress hop |
| Payload parse | 8 | image decode/validate, p95 (large uploads) |
| Feature lookup (Redis) | 8 | given p95 |
| Pre-processing | 10 | resize/normalize on CPU |
| Model inference | 35 | **T4 GPU**: 22 ms median + ~10 ms dynamic-batch wait, p95 ≈ 35 |
| Post-processing | 7 | the rest of the 15 ms pre/post split |
| Serialization | 6 | JSON response build |
| Network out | 5 | other half of in+out |
| **Headroom** | **163** | absorbs GC pauses, cold feature cache, batch-wait tail |
| **Total** | **250** | |

**Sum check (everything except headroom):**
`5 + 3 + 8 + 8 + 10 + 35 + 7 + 6 + 5 = 87 ms`
→ headroom = `250 − 87 = 163 ms`, positive. ✔

Honest read: 163 ms is a *lot* of headroom. The p95 latency budget is not the binding
constraint here — even the CPU path (below) fits. The real constraint is **cost vs
throughput**, which is what section 2 actually decides on.

## 2. CPU vs GPU decision — **GPU (T4)**

Pricing: AWS EC2 on-demand, us-east-1, ~730 hrs/mo. Within the ±30% the brief allows.
Source: AWS EC2 On-Demand pricing page (aws.amazon.com/ec2/pricing/on-demand).

- **CPU** — `c6i.2xlarge`, 8 vCPU, ~$0.34/hr → **$248/mo**. CPU work/req ≈ 90 ms
  (75 ms inference + 15 ms pre/post). 8 cores → `8 / 0.090 ≈ 88 RPS` flat out; run at
  ~70% → **~62 RPS/replica**. Cost efficiency: `248 / 62 ≈ $4.0 per RPS-mo`.
- **GPU** — `g4dn.xlarge`, 1× T4 + 4 vCPU, ~$0.526/hr → **$384/mo**. Inference 22 ms on
  GPU; with dynamic batching (size 8, 10 ms wait) effective throughput ≈ **130 RPS/replica**.
  CPU pre/post (`4 / 0.015 ≈ 266 RPS`) is not the bottleneck. Cost efficiency:
  `384 / 130 ≈ $3.0 per RPS-mo`.

**Verdict:** GPU is ~25% cheaper per unit throughput ($3.0 vs $4.0 per RPS-mo) *and*
cuts inference latency 75 → 22 ms, widening headroom. Pick GPU.

## 3. Replica sizing (GPU, 130 RPS/replica, 30% headroom)

| Case | Target RPS | Per-replica | Raw replicas | +30% headroom | Replicas | Monthly cost |
|---|---|---|---|---|---|---|
| Sustained | 300 | 130 | 2.3 | 3.0 | **3** | 3 × $384 = **$1,152** |
| Spike | 500 | 130 | 3.85 | 5.0 | **5** | 5 × $384 = **$1,920** (if always on) |

**Spike strategy: autoscaling on warm base.** Run **3 replicas warm** as the baseline
and let the HPA scale to **5** on GPU-utilization / RPS triggers. Spikes are only 5 min,
so we pay near the 3-replica rate almost all month. Blended monthly cost lands around
**$1,200–1,400**, comfortably under the **$4,000** budget. (Pure warm-overprovision at 5
replicas would be $1,920/mo — also affordable, but wasteful for 5-min events. Autoscale
wins. Queue-shedding is the last-resort fallback if a scale-up lags.)

## 4. Batching decision — **Yes, dynamic batching on**

Enable dynamic batching with **max batch size 8** and **max wait window 10 ms**. On the
T4, throughput jumps from ~45 RPS/replica unbatched to ~130 RPS/replica at batch 8, which
is what makes the GPU path cost-competitive in section 3. The 10 ms wait is the only new
latency this adds, and it's already booked into the inference line of the budget (22 ms
median + 10 ms wait → 35 ms p95). Against a 250 ms budget with 163 ms of headroom, that
10 ms is cheap.

I cap the batch at 8 rather than going larger because the marginal throughput gain past 8
flattens on a single T4 while the wait-window tail grows, and a longer wait would start
eating headroom on the spike path where every replica is already near saturation. If
load-testing shows the queue rarely fills batches of 8 at 300 RPS, I'd drop the wait to
5 ms to tighten p95 — but 10 ms is the safe default to start.

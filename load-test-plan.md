# Load Test Plan — Vision Moderation

## 1. Tool choice and why

**k6.** It scripts realistic mixed traffic (sync vs batch) in JS, emits native
p95/p99 and custom thresholds that fail the run automatically (good for CI
gating), and drives high RPS from a small footprint. Lighter to wire into a
pipeline than Locust and more expressive than vegeta/wrk2 for a two-endpoint mix.

## 2. Test phases

| Phase | Duration | Load | Purpose |
|---|---|---|---|
| Warmup | 2 min | 30 RPS | JIT/cache warm, fill Redis, prime connections |
| Ramp | 5 min | 30 → 300 RPS linear | find the knee before peak |
| Sustained peak | 20 min | 300 RPS | validate steady-state p95 at sustained load |
| Spike | 5 min | 500 RPS | validate autoscale/headroom under the spike case |
| Recovery | 3 min | 500 → 300 RPS | confirm graceful scale-down, no error tail |
| Soak | 60 min | 300 RPS | catch leaks, fd exhaustion, latency creep |

## 3. Traffic shape

- **Endpoint mix:** 90% synchronous, 10% batch (matches production split).
- **Payload size distribution:** images skewed lognormal — ~70% 200–500 KB,
  ~25% 500 KB–1.5 MB, ~5% up to 4 MB (large uploads). Batch requests aggregate
  4–16 images per call.
- **Concurrency model:** k6 closed-model VUs for the ramp/soak (stable
  concurrency) plus an open-model `constant-arrival-rate` scenario for the
  sustained and spike phases so request rate is held independent of latency
  (avoids coordinated omission).
- **Think time / keys:** randomized image IDs to exercise Redis cache
  hit/miss realistically rather than hammering one hot key.

## 4. Pass/fail criteria

The run **fails** (non-zero exit, blocks promotion) if any threshold is breached:

| Metric | Threshold |
|---|---|
| Sync p95 latency | ≤ 250 ms |
| Sync p99 latency | ≤ 400 ms |
| Error rate (5xx + 429) | ≤ 0.5% |
| Availability over run | ≥ 99.5% |
| Batch endpoint p95 | ≤ 2 s |
| Dropped/timeout requests | 0 during sustained (spike shedding allowed if p95 holds) |

k6 expression of the gate:
```
thresholds: {
  'http_req_duration{endpoint:sync}': ['p(95)<250', 'p(99)<400'],
  'http_req_failed': ['rate<0.005'],
}
```

## 5. Bottleneck checklist (inspected per replica during the run)

- **CPU %** per core and run-queue depth — primary saturation signal for the
  CPU serving choice; watch for cores pinned at 100% before p95 degrades.
- **Memory / RSS** — leak detection during the 60-min soak.
- **Inference latency** (in-process histogram) vs **end-to-end latency** — splits
  model time from queueing time.
- **Request queue depth / wait time** at the serving front door — the expected
  first place latency builds under load.
- **Redis p95** for feature lookup — confirm it stays ~8 ms and isn't the tail.
- **GPU utilization** — N/A (CPU chosen); noted so reviewers see it was considered.
- **Network in/out + file descriptors / connection pool** — saturation and
  exhaustion under sustained high RPS.
- **Autoscaler events** — scale-up latency vs spike onset; did 6→9 replicas come
  up fast enough to protect p95 during the 5-min spike?

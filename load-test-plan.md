# Load Test Plan — Vision Moderation

## 1. Tool choice — **k6**

k6 scripts traffic shaping in JS (stages, ramps, mixed scenarios) and emits p95/p99 and
error-rate thresholds as first-class pass/fail gates, so the CI run goes red on its own
without me eyeballing a dashboard. (vegeta/wrk2 are leaner but awkward for a 90/10
two-scenario mix; Locust is fine but heavier to run in CI.)

## 2. Test phases

| Phase | Duration | Load | Purpose |
|---|---|---|---|
| Warmup | 2 min | 50 RPS | JIT/model warm, fill Redis cache, let HPA settle |
| Ramp | 5 min | 50 → 300 RPS linear | catch scaling lag, find the knee |
| Sustained peak | 20 min | 300 RPS | the real SLO check at design load |
| Spike | 5 min | 500 RPS | the 5-min spike case — does autoscale keep up? |
| Recovery | 3 min | back to 300 RPS | confirm scale-down + no error tail |
| Soak | 2 h | 300 RPS | leak / drift / GC-pause hunt over time |

## 3. Traffic shape

- **Mix:** 90% synchronous endpoint, 10% batch endpoint (matches production split). Two
  k6 scenarios sharing the clock, RPS-weighted 9:1.
- **Payload sizes:** images ~80% in 100–500 KB, ~15% in 500 KB–2 MB, ~5% > 2 MB. Batch
  requests bundle 5–20 images each.
- **Concurrency:** open (arrival-rate) model — `constant-arrival-rate` / `ramping-arrival-rate`
  executors so we drive *requests/sec*, not a fixed VU count. This exposes queue buildup
  instead of hiding it behind closed-loop backpressure.

## 4. Pass/fail criteria

All evaluated over the **sustained 300 RPS** phase (spike phase gets the relaxed row):

| Metric | Threshold |
|---|---|
| Sync p95 latency | ≤ 250 ms |
| Sync p99 latency | ≤ 400 ms |
| Error rate (5xx + shed 429) | ≤ 0.5% |
| Spike-phase sync p95 (500 RPS) | ≤ 350 ms (degraded-but-OK; must stay < 500 ms SLA) |
| Spike-phase error rate | ≤ 1.0% |
| Batch endpoint p95 | ≤ 2 s |

In k6 these map to `thresholds` with `abortOnFail` on the hard ones, so the run exits
non-zero the moment p95 or error rate breaches.

## 5. Bottleneck checklist (watch per replica during the run)

- **GPU utilization** (`nvidia-smi` / DCGM) — if T4 < ~80% at 300 RPS, batching isn't
  filling; if pinned at 100%, that's the throughput ceiling → add replicas.
- **CPU%** on the pre/post path — should stay well under saturation; if not, the 4 vCPU
  on g4dn.xlarge is the limiter, not the GPU.
- **Memory / RSS** — flat line over the 2 h soak; upward creep = leak.
- **Redis p95** — must hold ~8 ms; a climb here inflates the whole latency budget.
- **Dynamic-batch queue depth & actual batch size** — confirm batches are landing near 8
  and wait time stays ~10 ms.
- **HPA reaction time** — seconds from spike start to new replica Ready; this is the
  number that decides whether 500 RPS is served or shed.
- **Request queue / shed (429) count** — any sustained shedding at 300 RPS means
  under-provisioned baseline.

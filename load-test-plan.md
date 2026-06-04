# Vision Moderation — Load Test Plan

## Tool

**k6** — HTTP load with staged RPS and built-in thresholds. Single binary, no large agent pool.

## Phases

| Phase | Duration | RPS |
|-------|----------|-----|
| Warmup | 10 min | 50 |
| Ramp | 20 min | 50 → 300 |
| Sustained peak | 60 min | 300 |
| Spike | 5 min | 500 |
| Soak | 4 h | 250 |
| Cooldown | 10 min | 50 |

Total: ~6 h 5 min.

## Traffic Shape

| Dimension | Mix |
|-----------|-----|
| Endpoints | 90% `POST /v1/predict`, 10% `POST /v1/predict-batch` |
| Payload size | 70% <500 KB · 25% 500 KB–2 MB · 5% 2–5 MB |
| Batch sizes | p50=4 · p95=16 · max=32 |

## Concurrency Model

Open-loop **constant-arrival-rate** (k6 executor): fixed target RPS regardless of response time.

| Setting | Value |
|---------|-------|
| Driver | k6 `constant-arrival-rate` per phase RPS |
| VUs | `preAllocatedVUs` ≈ 2× RPS; `maxVUs` ≈ 4× RPS |
| Think time | 0 s (back-to-back requests within each VU) |
| Connections | Reuse keep-alive; 1 connection per VU |

Closed-loop (fixed VU count) is not used — it under-shoots RPS when latency rises.

## Pass / Fail

| Metric | Threshold | When |
|--------|-----------|------|
| Sync p95 | ≤ 250 ms | Sustained peak |
| Rolling-hour sync p95 | ≤ 500 ms | Spike |
| Availability | ≥ 99.7% | Full run |
| 5xx rate | ≤ 0.3% | Full run |
| 429 | Only if queue-shedding enabled | Spike |
| Redis p95 | ≤ 12 ms | Peak + spike |
| GPU utilization | 50–85% | Peak + spike |

Fail if any row breaches. Pass if all pass and autoscale hits 7 replicas during spike.

## Bottleneck Checklist

- [ ] CPU % · memory
- [ ] GPU utilization · GPU memory
- [ ] Model queue depth · batch wait time
- [ ] Redis latency (p50/p95/p99)
- [ ] API gateway latency
- [ ] 4xx / 5xx by endpoint
- [ ] Saturation (backlog, thread pool)
- [ ] Autoscale time (RPS threshold → replica Ready)

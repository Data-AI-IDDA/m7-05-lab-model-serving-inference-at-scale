# Load Test Plan — Vision Moderation Service

## 1. Tool Choice

**k6** — scriptable in JavaScript, has built-in threshold checks for pass/fail automation, outputs real-time metrics to Prometheus/Grafana, and supports ramping VU scenarios natively.

## 2. Test Phases

| Phase | Duration | Target RPS | Purpose |
|---|---|---|---|
| Warmup | 2 min | 50 → 100 | JIT compilation, connection pool init, GPU warm-up |
| Ramp | 3 min | 100 → 300 | Linear ramp to sustained peak |
| Sustained peak | 10 min | 300 | Steady-state at production peak |
| Spike | 5 min | 500 | Validate autoscaling and spike tolerance |
| Cool-down | 2 min | 500 → 100 | Confirm graceful scale-down, no error spike |
| Soak | 30 min | 200 | Detect memory leaks, connection exhaustion |
| **Total** | **52 min** | | |

## 3. Traffic Shape

- **Sync vs batch ratio:** 90% requests to `POST /predict` (single image), 10% to `POST /predict/batch` (4–8 images per call).
- **Payload sizes:** Sync — 150–500 KB JPEG (sampled from a prebuilt corpus of 1,000 images). Batch — 4–8 images per request, 0.6–4 MB total.
- **Concurrency model:** Constant-arrival-rate in k6. Each phase uses a fixed RPS target with enough VUs to avoid client-side queuing (VUs = target RPS × p99 latency in seconds × 1.5 safety factor).

## 4. Pass/Fail Criteria

| Metric | Threshold | Verdict |
|---|---|---|
| p95 latency (sync) | ≤ 250 ms | Pass |
| p99 latency (sync) | ≤ 500 ms | Pass |
| Error rate (HTTP 5xx) | ≤ 0.3% | Pass |
| Throughput at sustained peak | ≥ 300 RPS | Pass |
| Throughput at spike | ≥ 450 RPS (90% of 500) | Pass |
| Autoscale time to 7 replicas | ≤ 3 min | Pass |

Any single "Fail" → test fails. All thresholds are enforced via k6 `thresholds` config.

## 5. Bottleneck Checklist

During the test, monitor each replica for:

| Metric | Tool / Source | Alert Threshold |
|---|---|---|
| CPU utilization (%) | Prometheus node_exporter | > 80% sustained |
| Memory RSS (MB) | Prometheus / cAdvisor | > 85% of pod limit |
| GPU utilization (%) | DCGM exporter / nvidia-smi | > 90% sustained |
| GPU memory (MB) | DCGM exporter | > 80% of T4 16 GB |
| Redis latency p95 (ms) | Redis Slow Log + Prometheus | > 15 ms |
| Request queue depth | Application metrics | > 50 pending |
| GC pause time (ms) | Runtime metrics | > 50 ms per event |
| Open file descriptors | node_exporter | > 80% of ulimit |
| Network retransmits | node_exporter | Any sustained increase |

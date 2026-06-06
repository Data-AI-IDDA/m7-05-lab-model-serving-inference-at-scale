# Load Test Plan — Vision Moderation Service

---

## Tool Choice

**k6** (Grafana Labs).  
k6 scripting is JavaScript, making it easy to compose mixed-endpoint scenarios (sync vs batch) with accurate RPS control and per-scenario rate limiting. Its built-in `checks` and `thresholds` API maps directly to the pass/fail criteria defined below, so CI can gate on test results without post-processing. Alternatives considered: Locust (Python, easier for complex logic but higher coordinator overhead at 500 RPS); vegeta (simpler but less flexible for mixed traffic shapes).

---

## Test Phases

All durations are wall-clock time; RPS figures are target arrival rates at the load generator, not concurrent VUs.

| Phase | Duration | Target RPS | Purpose |
|---|---|---|---|
| Cold warmup | 2 min | 10 RPS | Allow JVM/model caches to prime; discard metrics |
| Ramp | 5 min | 10 → 300 RPS (linear) | Find the knee; surface early saturation |
| Sustained peak | 20 min | 300 RPS | Validate steady-state SLOs |
| Spike | 5 min | 500 RPS | Validate autoscaling / warm standby response |
| Recovery | 5 min | 300 RPS | Confirm latency returns to baseline after spike |
| Soak | 60 min | 200 RPS | Detect memory leaks, Redis connection exhaustion, log bloat |

**Total test duration: ~97 minutes.**  
Metrics collection begins at the end of warmup. Spike phase starts abruptly (step function, not ramp) to stress the warm-standby pool.

---

## Traffic Shape

**Endpoint split:** 90% synchronous (`POST /v1/moderate`), 10% batch (`POST /v1/moderate/batch`).  
Implemented as two k6 scenarios with independent arrival-rate executors sharing the RPS budget:
- `scenario_sync`: 270 RPS at peak (90% of 300)
- `scenario_batch`: 30 RPS at peak (10% of 300), each request containing a payload with 5–20 images (uniform random)

**Payload size distribution (synchronous):**

| Percentile | Image size | Frequency |
|---|---|---|
| p50 | ~80 KB JPEG | 50% of requests |
| p75 | ~200 KB JPEG | 25% |
| p95 | ~500 KB JPEG | 20% |
| p99 | ~1 MB JPEG | 5% |

Payloads are pre-generated and stored in a k6 shared array to avoid generator CPU becoming a bottleneck.

**Concurrency model:** Open-model (constant arrival rate via `scenarios.executor = constant-arrival-rate`). This is intentional — production traffic does not wait for previous requests to complete, and a closed model (fixed VU count) would under-represent concurrency at high latency.

**Auth:** Real JWT tokens rotated from a test credential pool (20 tokens); token rotation tests the auth cache path under realistic conditions.

---

## Pass/Fail Criteria

All thresholds are evaluated over the **sustained peak phase** (20 min at 300 RPS) and the **spike phase** (5 min at 500 RPS) separately. The test fails CI if any threshold is breached in either window.

| Metric | Sustained (300 RPS) threshold | Spike (500 RPS) threshold | Failure action |
|---|---|---|---|
| Sync endpoint p95 latency | ≤ 250 ms | ≤ 400 ms | Hard fail |
| Sync endpoint p99 latency | ≤ 500 ms | ≤ 700 ms | Hard fail |
| Batch endpoint p95 latency | ≤ 2,000 ms | ≤ 3,000 ms | Hard fail |
| HTTP error rate (5xx + timeouts) | ≤ 0.3% | ≤ 1.0% | Hard fail |
| HTTP 429 rate (throttled) | ≤ 0.1% | ≤ 2.0% | Warning |
| Autoscaling convergence | N/A | New replicas healthy within 3 min of spike start | Hard fail |
| Post-spike latency recovery | N/A | p95 returns to ≤ 250 ms within 2 min of spike end | Hard fail |
| Soak memory growth (per replica) | ≤ 15% RSS increase over 60 min | N/A | Hard fail |
| Redis p95 latency (from app) | ≤ 15 ms | ≤ 20 ms | Warning |

**k6 threshold configuration (representative):**
```yaml
thresholds:
  http_req_duration{scenario:scenario_sync}:
    - p(95) < 250
    - p(99) < 500
  http_req_failed{scenario:scenario_sync}:
    - rate < 0.003
```

---

## Bottleneck Checklist

Inspected on **each replica** during the sustained peak and spike phases:

- **CPU utilization** — expected <40% on g4dn.xlarge (GPU does inference); CPU spike indicates pre/post-processing bottleneck or JVM GC pressure
- **GPU utilization (nvidia-smi)** — expected 60–80% at peak; <40% suggests batching not filling; >95% suggests under-provisioned replicas
- **GPU memory** — model is 180 MB; headroom should be >10 GB on T4 (16 GB VRAM); OOM will silently drop batches
- **Heap / RSS memory per pod** — check for monotonic growth during soak phase (leak indicator)
- **Request queue depth** — Triton/TorchServe internal queue; > 5 requests queued persistently = capacity issue
- **Redis latency histogram** — monitor from application side; p99 > 20 ms under load indicates Redis connection pool exhaustion or hotspot
- **Redis connection pool saturation** — `INFO clients` on Redis; connections should stay below pool limit; exhaustion causes latency spikes
- **Network receive throughput** — g4dn.xlarge has 25 Gbps; at 300 RPS × 200 KB median payload = ~480 Mbps — well within limits, but confirm no NIC saturation during spike
- **Load balancer active connections** — ensure no upstream connection limit is hit; watch for `502` errors originating at LB, not pods
- **Autoscaler events** — confirm HPA fires within 60 s of CPU/GPU threshold breach during spike phase; confirm new pod `Ready` within 180 s

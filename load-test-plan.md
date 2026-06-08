# Load Test Plan — Vision Moderation Service

## 1. Tool: k6

**k6** (Grafana Labs, open-source, JavaScript DSL) with the `ramping-arrival-rate` executor.
k6's open-loop rate control avoids the coordinated-omission problem of VU-based tools,
produces native p-percentile output consumable by Prometheus/Grafana, and returns
deterministic non-zero exit codes on threshold failure (CI pipeline-friendly). The
`scenarios` API handles the 90 % / 10 % sync/batch traffic split in a single script
without external orchestration.

---

## 2. Test Phases

All phases run the **synchronous** and **batch** scenarios in parallel (see §3).
RPS figures below refer to total combined throughput across both scenarios.

| Phase | Duration | Target RPS | Notes |
|---|---|---|---|
| Warmup | 5 min | 10 RPS | JIT warm-up, Redis connection-pool fill, ONNX model cache warm |
| Ramp | 10 min | 10 → 300 RPS (linear) | Expose slow resource leaks; catch autoscaler trigger point |
| Sustained | 30 min | 300 RPS | **Primary pass/fail evaluation window** |
| Spike ramp-up | 3 min | 300 → 500 RPS (linear) | Simulate partner batch window onset |
| Spike hold | 5 min | 500 RPS | Autoscaler must deliver additional replicas within this window |
| Spike ramp-down | 2 min | 500 → 300 RPS (linear) | Verify graceful recovery; no cascading failures |
| Soak | 60 min | 200 RPS | Memory-leak and file-descriptor-leak detection |

**Total wall time:** ~115 min.

---

## 3. Traffic Shape

### Synchronous endpoint (90 % of throughput, POST /v1/moderate)

- One image per request.
- Payload size distribution: **40 % small** (50 KB) · **40 % medium** (200 KB) · **20 % large** (500 KB).
- Payloads are pre-generated JPEG fixtures loaded into a k6 `SharedArray` to avoid
  per-VU encoding overhead skewing latency measurements.
- Think time: **0 ms** (open-loop via `ramping-arrival-rate`; arrivals are Poisson-like by construction, avoiding the coordinated-omission problem inherent in closed-loop VU models).

### Batch endpoint (10 % of throughput, POST /v1/moderate/batch)

- **8–16 images per request** (uniform random, mean ≈ 12).
- Same payload size distribution per image as the sync endpoint.
- Effective image throughput through the batch path at 300 RPS:
  10 % × 300 RPS × 12 images/req = **360 images/s**.

### Concurrency model

Open-loop (`ramping-arrival-rate`), not closed-loop (`ramping-vus`). This accurately
models real Poisson-like traffic and ensures that slow responses do not artificially
reduce offered load — a critical requirement for measuring queue-wait behaviour during
the spike phase.

---

## 4. Pass/Fail Criteria

Thresholds are evaluated over the **sustained phase** (30 min at 300 RPS) unless
the "Phase" column states otherwise. **Hard failures block deployment.**
**Soft failures create follow-up tickets** but do not block the release.

| Metric | Phase | Threshold | Failure class |
|---|---|---|---|
| p95 latency — sync endpoint | Sustained | **≤ 250 ms** | Hard |
| p99 latency — sync endpoint | Sustained | **≤ 500 ms** | Hard |
| HTTP 5xx error rate — sync | Sustained | **≤ 0.3 %** | Hard |
| p95 latency — sync endpoint | Spike hold (500 RPS) | **≤ 350 ms** | Hard |
| p99 latency — sync endpoint | Spike hold (500 RPS) | **≤ 500 ms** | Hard |
| HTTP 5xx error rate — sync | Spike hold (500 RPS) | **≤ 1.0 %** | Hard |
| 4th replica live | ≤ 120 s after spike ramp-up starts | ✓ (Kubernetes event) | Soft |
| Memory RSS per replica | Soak end vs. soak start | **Growth ≤ 15 %** | Soft |
| Open file descriptor count | Soak end vs. soak start | **Growth ≤ 5 %** | Soft |
| Redis p99 command latency | Sustained | **≤ 20 ms** | Soft |

**Unit note:** all latency thresholds are in **ms**; all rate thresholds are **percent of
total requests** to that endpoint; RPS values are requests-per-second throughout.

k6 threshold configuration (excerpt):

```javascript
thresholds: {
  'http_req_duration{scenario:sync}': [
    'p(95)<250',   // hard — blocks deploy
    'p(99)<500',   // hard
  ],
  'http_req_failed{scenario:sync}': ['rate<0.003'],
},
```

---

## 5. Bottleneck Checklist

Inspect all metrics live via Prometheus + Grafana during the test run. Scrape interval
≤ 10 s during spike and soak phases.

### Per application pod

| Metric | Normal target | Spike ceiling | Soak watch-for |
|---|---|---|---|
| `cpu_usage_percent` | ≤ 70 % | ≤ 95 % | Monotonic drift ↑ |
| `memory_rss_bytes` | Stable | Stable | Growth > 15 % vs. start |
| `open_file_descriptors` | Stable | Stable | Growth > 5 % vs. start |
| ONNX inference queue depth (custom metric) | 0 at steady state | Brief spikes ≤ 5 | Any non-zero growth during soak |
| Worker process count (supervisor) | Equal to 4 | Equal to 4 | Any drop triggers restart alert |

### Redis

- p99 command latency (`LATENCY HISTORY` or `redis_command_duration_seconds_p99`):
  target ≤ 20 ms; flag if ≥ 30 ms; stop test if ≥ 50 ms (Redis is off the critical path
  only if it stays fast — at 50 ms it consumes 40 % of the Redis budget and blows the SLO).
- Connected client count vs. `maxclients` — headroom of ≥ 20 % required.
- Eviction rate — must be **0**; any eviction indicates under-provisioned Redis memory.

### Load balancer

- Active connection count per backend pod — should be roughly even; a 2× outlier
  signals an unhealthy pod not yet removed from rotation.
- LB-recorded backend response time — cross-check against k6 p95 measurements;
  a > 10 ms gap indicates network latency between LB and pods, not application latency.
- Reject / queue-shedding rate — any non-zero value during the sustained phase is
  a hard capacity signal; allowed only during the first 90 s of the spike while autoscaler
  is warming up.

### Host OS

- Swap usage — must be **zero**; any swap indicates memory pressure and OOM risk.
- `iowait %` — must be ≤ 5 %; elevated iowait implies unexpected disk I/O (ONNX model
  re-load from disk, unrotated logs, audit writes).
- TCP TIME_WAIT socket count — must not grow monotonically; growth indicates connection-
  pool misconfiguration causing excessive short-lived connections to Redis.

### Kubernetes / autoscaler

- HPA scaling event timestamps — verify the **4th pod is Running and Ready within
  120 s** of the spike ramp-up start; if not, investigate node-pool capacity or
  pod-scheduling anti-affinity rules.
- Pending pod count — if > 0 for more than 2 min, node capacity or scheduler
  constraints need attention before production launch.
- Pod restart count — any restart during the test is a soft-fail signal; more than
  2 restarts across all pods is a hard fail.

# Load Test Plan — Vision Moderation Service

## 1. Tool Choice

**Tool: k6**

k6 scripting is JavaScript-based, making it easy to model the 90/10 sync/batch
traffic split in a single script with separate virtual user groups. It has
built-in Prometheus remote-write support, so test metrics feed directly into
the same dashboards used for SLO burn-rate monitoring — no extra tooling needed.

---

## 2. Test Phases

| Phase | Duration | Target RPS | Notes |
|---|---|---|---|
| Warmup | 5 min | 50 RPS | Let JIT, connection pools, and Redis warm up. No pass/fail criteria applied. |
| Ramp | 10 min | 50 → 300 RPS | Linear increase. Watch for early saturation or latency inflection points. |
| Sustained peak | 30 min | 300 RPS | Primary measurement window. All pass/fail criteria applied here. |
| Spike | 5 min | 300 → 500 RPS (instant step) | Validates autoscaling response. Scale-out must complete within 90s. |
| Scale-down | 5 min | 500 → 300 RPS | Confirm graceful scale-in; no error burst during replica removal. |
| Soak | 60 min | 300 RPS | Catch memory leaks, connection pool exhaustion, and GC pressure over time. |

Total test duration: **~115 minutes**

---

## 3. Traffic Shape

**Sync vs batch ratio:** 90% of virtual users hit `POST /v1/moderate` (synchronous);
10% hit `POST /v1/moderate/batch`. This matches the stated production split.

**Payload size distribution:**

| Payload type | Share | Size |
|---|---|---|
| Small image (thumbnail) | 40% | ~50 KB |
| Medium image (standard upload) | 50% | ~200 KB |
| Large image (high-res) | 10% | ~800 KB |

Payloads are pre-generated and loaded from disk at test start to avoid
client-side CPU becoming a bottleneck during the run.

**Concurrency model:** k6 virtual users (VUs) are used in arrival-rate mode
(`open model`) so that RPS stays constant regardless of response latency.
This correctly simulates real traffic — a slow replica does not reduce
inbound request rate. Sync VU pool: 400 max. Batch VU pool: 50 max.

---

## 4. Pass/Fail Criteria

All thresholds apply to the **sustained peak phase (300 RPS, 30 min)** unless
noted otherwise. Warmup and ramp are excluded from measurement.

| Metric | Threshold | Fail condition |
|---|---|---|
| p95 end-to-end latency (sync, sustained) | ≤ 250 ms | Any 1-min window where p95 > 250 ms |
| p99 end-to-end latency (sync, sustained) | ≤ 400 ms | Any 1-min window where p99 > 400 ms |
| p95 end-to-end latency (sync, spike phase) | ≤ 400 ms | Exceeds 400 ms after autoscale completes (t+90s into spike) |
| Error rate (5xx + 429, sustained) | ≤ 0.3% | Exceeds 0.3% over any 5-min rolling window |
| Error rate (5xx + 429, spike phase) | ≤ 1.0% | Exceeds 1.0% during the 90s before scale-out completes |
| Batch endpoint p95 latency | ≤ 500 ms | Any 5-min window where p95 > 500 ms |
| Autoscale response (spike phase) | ≤ 90 s | New replicas not ready within 90s of spike start |
| Soak error rate | ≤ 0.1% | Exceeds 0.1% in final 30 min of soak phase |
| Soak p95 latency drift | ≤ 10% increase vs sustained peak | p95 at end of soak > 275 ms |

---

## 5. Bottleneck Checklist

Inspect the following on **each replica** throughout the test via Prometheus +
Grafana dashboards, scraped every 15 seconds:

**Compute:**
- GPU utilization % (target: < 80% at 300 RPS sustained; alert if > 90%)
- GPU memory used / total (180 MB model + batch buffer; alert if > 85% VRAM)
- CPU utilization % (pre/post-processing threads; alert if > 70%)
- Container memory RSS (alert if growing > 5% over the soak phase — indicates leak)

**Inference:**
- ONNX runtime inference latency histogram (p50, p95, p99 per replica)
- Batch queue depth (batch endpoint only; alert if queue > 32 items)

**Downstream — Redis:**
- Redis command latency p95 (target: ≤ 8 ms; alert if > 15 ms)
- Redis connection pool saturation (alert if wait queue > 0 for > 10s)
- Redis error rate (alert if > 0%)

**Network + load balancer:**
- Bytes in/out per replica (validate payload size assumptions)
- Active connections per replica (alert if > 500)
- Load balancer queue depth (alert if > 0 during sustained peak)

**Kubernetes / autoscaler:**
- HPA replica count over time (confirm scale-out during spike phase)
- Pod restart count (any restart during test = immediate investigation)
- Eviction events (alert if any occur during soak)
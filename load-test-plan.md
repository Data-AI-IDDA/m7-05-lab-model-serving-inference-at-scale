# Load Test Plan — Vision Moderation Service

## 1. Tool Choice

**Tool: k6** (Grafana k6 v0.50+)

k6 is chosen because it handles HTTP/1.1 and HTTP/2, supports scripted traffic shaping (ramping VUs, constant arrival rate executors), emits Prometheus-compatible metrics for live dashboards, and allows the 90/10 sync/batch split to be expressed as two separate scenario groups in a single script. It is also trivially runnable in CI (Docker image `grafana/k6`) without a persistent cluster.

---

## 2. Test Phases

All durations are wall-clock time. RPS figures refer to **arrival rate** (not concurrency).

| Phase | Duration | Target RPS | Notes |
|---|---|---|---|
| Warmup | 5 min | 30 RPS | Allow JIT compilation, Redis connection pool fill, GPU CUDA context load |
| Ramp-up | 10 min | 30 → 300 RPS | Linear ramp; 10 steps of +27 RPS per minute |
| Sustained peak | 30 min | 300 RPS | Primary measurement window for SLO validation |
| Spike | 5 min | 300 → 500 → 300 RPS | 2 min ramp to 500, hold 1 min, ramp back 2 min; validates autoscale |
| Soak | 60 min | 300 RPS | Detects memory leaks, connection pool exhaustion, GPU memory fragmentation |
| Cooldown | 5 min | 300 → 0 RPS | Graceful drain; verify no in-flight request errors on scale-down |

**Total test duration: ~115 minutes.**

---

## 3. Traffic Shape

**Sync vs batch ratio:** 90% of virtual users target `POST /v1/moderate/sync`; 10% target `POST /v1/moderate/batch`. In k6 this is implemented as two named scenarios with `weight` parameters on a shared constant-arrival-rate executor.

**Payload size distribution (sync endpoint):**

| Payload | Distribution | Size |
|---|---|---|
| Small JPEG (thumbnail) | 40% | 50–80 KB |
| Medium JPEG (standard photo) | 45% | 150–300 KB |
| Large PNG (high-res) | 15% | 500 KB–1 MB |

Payloads are sampled randomly from a pre-generated corpus of 1,000 images to avoid CDN/cache effects.

**Batch endpoint:** Each batch request contains 8–32 images drawn from the same corpus. Batch size is uniformly distributed in that range.

**Concurrency model:** k6 `constant-arrival-rate` executor with `preAllocatedVUs: 200` and `maxVUs: 500`. This decouples VU count from RPS and correctly models an open system (new requests arrive regardless of outstanding responses), which reflects real partner behavior.

**Authentication:** Bearer token injected via k6 environment variable; tokens rotate every 10 minutes to avoid token-cache skew affecting latency.

---

## 4. Pass/Fail Criteria

A test run **passes** only if all of the following hold simultaneously over the 30-minute sustained-peak window:

| Metric | Threshold | Measured at |
|---|---|---|
| p95 end-to-end latency (sync) | ≤ 250 ms | Load balancer access log |
| p99 end-to-end latency (sync) | ≤ 500 ms | Load balancer access log |
| p95 end-to-end latency (batch) | ≤ 2,000 ms | Load balancer access log |
| HTTP 5xx error rate | ≤ 0.5% of all requests | Load balancer access log |
| HTTP 429 (rate-limit) rate | ≤ 1% of all requests | Application metric |
| Throughput achieved | ≥ 295 RPS (sustained) | k6 http_reqs/s |
| Spike p95 latency (sync) | ≤ 350 ms | During 5-min spike window |
| Soak memory growth per replica | ≤ 5% over 60 min | Kubernetes metrics-server |

If any threshold is breached, the run is marked **FAIL** and the threshold that was breached is reported in the CI artifact.

---

## 5. Bottleneck Checklist

Inspect the following on **each replica** during the sustained-peak and spike phases:

**Compute**
- CPU utilization (`kubectl top pod`): expected < 40% on GPU nodes (pre/post-processing is CPU-bound); alert if > 70%
- GPU utilization (`nvidia-smi dmon -s u`): expected 60–75%; if > 90%, batching is saturated
- GPU memory usage: expected ~2 GB of 16 GB T4; flag if > 8 GB (possible leak or oversized batch)

**Memory**
- Container RSS (`/proc/meminfo` or cAdvisor): flag if growing > 5% over the soak window
- Python heap (if serving with TorchServe/ONNX Runtime Python): enable `tracemalloc` snapshot at t=0 and t=60 min

**Networking / Downstream**
- Redis p95 latency per replica (RedisInsight or `INFO latency`): expected ≤ 10 ms; flag if > 20 ms
- Redis connection pool exhaustion (`POOL_WAIT` metric): should be 0
- Outbound connection queue to load balancer: flag if TCP `SYN_SENT` count > 50

**Application-level**
- Model inference p99 (internal timer): expected ≤ 35 ms; if > 50 ms, GPU context-switching or thermal throttling suspected
- Batch queue depth (custom metric): expected < 10 items; if > 50, max-wait window may need tuning
- Dynamic batching actual batch size distribution: confirm median batch size ≥ 2 during spike (GPU coalescing is working)

**Infrastructure**
- Kubernetes scheduler latency: new pods should reach `Running` within 90 s during HPA scale-out
- Node GPU driver errors (`dmesg | grep -i xid`): any XID error = immediate test abort

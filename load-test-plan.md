# Load Test Plan — Vision Moderation Service

## 1. Tool Choice

**Grafana k6** — chosen because it natively supports HTTP/1.1 and HTTP/2 with fine-grained latency histograms, has built-in threshold assertions (pass/fail in CI), and exports metrics directly to Prometheus/Grafana for real-time dashboarding alongside our production monitoring stack. Its JavaScript-based scripting makes it easy to model the two traffic shapes (sync + batch) within a single test script.

---

## 2. Test Phases

| Phase | Duration | Target RPS | Purpose |
|---|---|---|---|
| **Warmup** | 2 min | 50 → 100 (linear ramp) | Warm JIT, GPU kernels, connection pools, Redis connections. Verify baseline health. |
| **Ramp to sustained** | 3 min | 100 → 300 (linear ramp) | Gradually load the system; watch for early bottlenecks. |
| **Sustained peak** | 10 min | 300 RPS (constant) | Validate steady-state performance under the contracted sustained load. |
| **Spike** | 5 min | 500 RPS (step jump) | Simulate the documented 5-minute burst; validate autoscaler or warm-standby response. |
| **Recovery** | 3 min | 500 → 300 (step down) | Confirm the system recovers to baseline latency after the spike. |
| **Soak** | 30 min | 300 RPS (constant) | Detect memory leaks, GPU memory fragmentation, connection-pool exhaustion, or GC pauses. |
| **Cooldown** | 2 min | 300 → 0 (linear ramp-down) | Graceful drain; verify no request failures during scale-down. |

**Total test duration: ~55 minutes.**

---

## 3. Traffic Shape

| Parameter | Value |
|---|---|
| **Sync : Batch ratio** | 90 % synchronous `/v1/predict` : 10 % batch `/v1/predict/batch` |
| **Sync payload** | Single JPEG image, size drawn from a distribution: 80 % ≈ 200 KB, 15 % ≈ 800 KB, 5 % ≈ 2 MB (simulates phone uploads, DSLR, high-res) |
| **Batch payload** | 4–8 images per request (uniform random), same size distribution per image |
| **Concurrency model** | k6 "constant-arrival-rate" executor — controls the exact RPS independent of response time, so slow responses don't reduce load (open model). VUs auto-scaled by k6 to sustain the target rate. |
| **Think time** | None (worst-case: no pauses between requests from the same VU) |
| **Test images** | 50 pre-selected images covering all moderation classes (safe, nudity, violence, hate-symbols, spam-text) to exercise all model branches |

---

## 4. Pass / Fail Criteria

All criteria are evaluated automatically by k6 `thresholds` at the end of the run:

| Metric | Threshold | Verdict |
|---|---|---|
| **Sync p95 latency** | ≤ 250 ms | FAIL if exceeded during sustained-peak or soak phases |
| **Sync p99 latency** | ≤ 500 ms | FAIL if exceeded during sustained-peak or soak phases |
| **Sync error rate** (HTTP 5xx + timeouts) | ≤ 0.1 % | FAIL if exceeded in any phase |
| **Batch p95 latency** | ≤ 2,000 ms | FAIL if exceeded during sustained-peak or soak phases |
| **Batch error rate** | ≤ 0.5 % | FAIL if exceeded in any phase |
| **Spike sync p95 latency** | ≤ 400 ms | FAIL — allows some degradation but must stay under SLA's 500 ms |
| **Spike sync error rate** | ≤ 0.5 % | FAIL if exceeded during the 5-min spike window |
| **Recovery latency** | Sync p95 returns to ≤ 250 ms within 60 s of spike end | FAIL if not met |

---

## 5. Bottleneck Checklist

During the test, the following metrics will be monitored **per replica** via Prometheus + Grafana dashboards:

| What to Inspect | Tool / Source | Red Flag |
|---|---|---|
| **CPU utilization** | Node exporter / cAdvisor | > 80 % sustained on any pod (pre/post-processing bottleneck) |
| **GPU utilization** | DCGM exporter (`DCGM_FI_DEV_GPU_UTIL`) | < 50 % (under-utilized → batching opportunity) or > 95 % (saturated → add replicas) |
| **GPU memory** | DCGM exporter (`DCGM_FI_DEV_FB_USED`) | Creeping growth during soak → memory leak in model runtime |
| **Pod memory (RSS)** | cAdvisor | Monotonic increase during soak → application-level memory leak |
| **Redis latency (p95)** | Redis Slow Log / application histogram | > 15 ms → connection-pool exhaustion or Redis CPU saturation |
| **Redis connection count** | Redis `INFO clients` | Approaching `maxclients` → pool misconfiguration |
| **HTTP request queue depth** | Application metric (e.g. Uvicorn backlog) | > 50 queued requests → replica under-provisioned |
| **Pod restart count** | Kubernetes events | Any OOMKill or CrashLoopBackOff during test → sizing issue |
| **HPA scaling events** | `kubectl get hpa` / Kubernetes events | Scaling too slow (> 90 s to add replica) or flapping (rapid scale-up/down cycles) |
| **Network I/O** | Node exporter (`node_network_*`) | Approaching NIC bandwidth limit (unlikely but checked for large batch payloads) |

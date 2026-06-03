# Load Test Plan — Vision Moderation Service

## 1. Tool Choice

### Selected Tool: k6

k6 is selected because it provides:

* strong support for HTTP API load generation,
* configurable traffic stages and thresholds,
* lightweight distributed execution,
* built-in percentile reporting suitable for SLO validation.

It is also easy to integrate into CI/CD pipelines for repeatable performance validation.

---

## 2. Test Phases

| Phase          | Duration | Purpose                                                       |
| -------------- | -------: | ------------------------------------------------------------- |
| Warmup         |   10 min | Load model weights into GPU memory and stabilize caches       |
| Ramp-up        |   15 min | Gradually increase traffic from 0 → 300 RPS                   |
| Sustained peak |   30 min | Hold steady 300 RPS production-equivalent traffic             |
| Spike test     |    5 min | Increase to 500 RPS burst traffic                             |
| Recovery       |   10 min | Observe autoscaling recovery and queue drain                  |
| Soak test      |      4 h | Detect memory leaks, GPU fragmentation, and Redis degradation |

### Ramp Profile

* 0–100 RPS over 5 min
* 100–300 RPS over next 10 min
* sudden spike to 500 RPS for 5 min
* return to 300 RPS baseline

---

## 3. Traffic Shape

### Request Mix

| Endpoint Type         | Traffic Share |
| --------------------- | ------------: |
| Synchronous inference |           90% |
| Batch endpoint        |           10% |

### Payload Distribution

| Payload Size         | Share |
| -------------------- | ----: |
| Small (<250 KB)      |   50% |
| Medium (250 KB–1 MB) |   40% |
| Large (1–5 MB)       |   10% |

### Concurrency Model

The test will use open-model traffic generation to maintain fixed RPS regardless of response time fluctuations.

Batch endpoint requests will contain:

* 4–16 images per request,
* realistic upload intervals,
* randomized payload sizes.

Synchronous traffic will simulate independent client uploads with randomized arrival timing.

---

## 4. Pass/Fail Criteria

The deployment passes only if ALL criteria are met.

| Metric                              | Threshold           |
| ----------------------------------- | ------------------- |
| Synchronous p95 latency             | ≤ 250 ms            |
| Synchronous p99 latency             | ≤ 400 ms            |
| Partner rolling-hour p95 equivalent | ≤ 500 ms            |
| HTTP 5xx error rate                 | < 0.1%              |
| Availability during test            | ≥ 99.9%             |
| Redis p95 latency                   | ≤ 20 ms             |
| Queue wait time                     | ≤ 50 ms             |
| GPU utilization                     | < 90% sustained     |
| Autoscaling stabilization           | < 2 min after spike |

Failure of any single threshold constitutes a failed test run.

---

## 5. Bottleneck Checklist

During the test, inspect the following metrics on every replica:

### Application Metrics

* request throughput (RPS)
* p50 / p95 / p99 latency
* queue wait time
* batch formation delay
* HTTP status distribution

### System Metrics

* CPU utilization
* memory usage
* network throughput
* file descriptor counts
* container restart events

### GPU Metrics

* GPU utilization
* GPU memory usage
* inference queue depth
* CUDA memory fragmentation
* thermal throttling indicators

### Downstream Dependencies

* Redis latency (p50/p95/p99)
* Redis connection pool saturation
* ingress gateway latency
* autoscaler decision lag

### Operational Validation

* replica startup time
* image pull latency
* health-check success rate
* log ingestion stability
* tracing pipeline overhead

# Load Test Plan

## 1. Tool Choice

### k6

k6 is selected because it supports controlled request-rate testing, percentile latency measurement, threshold assertions, and realistic workload generation. It is widely used for API performance validation and integrates well with CI/CD pipelines.

---

## 2. Test Phases

| Phase | Duration | Purpose |
|----------|----------:|----------|
| Warmup | 10 min | Populate caches and stabilize runtime |
| Ramp-Up | 15 min | Gradually increase load to target |
| Sustained Load | 30 min | Validate steady-state behavior at 300 RPS |
| Spike Test | 5 min | Validate operation at 500 RPS |
| Soak Test | 4 hr | Detect memory leaks and long-term degradation |

---

## 3. Traffic Shape

### Endpoint Mix

| Endpoint | Share |
|----------|----------:|
| Synchronous | 90% |
| Batch | 10% |

### Payload Distribution

| Payload Size | Share |
|----------|----------:|
| Small (<500 KB) | 50% |
| Medium (500 KB–2 MB) | 40% |
| Large (2–5 MB) | 10% |

### Concurrency Model

Open workload model using fixed request arrival rates.

Target rates:

- Sustained traffic: 300 RPS
- Spike traffic: 500 RPS

This reflects real-world user traffic more accurately than a closed-user model.

---

## 4. Pass / Fail Criteria

### Sustained Load (300 RPS)

| Metric | Threshold |
|----------|----------|
| p95 Latency | ≤ 250 ms |
| p99 Latency | ≤ 500 ms |
| Error Rate | < 0.5% |
| Availability | ≥ 99.9% |

### Spike Load (500 RPS)

| Metric | Threshold |
|----------|----------|
| p95 Latency | ≤ 350 ms |
| p99 Latency | ≤ 600 ms |
| Error Rate | < 1% |
| Availability | ≥ 99.5% |

### Soak Test

| Metric | Threshold |
|----------|----------|
| Memory Growth | < 10% |
| OOM Events | 0 |
| Container Restarts | 0 |
| Latency Drift | < 20% |

Any threshold violation constitutes a failed test.

---

## 5. Bottleneck Checklist

During testing, monitor the following metrics on every replica:

### Compute

- CPU utilization
- Memory utilization
- GPU utilization
- GPU memory consumption

### Application

- Request throughput
- Queue depth
- Request backlog
- Thread pool saturation
- Container restart count

### Latency

- p50 latency
- p95 latency
- p99 latency

### Dependencies

- Redis p95 latency
- Redis error rate
- Redis connection pool utilization

### Infrastructure

- Network throughput
- Load balancer response codes
- Autoscaling events

The service is considered production-ready only if all pass criteria are met without sustained resource saturation.
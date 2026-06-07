# Load Test Plan — Vision Moderation Service

## Tool Choice

### Selected Tool: k6

k6 is selected because it provides:

* reliable constant-arrival-rate traffic generation
* strong percentile latency reporting
* easy scripting for mixed traffic patterns

It is well suited for API-oriented performance and soak testing.

---

# Test Phases

| Phase                |   Duration | Description                                                |
| -------------------- | ---------: | ---------------------------------------------------------- |
| Warmup               | 10 minutes | Gradually initialize caches, GPU memory, Redis connections |
| Ramp-up              | 15 minutes | Increase traffic from 50 RPS → 300 RPS                     |
| Sustained Peak       | 30 minutes | Hold steady at 300 RPS                                     |
| Spike Simulation     |  5 minutes | Burst to 500 RPS                                           |
| Recovery Observation | 10 minutes | Return to 300 RPS and monitor stabilization                |
| Soak Test            |    4 hours | Continuous sustained traffic at 250–300 RPS                |

---

# Traffic Shape

## Endpoint Mix

| Endpoint Type                   | Traffic Share |
| ------------------------------- | ------------: |
| Synchronous moderation endpoint |           90% |
| Batch moderation endpoint       |           10% |

---

## Payload Distribution

| Payload Size                  | Share |
| ----------------------------- | ----: |
| Small images (<250 KB)        |   50% |
| Medium images (250 KB – 1 MB) |   40% |
| Large images (1 MB – 5 MB)    |   10% |

This distribution approximates realistic production upload behavior.

---

## Concurrency Model

Traffic generation will use:

* constant arrival rate
* open workload model

Reasoning:

* production systems receive independently arriving requests
* closed-loop models underestimate queueing effects

Target concurrency:

* adjusted dynamically to sustain desired RPS

---

# Pass / Fail Criteria

## Latency Targets

| Metric      | Threshold |
| ----------- | --------: |
| p50 latency |  ≤ 100 ms |
| p95 latency |  ≤ 250 ms |
| p99 latency |  ≤ 500 ms |

---

## Reliability Targets

| Metric            | Threshold |
| ----------------- | --------: |
| HTTP error rate   |    < 0.5% |
| 5xx response rate |    < 0.1% |
| Timeout rate      |    < 0.1% |

---

## Resource Targets

| Metric             |       Threshold |
| ------------------ | --------------: |
| CPU utilization    | < 75% sustained |
| GPU utilization    | < 85% sustained |
| Memory utilization |           < 80% |
| Redis p95 latency  |         < 15 ms |

---

# Bottleneck Checklist

During the test, the following metrics will be inspected per replica:

## Application Metrics

* request throughput
* queue wait time
* batch formation delay
* p50/p95/p99 latency
* error-rate distribution

## Infrastructure Metrics

* CPU utilization
* memory usage
* GPU utilization
* GPU memory pressure
* disk I/O spikes
* network saturation

## Dependency Metrics

* Redis latency
* Redis timeout rate
* connection pool saturation

## Autoscaling Metrics

* scale-up delay
* replica startup time
* load balancer rebalance time

---

# Success Criteria

The service passes the load test if:

* all latency SLOs remain within thresholds
* error budgets are preserved
* no sustained resource saturation occurs
* autoscaling stabilizes within 2 minutes after spike onset
* the system fully recovers within 5 minutes after spike traffic ends

# Load Test Plan

## 1. Tool Choice

I will use **k6** because it is easy to configure, supports different traffic patterns, and provides detailed latency and throughput metrics.

---

## 2. Test Phases

| Phase          | Duration | Traffic      |
| -------------- | -------- | ------------ |
| Warmup         | 5 min    | 50 RPS       |
| Ramp Up        | 10 min   | 50 → 300 RPS |
| Sustained Peak | 15 min   | 300 RPS      |
| Spike Test     | 5 min    | 500 RPS      |
| Soak Test      | 60 min   | 300 RPS      |

---

## 3. Traffic Shape

* 90% synchronous requests
* 10% batch requests
* Image sizes distributed between 1 MB and 5 MB
* Constant arrival rate model to simulate real production traffic

---

## 4. Pass / Fail Criteria

The test passes if:

* p95 latency ≤ 250 ms
* p99 latency ≤ 500 ms
* Error rate ≤ 0.5%
* Availability ≥ 99.9%
* No service crashes during soak testing

The test fails if any of these thresholds are exceeded.

---

## 5. Bottleneck Checklist

During the test I will monitor:

* CPU utilization
* Memory usage
* GPU utilization
* Redis p95 latency
* Request queue length
* Network throughput
* Replica count and autoscaling behavior
* Error rate and response times

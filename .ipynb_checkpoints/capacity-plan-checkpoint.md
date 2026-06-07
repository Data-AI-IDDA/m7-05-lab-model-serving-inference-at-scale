# Capacity Plan — Vision Moderation Service

## 1. Latency Budget Breakdown

Target synchronous endpoint p95 latency budget: **250 ms**

| Stage                         | Budget (ms) | Notes                                            |
| ----------------------------- | ----------: | ------------------------------------------------ |
| Network in                    |           5 | Client → load balancer → service                 |
| Auth + routing                |           5 | API gateway auth, routing, request validation    |
| Payload parse                 |           8 | JSON decode + image metadata parsing             |
| Feature lookup (Redis)        |          12 | Redis p95 is ~8 ms; allocating buffer            |
| Pre-processing                |          20 | Image normalization, resize, tensor conversion   |
| Model inference               |          60 | GPU inference target; observed median ~22 ms     |
| Post-processing               |          12 | Thresholding, label mapping, response formatting |
| Serialization                 |           5 | JSON encoding                                    |
| Network out                   |           5 | Response transmission                            |
| Queueing + scheduler overhead |          18 | Kernel scheduling, batching coordination         |
| Headroom                      |         100 | Protects p95 under burst traffic                 |
| **Total**                     |     **250** |                                                  |

### Notes

The largest uncertainty under production load is queueing delay and contention during burst traffic.
A large explicit headroom allocation is therefore reserved to absorb:

* temporary autoscaling lag
* Redis jitter
* GPU scheduling variance
* noisy-neighbor effects
* short-lived traffic spikes

Without headroom, p95 latency tends to collapse rapidly once utilization exceeds ~70%.

---

# 2. CPU vs GPU Decision

## Decision: GPU-based serving

The GPU path is selected because it delivers significantly higher throughput-per-dollar while comfortably meeting the p95 latency target.

### Throughput Estimate

Observed model inference times:

* CPU: ~75 ms median inference
* T4 GPU: ~22 ms median inference

Approximate per-replica throughput:

### CPU Replica

Assuming:

* 75 ms inference
* ~40 ms additional overhead
* effective ~115 ms/request

Approximate throughput:

1 / 0.115 ≈ 8.7 RPS per worker core

A practical CPU replica with 8 vCPUs sustains roughly:

~55–65 RPS at safe utilization

### GPU Replica (T4)

Assuming:

* 22 ms inference
* batching enabled
* total effective latency ~55–70 ms

Approximate throughput:

~120–150 RPS per GPU replica

---

## Monthly Cost Comparison

### CPU Option

Example instance:

* AWS c6i.2xlarge
* ~8 vCPU
* Approx. $0.34/hour

Monthly:

0.34 × 24 × 30 ≈ $245/month per replica

Required replicas for 500 RPS with headroom:

* ~10 replicas

Estimated monthly total:

~$2,450/month

However, CPU utilization during spikes would approach unsafe levels, increasing p99 latency risk substantially.

---

### GPU Option

Example instance:

* AWS g4dn.xlarge (T4 GPU)
* Approx. $0.53/hour

Monthly:

0.53 × 24 × 30 ≈ $382/month per replica

Required replicas:

* ~5 replicas

Estimated monthly total:

~$1,910/month

The GPU solution is both:

* cheaper at target throughput
* significantly safer for p95/p99 latency stability

---

## Pricing Source

Reference pricing:

* AWS EC2 On-Demand pricing
* https://aws.amazon.com/ec2/pricing/on-demand/

Values are approximate and intentionally rounded.

---

# 3. Replica Sizing

Target utilization ceiling: **70%**

30% headroom is included in all calculations.

| Scenario           | Target RPS | Estimated Per-Replica Throughput | Raw Replicas Needed | Replicas w/ 30% Headroom | Estimated Monthly Cost |
| ------------------ | ---------: | -------------------------------: | ------------------: | -----------------------: | ---------------------: |
| Sustained traffic  |        300 |                          130 RPS |                   3 |                        4 |                ~$1,528 |
| Peak spike traffic |        500 |                          130 RPS |                   4 |                        5 |                ~$1,910 |

---

## Scaling Strategy

### Sustained Traffic

The service will run:

* 4 warm GPU replicas continuously

This keeps average utilization below 70%, preserving tail latency stability.

### Spike Handling

5-minute spikes to 500 RPS will be handled via:

* Kubernetes HPA autoscaling
* one permanently warm spare replica

Reasoning:

* cold GPU startup can take multiple minutes
* relying entirely on reactive autoscaling risks p99 collapse

Therefore:

* 1 warm overprovisioned replica is maintained
* autoscaling adds additional replicas only during prolonged spikes

Queue shedding will activate if:

* queue wait exceeds 120 ms
* or GPU utilization exceeds 90% sustained

In those cases:

* low-priority requests receive 429 responses
* protecting latency SLOs for critical traffic

---

# 4. Batching Decision

## Dynamic Batching: Enabled

Dynamic batching will be enabled because GPU inference throughput improves substantially when requests are coalesced into small batches.

Configuration:

* Maximum batch size: 8
* Maximum batch wait window: 10 ms

This configuration is intentionally conservative to protect the synchronous endpoint latency budget.

---

The synchronous endpoint owns 90% of traffic and has a strict p95 target of 250 ms. Large batching windows would improve throughput but introduce queueing delay variance, directly harming p95 and p99 latency.

A 10 ms maximum wait window is small relative to the overall latency budget while still allowing meaningful request coalescing during peak load.

Batch size 8 is chosen because:

* it improves GPU utilization materially
* avoids GPU memory pressure
* keeps tail latency stable
* minimizes batch imbalance effects

The partner batch endpoint may internally use larger asynchronous batches because its latency sensitivity is lower than the synchronous API.

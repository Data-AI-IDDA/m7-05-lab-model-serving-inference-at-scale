# Capacity Plan — Vision Moderation Service

## 1. Latency Budget Breakdown

Target: p95 ≤ 250 ms for synchronous requests

| Stage | Budget (ms) | Notes |
|---------|---------:|---------|
| Network In | 5 | Client → service |
| Auth + Routing | 5 | API gateway + auth checks |
| Payload Parse | 5 | Request validation/deserialization |
| Feature Lookup (Redis) | 12 | Observed p95 ≈ 8 ms, allow margin |
| Pre-processing | 20 | Image transforms and normalization |
| Model Inference | 80 | T4 GPU target under load |
| Post-processing | 15 | Thresholding and moderation logic |
| Serialization | 3 | JSON encoding |
| Network Out | 5 | Response transmission |
| Headroom | 100 | Queueing, scheduling, GC, burst absorption |
| **Total** | **250** | |

### Budget rationale

Known processing time without contention:

- Redis p95 ≈ 8 ms
- Pre/Post ≈ 15 ms combined
- Network ≈ 10 ms combined
- GPU inference ≈ 22 ms median

Nominal path ≈ 55–65 ms.

Allocating 150 ms to required work and 100 ms to queueing/headroom provides sufficient protection against burst traffic and transient resource contention while maintaining the 250 ms p95 objective.

---

## 2. CPU vs GPU Decision

### Decision: GPU (NVIDIA T4)

The model requires approximately 75 ms inference time on a single CPU core but only 22 ms on a T4 GPU. At the target traffic levels, CPU serving would require many replicas to meet throughput and latency objectives.

Per-replica throughput estimate:

- CPU replica (4 vCPU):
  - 75 ms/core inference
  - ~13.3 RPS/core
  - ~53 RPS/replica theoretical
  - ~40 RPS usable at 75% utilization

- GPU replica (T4):
  - 22 ms inference
  - ~45 RPS single-stream equivalent
  - Dynamic batching improves utilization
  - Conservatively estimate 100 RPS usable per replica

Approximate on-demand pricing:

| Configuration | Monthly Cost |
|--------------|-------------:|
| 4 vCPU CPU instance (~$0.17/hr) | ~$124/month |
| T4 GPU instance (~$0.55/hr) | ~$401/month |

Sources: AWS g4dn.xlarge and comparable general-purpose cloud instances (public on-demand pricing).

Although a GPU instance is roughly 3× more expensive than a small CPU instance, the throughput increase is more than 2× and significantly improves latency margin. GPU serving requires fewer replicas and provides better protection against p95 latency regressions during spikes.

---

## 3. Replica Sizing

### Assumptions

- GPU deployment
- Usable throughput per replica = 100 RPS
- Maintain 30% spare capacity
- Effective target utilization = 70%

Formula:

Required replicas = ceil(Target RPS / (Per-replica RPS × 0.70))

| Scenario | Target RPS | Per-Replica Throughput | Replicas Required | Monthly Cost |
|-----------|----------:|----------------------:|-----------------:|-------------:|
| Sustained Traffic | 300 | 100 RPS | 5 | ~$2,005 |
| Spike Traffic | 500 | 100 RPS | 8 | ~$3,208 |

### Scaling Strategy

Normal operation will run with 5 warm replicas.

Traffic spikes to 500 RPS will be handled using horizontal pod autoscaling with pre-warmed GPU nodes. Autoscaling triggers at 65–70% utilization and scales to 8 replicas before saturation occurs.

This remains within the $4,000/month serving budget while maintaining latency targets.

---

## 4. Batching Decision

### Dynamic Batching: Enabled

Configuration:

- Max batch size: 8
- Max wait window: 10 ms

The model inference stage is the dominant compute cost. Dynamic batching improves GPU utilization and increases throughput by amortizing framework overhead across multiple requests. At 300–500 RPS, arrival rates are high enough that batches of 4–8 requests will form naturally without introducing significant queueing delay.

The wait window is capped at 10 ms to protect the synchronous endpoint's 250 ms p95 objective. Even under light load, the additional batching delay remains a small fraction of the latency budget. During peak periods, batching is expected to reduce GPU contention and improve tail latency. Batch endpoint traffic (10% of total) benefits naturally from larger batches, while synchronous traffic remains protected by the short wait threshold.
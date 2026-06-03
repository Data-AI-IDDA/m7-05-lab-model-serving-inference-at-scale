# Capacity Plan — Vision Moderation Service

## 1. Latency Budget Breakdown

Target: synchronous endpoint p95 ≤ 250 ms

| Stage                         | Budget (ms) | Notes                                 |
| ----------------------------- | ----------: | ------------------------------------- |
| Network in                    |           5 | TLS + ingress overhead                |
| Auth + routing                |           5 | API gateway + auth middleware         |
| Payload parse                 |           5 | JSON decode + validation              |
| Feature lookup (Redis)        |          12 | Given p95 ≈ 8 ms, padded for variance |
| Pre-processing                |          10 | Image normalization + transforms      |
| Model inference               |          40 | GPU inference on T4                   |
| Post-processing               |           5 | Thresholding + label formatting       |
| Serialization                 |           3 | JSON encode                           |
| Network out                   |           5 | Response transfer                     |
| Queueing / scheduler overhead |          20 | Kernel scheduling + batching overhead |
| Observability overhead        |           5 | Metrics + tracing                     |
| **Headroom**                  |     **135** | Failure margin + burst tolerance      |
| **Total**                     |     **250** |                                       |

### Notes

The measured median GPU inference latency is ~22 ms on a T4 GPU. A 40 ms allocation leaves room for p95 tail latency inflation during sustained load and brief contention periods.

The largest allocation is intentional headroom (135 ms). This protects the service from transient spikes, noisy neighbors, Redis jitter, autoscaling delays, and queue buildup during burst traffic. Since the partner SLA includes refund penalties tied to rolling-hour p95 latency, maintaining generous latency margin is preferable to operating near saturation.

---

## 2. CPU vs GPU Decision

### Decision: GPU Serving (NVIDIA T4)

The service should use GPU-backed replicas rather than CPU-only replicas.

A single CPU core performs inference in ~75 ms median. Even with 8 effective serving cores, practical throughput after overhead is roughly:

* ~10–12 RPS per core
* ~80–100 RPS per CPU replica under safe utilization

By contrast, T4 GPU inference is ~22 ms median. Conservatively allocating 40 ms p95 inference time gives approximately:

* ~25 RPS per concurrent inference stream
* ~120–160 RPS practical throughput per GPU replica

Estimated monthly pricing (on-demand cloud pricing, rounded):

| Instance Type   | Approx Monthly Cost | Estimated Safe Throughput |
| --------------- | ------------------: | ------------------------: |
| CPU VM (8 vCPU) |         ~$220/month |                   ~90 RPS |
| T4 GPU VM       |         ~$650/month |                  ~140 RPS |

Meeting 500 RPS spikes with CPU replicas would require approximately 8–9 replicas after headroom, costing roughly $1,800–$2,000/month while consuming significantly more operational overhead and producing worse latency consistency.

GPU replicas achieve lower latency variance, fewer total replicas, better batching efficiency, and simpler autoscaling behavior while remaining within the $4,000/month serving budget.

Reference pricing sources:

* AWS g4dn.xlarge
* GCP NVIDIA T4 standard instances
* Azure NC-series equivalents

---

## 3. Replica Sizing

### Assumptions

* Target utilization: 70%
* Per-GPU replica safe throughput: 140 RPS
* 30% spare capacity required

| Scenario          | Target RPS | Effective Capacity Needed (with 30% headroom) | Per-Replica Throughput | Replicas Needed | Estimated Monthly Cost |
| ----------------- | ---------: | --------------------------------------------: | ---------------------: | --------------: | ---------------------: |
| Sustained traffic |        300 |                                           390 |                140 RPS |               3 |                ~$1,950 |
| Spike traffic     |        500 |                                           650 |                140 RPS |               5 |                ~$3,250 |

### Scaling Strategy

The baseline deployment will maintain 3 warm replicas continuously.

Spike handling will use autoscaling to 5 replicas with:

* warm GPU image caching,
* minimum replica prewarming,
* queue-aware scale triggers.

A small request queue is acceptable during scale-out, but queue wait time must remain within the latency headroom budget.

Queue shedding will activate only if:

* queue wait exceeds 100 ms, or
* GPU utilization remains >90% for multiple minutes.

---

## 4. Batching Decision

Dynamic batching should be enabled for both synchronous and batch endpoints.

For synchronous traffic, batching improves GPU utilization and reduces inference overhead amortization. However, aggressive batching would risk violating the 250 ms p95 latency target. Therefore the batching policy should remain conservative:

* max batch size: 8
* max wait window: 10 ms

A 10 ms wait window fits safely inside the latency budget while still allowing enough request coalescing during high load. Under sustained 300–500 RPS traffic, requests arrive frequently enough that batches of 4–8 should form naturally without meaningful queue delay.

The dedicated batch endpoint can tolerate larger batch sizes because it is asynchronous from the client perspective and represents only 10% of traffic. Internally, the service may allow larger microbatches (for example 16–32 images) when processing partner uploads, provided those requests are isolated from synchronous latency-sensitive traffic pools.

Dynamic batching is particularly valuable on GPUs because it increases throughput efficiency without linearly increasing inference latency. This reduces cost-per-request and allows the service to remain within the monthly compute budget while maintaining SLA compliance.

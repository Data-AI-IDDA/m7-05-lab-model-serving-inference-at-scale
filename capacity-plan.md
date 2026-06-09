# Capacity Plan — Vision Moderation Service

## 1. Latency budget breakdown

The target p95 latency is **250 ms**. We are using **GPU-based inference (AWS G4dn)** to maximize headroom and handle spikes efficiently.

| Stage | Budget (ms) | Notes |
|---|---|---|
| Network in | 5 | Estimated |
| Auth + routing | 5 | Estimated |
| Payload parse | 5 | Estimated |
| Feature lookup (Redis) | 8 | Operational fact (p95) |
| Pre-processing | 10 | Part of 15ms CPU processing fact |
| Model inference | 45 | GPU (T4) p95 estimate (including batching overhead) |
| Post-processing | 5 | Part of 15ms CPU processing fact |
| Serialization | 5 | Estimated |
| Network out | 5 | Estimated |
| **Headroom** | **157** | Buffer for queueing, GC, and network jitter |
| **Total** | **250** | |

**Show your work:**
Sum of estimated stages = 5 + 5 + 5 + 8 + 10 + 45 + 5 + 5 + 5 = 93 ms.
Headroom = 250 ms (Budget) - 93 ms (Estimated) = 157 ms.

## 2. CPU vs GPU decision

**Decision: GPU (AWS g4dn.xlarge)**

**Justification:**
A single T4 GPU provides a median inference time of 22ms, compared to 75ms on CPU. Even with dynamic batching overhead, GPU p95 inference stays under 45ms, leaving massive headroom (~157ms) to absorb spikes or downstream latency jitter. At 300 RPS, we only need 4 GPU replicas (including headroom) vs ~26 CPU replicas, significantly reducing orchestration complexity. Using AWS G4dn.xlarge ($0.526/hr), the sustained cost is ~$1,536/month, well within the $4,000 budget.

*Source: [AWS On-Demand Pricing (US East N. Virginia)](https://aws.amazon.com/ec2/pricing/on-demand/)*

## 3. Replica sizing

We assume a per-replica throughput of **100 RPS** using dynamic batching on the T4 GPU.

| Case | Target RPS | Per-Replica Throughput | Replicas Needed (30% Headroom) | Monthly Cost Estimate |
|---|---|---|---|---|
| Sustained | 300 | 100 RPS | 4 | ~$1,536 |
| Spike | 500 | 100 RPS | 7 | ~$2,688 |

**Scaling Strategy:** We will meet the spike via **autoscaling**. We will maintain a baseline of 4 replicas and scale out to 7 based on CPU/GPU utilization and request rate. The 30% headroom ensures we can handle the initial ramp-up while new replicas are being provisioned.

## 4. Batching decision

We will enable **dynamic batching** for both endpoints. For the synchronous endpoint, batching is essential to achieve the 100 RPS per-replica throughput on the GPU. We will set a `max_batch_size` of **8** and a `max_wait_window_ms` of **10ms**.

The 10ms wait window is negligible given our 157ms headroom. Even if a request waits the full 10ms and inference takes 45ms, the total time spent in the inference stage (55ms) is well within the budget. This allows us to saturate the GPU's compute units and maintain cost-efficiency while keeping p95 latency far below the 250ms target.

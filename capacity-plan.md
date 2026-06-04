# Task 1 — Capacity plan

## 1. Latency budget breakdown

| Stage | Budget (ms) | Notes |
|---|---|---|
| Network in | 5 | Inbound transit to API Gateway |
| Auth + routing | 2 | API Gateway auth and routing overhead |
| Payload parse | 3 | JSON parsing and input validation |
| Feature lookup (Redis) | 8 | p95 Redis lookup for moderation features |
| Pre-processing | 10 | CPU-bound image decoding and resizing |
| Model inference | 85 | Estimated p95 ONNX CPU inference |
| Post-processing | 5 | CPU-bound moderation scoring logic |
| Serialization | 2 | JSON response serialization |
| Network out | 5 | Outbound response transit |
| **Headroom** | 125 | Remaining margin under the 250 ms p95 budget |
| **Total** | 250 | Total p95 Latency Budget |

## 2. CPU vs GPU decision

We select CPU hosting using AWS `c6i.xlarge` (4 vCPUs, 8 GB RAM, ~$0.17/hr on-demand, AWS pricing). With ~90 ms CPU-bound time per request, a single core achieves ~11 RPS (at 100% capacity), and a 4 vCPU replica yields a throughput of ~31 RPS at a safe 70% utilization. Serving 300 RPS sustained requires 10 replicas (13 with 30% headroom), costing ~$1,613/month. In contrast, a T4 GPU (`g4dn.xlarge`, ~$0.526/hr) has similar throughput without batching due to CPU-bound processing bottlenecks but costs 3x more ($384/month per instance). CPU meets all latency and budget requirements without the complexity of GPU drivers or dynamic batching.

## 3. Replica sizing

| Metric | Sustained Case | Spike Case |
|---|---|---|
| Target RPS | 300 | 500 |
| Per-replica throughput | 31 RPS | 31 RPS |
| Replicas needed (base) | 10 | 17 |
| Replicas needed (30% headroom) | 13 | 23 |
| Monthly cost estimate | $1,613.30 | $2,854.30 |

We will meet the 500 RPS spikes via **warm overprovisioning** (running 23 replicas continuously). Since our monthly budget of $4,000 is significantly higher than the $2,854.30 cost of 23 replicas, maintaining 23 warm replicas guarantees zero latency degradation during sudden 5-minute spikes, avoiding the 2–3 minute spin-up delay of autoscaling.

## 4. Batching decision

We will not enable dynamic batching. On CPU, inference is highly thread-bound and sequential. Unlike GPUs, which have thousands of cores that can process batches in parallel, CPUs process batches sequentially or partition cores, meaning a batch of size N would take roughly N times the single-inference time. Dynamic batching on CPU would only introduce queueing delays (waiting for the batch to fill) and serialization overhead without any throughput gain, actively harming our p95 latency.

Additionally, our CPU-based latency budget has a comfortable headroom of 125 ms. Enabling dynamic batching would consume this headroom by holding requests to form batches, causing the p95 latency to exceed the 250 ms budget under low-to-medium traffic. Keeping batching disabled ensures predictable, low-latency performance that aligns with our synchronous SLA.

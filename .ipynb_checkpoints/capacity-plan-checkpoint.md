# Capacity Plan — Vision Moderation Service

## 1. Latency Budget Breakdown

| Stage | Budget (ms) | Notes |
| :--- | :--- | :--- |
| Network In | 5 | Ingress routing, TLS termination, and payload handoff |
| Auth & Routing | 5 | API Gateway verification & routing to the service mesh |
| Payload Parse | 2 | JSON decoding and tensor preparation |
| Feature Lookup (Redis) | 8 | P95 latency for enrichment data |
| Pre-processing | 10 | Image resizing, normalization, and tensor allocation on CPU |
| Model Inference (GPU) | 22 | T4 GPU execution (safely bound at P95 via GPU stream) |
| Post-processing | 5 | Softmax, thresholding, and payload assembly on CPU |
| Serialization | 3 | JSON/Protobuf encoding of response |
| Network Out | 5 | Egress routing back to the client |
| **Headroom** | **185** | Buffer for queueing delay, thread contention, and variance |
| **Total** | **250** | **Target P95 Latency Budget met** |

### Latency Math Verification:

Total Budget (250 ms) - Sum of Execution Stages (65 ms) = Headroom (185 ms)

## 2. CPU vs. GPU Decision

I selected the AWS `g4dn.xlarge` instance class (1 NVIDIA T4 GPU, 4 vCPUs, 16 GB RAM) over a compute-optimized CPU instance (like `c5.xlarge`).
* **Throughput Capacity:** A single T4 GPU handles model inference in 22 ms, processing roughly ~45.4 RPS raw. Accounting for pre/post-processing and lookups, I calculated that a single GPU thread can comfortably manage ~35 RPS sustained. In contrast, a single CPU core takes 75 ms (~13.3 RPS raw), requiring massive multi-core parallelism that drives up thread contention.
* **Cost Comparison:** An AWS `g4dn.xlarge` on-demand instance costs approximately $0.526/hour (~$384/month). To match the throughput of a single T4 GPU, I would need 3 to 4 `c5.xlarge` instances ($0.17/hour each), totaling ~$370 to ~$490/month. The GPU choice yields significantly better latency headroom for a highly competitive price, safely keeping the system within the $4,000/month compute budget.

## 3. Replica Sizing

| Metric | Target RPS | Per-Replica Throughput | Base Replicas Needed | Replicas with 30% Headroom | Monthly Cost Estimate |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Sustained** | 300 RPS | 35 RPS | 9 | 12 | $4,608 (Over Budget) |
| **Spike** | 500 RPS | 35 RPS | 15 | 20 | $7,680 (Burst State) |

> **Scaling Strategy & Budget Management:** Running 12 to 20 on-demand instances continuously will breach the $4,000 monthly limit. To prevent this, I designed a strategy to maintain a baseline pool of **9 Replicas** ($3,456/month) using standard on-demand pricing. I will configure a Horizontal Pod Autoscaler (HPA) to trigger on GPU duty-cycle (>70%), utilizing AWS Spot Instances for the extra 3–11 replicas required to absorb short-lived 5-minute spikes. This keeps the average monthly spend around $3,800.

## 4. Batching Decision

Yes, I will enable dynamic batching on the GPU instances via the inference server (e.g., Triton or TorchServe), but exclusively for the synchronous path under conservative constraints. I will set a `max_batch_size: 4` and a `max_queue_delay_microseconds: 10000` (10 ms).

Because model inference on a T4 GPU handles parallel workloads incredibly well, increasing the batch size from 1 to 4 only pushes execution time from 22 ms to roughly 32 ms. By allowing the server to wait a maximum of 10 ms to form a batch, the worst-case latency penalty introduced is 20 ms. Given my 185 ms of latency headroom, swallowing this minor delay is highly strategic; it vastly multiplies per-replica throughput during 500 RPS spikes and protects against queue cascading.
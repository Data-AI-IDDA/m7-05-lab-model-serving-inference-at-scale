# Capacity Plan: Vision Moderation Service

This document outlines the capacity plan, compute architecture selection, scaling profile, and batching strategy for the Vision Moderation service.

## 1. Latency Budget Breakdown

To meet our strict p95 latency budget of 250 ms, we break down the end-to-end request lifecycle below. We select **CPU** for our core compute (justified in Section 2), meaning model inference takes ~75 ms (median); we conservatively budget **110 ms** for the p95 inference tail.

| Stage | Budget (ms) | Notes |
| :--- | :--- | :--- |
| **Network In** | 5 | Ingress transit to cloud load balancer |
| **Auth + Routing** | 5 | API Gateway authentication and reverse proxy overhead |
| **Payload Parse** | 5 | JSON decoding and initial request validation |
| **Feature Lookup (Redis)** | 8 | Downstream Redis p95 latency |
| **Pre-processing** | 10 | Image resizing and normalization on CPU |
| **Model Inference** | 110 | ONNX model execution (CPU-bound, p95 estimate) |
| **Post-processing** | 5 | Softmax execution and moderation tag mapping |
| **Serialization** | 2 | JSON encoding of the response payload |
| **Network Out** | 5 | Egress transit back to the client |
| **Headroom (Buffer)** | 95 | Contingency for GC pauses, scheduling, or network jitter |
| **Total** | **250** | **Target p95 End-to-End Latency** |

### Mathematical Verification of Headroom:
$$\text{Headroom} = 250 - (5 + 5 + 5 + 8 + 10 + 110 + 5 + 2 + 5) = 250 - 155 = 95\text{ ms}$$
The headroom is positive (+95 ms), providing a substantial safety cushion before breaking the 250 ms p95 objective.

---

## 2. CPU vs GPU Decision

**Decision:** We select **CPU-based instances (c6i.xlarge)** for the synchronous path.

### Justification:

- **Throughput Efficiency:** Each CPU core handles ~13 RPS (75 ms median). A 4 vCPU instance achieves ~35–40 RPS under safe utilization.
- **Workload Profile:** Our workload is dominated by synchronous, latency-sensitive requests (90%), where batching advantages of GPUs are limited.
- **Cost Comparison:**
  - c6i.xlarge ≈ $0.17/hour (~$124/month)
  - g4dn.xlarge (T4 GPU) ≈ $0.526/hour (~$380/month)
- **Scaling Simplicity:** CPU replicas scale linearly and avoid GPU queueing complexity and batch orchestration overhead.

### Conclusion:
CPU provides better **cost-per-RPS efficiency** for our workload, while still meeting the 250 ms p95 latency budget.

### Justification:
* **Per-Replica Throughput:** A single CPU core processes 1 request in 75 ms (median), equating to ~13.3 RPS. Allocating a 4-vCPU instance (`c6i.xlarge`) allows 4 concurrent execution threads, rendering a realistic throughput of ~40-45 RPS per replica at 80% utilization. A T4 GPU could handle ~45 RPS, but would require a multi-threaded wrapper to saturate the hardware, introducing complex queueing delays.
* **Cost Efficiency:** A standard `c6i.xlarge` instance (4 vCPUs, 8 GiB RAM) costs roughly **$124/month** ($0.17/hr on AWS on-demand). Conversely, a GPU instance like `g4dn.xlarge` (1x T4 GPU, 4 vCPUs) costs roughly **$380/month** ($0.526/hr). 
* **Financial Verdict:** To handle our 500 RPS peak, we need roughly 13-15 CPU instances (~$1,860/mo), comfortably below our $4,000/mo compute budget. Opting for GPUs would add unnecessary hardware overhead, as our bottleneck is throughput volume, not sub-10ms latency metrics.

---

## 3. Replica Sizing

We size our replicas based on a baseline `c6i.xlarge` (4 vCPUs) targeting a safe maximum capacity of **35 RPS per replica** to prevent latency degradation at high utilization.

| Scenario | Target RPS | Per-Replica Throughput | Replicas Needed (Raw) | Replicas with 30% Headroom | Monthly Cost Estimate |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Sustained Peak** | 300 RPS | 35 RPS | 8.57 | **12** | $1,488.00 |
| **Spike Capacity** | 500 RPS | 35 RPS | 14.28 | **19** | $2,356.00 |


### Scaling Strategy:
We will meet the 5-minute spikes via a hybrid approach of **warm overprovisioning** and **fast horizontal autoscaling (HPA)**. We will maintain a baseline pool of 12 replicas. Because a 5-minute spike is too short for standard reactive metric loops to boot new nodes without missing SLAs, we will pre-schedule scaling if spikes are predictable, or set an aggressive HPA target (e.g., 60% CPU utilization threshold) leveraging container image caching to spin up the remaining 7 replicas within 60 seconds.

---

## 4. Batching Decision

We will **disable** dynamic batching for the synchronous path, but **enable** it explicitly for the asynchronous batch endpoint path via an isolation strategy.

For our dominant synchronous path (90% of traffic), dynamic batching introduces a "wait window" that directly compromises individual request latencies. Given that our inference takes 75 ms on CPU, waiting even 10–20 ms to form a batch would severely erode our 95 ms headroom buffer. Furthermore, CPU inference scaling with batch sizes is largely linear rather than parallel; a batch of 4 images would take nearly ~280 ms on a single core, immediately violating our 250 ms end-to-end p95 budget.

For the batch endpoint (10% of traffic), requests will be routed to a separate, dedicated pool of worker replicas. On these dedicated workers, dynamic batching will be enabled with a `max_batch_size` of **8** and a `max_wait_window` of **50 ms**. Partners aggregating uploads are naturally less sensitive to real-time latency, and this window allows the background workers to optimize throughput efficiency and keep compute costs well within the overall $4,000/month budget line.
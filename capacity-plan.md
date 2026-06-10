## 1. Latency Budget Breakdown

| Stage | Budget (ms) | Notes |
|---|---|---|
| Network in | 5 | |
| Auth + routing | 2 | |
| Payload parse | 3 | |
| Queueing (load balancer/scheduler) | 100 | queueing delay during traffic spikes |
| Feature lookup (Redis) | 8 | p95 as given |
| Pre-processing | 8 | |
| Model inference | 22 | T4 GPU chosen |
| Post-processing | 7 | |
| Serialization | 3 | |
| Network out | 5 | |
| Headroom | 87 | buffer for tail latency / jitter |
| **Total** | **250** | |

**Show your work:** 5 + 2 + 3 + 100 + 8 + 8 + 22 + 7 + 3 + 5 + 87 = 250 ms (headroom = 87 ms, positive ✓)

## 2. CPU vs GPU Decision

**Decision: GPU (T4)**

A single CPU core handles inference in ~75 ms, giving a per-replica throughput of roughly 1000/75 ≈ 13 RPS (assuming inference dominates and other stages overlap via async I/O). A T4 GPU at ~22 ms gives roughly 1000/22 ≈ 45 RPS per replica — about 3.5x the throughput. To cover 300 RPS sustained, CPU would need ~24 replicas vs ~7 for GPU (with headroom, see Task 1.3). On-demand pricing: a CPU instance suitable for this workload (e.g. AWS c5.xlarge, 4 vCPU) costs ~$0.17 hr, while a T4 GPU instance (e.g. AWS g4dn.xlarge) costs ~$0.526/hr (source: AWS EC2 pricing page, within ~30% range). Even though the GPU instance costs ~3x more per hour, it needs ~3.5x fewer replicas making the GPU option slightly cheaper or roughly cost-equivalent overall, while also leaving more latency headroom (22 ms vs 75 ms) to absorb queueing spikes. Given the tight 250 ms p95 budget and 500 RPS spike requirement, GPU is the safer and more scalable choice.

## 3. Replica Sizing

Per-replica throughput estimate (GPU, T4):
- End-to-end request time ≈ 22 ms inference + 8 ms Redis + 15 ms pre/post + 10 ms network ≈ 55 ms
- With async I/O overlap (Redis + network non-blocking), effective serialized compute ≈ ~37 ms
- Conservative per-replica throughput ≈ 1000 / 37 ≈ **~27 RPS per replica**

| Scenario | Target RPS | Per-Replica Throughput | Raw Replicas Needed | +30% Headroom | Replicas (final) | Monthly Cost (g4dn.xlarge @ $0.526/hr) |
|---|---|---|---|---|---|---|
| Sustained | 300 RPS | 27 RPS | 12 | ×1.3 | **16** | ~$6,100 |
| Spike | 500 RPS | 27 RPS | 19 | ×1.3 | **25** | ~$9,500 |

**Spike strategy: Autoscaling**
The service will run 16 replicas at baseline. Autoscaling will be configured to scale up to 25 replicas in response to CPU/GPU utilization thresholds. Target scale-out trigger: GPU utilization > 70% for 60 seconds. Scale-in cooldown: 5 minutes to prevent flapping.

The 5-minute spike duration (as stated) is short enough that autoscaling (target: <90s scale-out with pre-warmed AMIs) can respond in time. Warm overprovisioning is not used as it would waste ~$3,400/month at idle. Queue-shedding is reserved as a circuit-breaker fallback (return HTTP 429) if replicas are not available within SLO latency budget.

> Cost note: 16 replicas × $0.526/hr × 730 hrs/month ≈ **$6,144/month** — within the $4,000 budget target only if reserved/spot instances are used (~30–40% discount brings to ~$3,700–4,300). Spot instance usage is recommended with on-demand fallback for ≥4 replicas to maintain availability SLO.

## 4. Batching Decision

**Dynamic batching: Yes, but only for the batch endpoint (10% of traffic).**

For the synchronous endpoint (90% of traffic), dynamic batching is **not recommended**. The p95 latency budget is 250 ms, and the pre/post-processing + Redis + network path already consumes ~55–60 ms under ideal conditions. Introducing a max wait window (even 10–20 ms) risks pushing tail latency over budget during high-concurrency periods, since the wait is additive and non-deterministic under load. Each synchronous request should be processed as soon as resources are available, with no artificial delay.

For the batch endpoint (partner uploads, 10% of traffic), dynamic batching **should be enabled** with a **max batch size of 16** and a **max wait window of 50 ms**. Partners have no real-time SLA constraint — the batch endpoint is called asynchronously for aggregated uploads. A T4 GPU's tensor cores can process a batch of 16 images in approximately the same time as a batch of 1–2 (roughly 22–35 ms for a batch of 16 in practice with ONNX), yielding a ~5–8× throughput improvement for batch traffic. The 50 ms wait window is well within reasonable async tolerances and does not count against the synchronous 250 ms budget. Batch endpoint response time target: ≤ 500 ms end-to-end (latency-tolerant path).
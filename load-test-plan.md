# Load Test Plan: Vision Moderation Service

## 1. Tool Choice and Justification

We will use **k6** to execute this performance test suite.

- **Justification:** k6 provides native support for JavaScript-driven scenarios to seamlessly configure complex step-ramp profiles, while its high-performance Go-based runtime can generate thousands of concurrent connections using low memory overhead.

## 2. Test Phases

The load test mimics a major traffic spike event over a total duration of 50 minutes:
| Time (Minutes) | Request Rate (RPS) | Notes |
|---------------:|-------------------:|-------|
| 0–5 | 0 | No traffic |
| 5–15 | Gradual increase from 0 to 300 | Ramp-up period |
| 15–45 | 300 | Sustained baseline load (30 min) |
| 45–50 | 500 | Peak spike load (5 min) |
| After 50 | 0 | Traffic ends |

1.  **Phase 1: Warmup** | 0 to 5 minutes | Linear ramp from 0 RPS to a stable 100 RPS. Validates base configuration health.
2.  **Phase 2: Ramp to Baseline** | 5 to 15 minutes | Gradual scale-up from 100 RPS to 300 RPS to test initial HPA triggers.
3.  **Phase 3: Sustained Peak** | 15 to 45 minutes | 30 minutes of continuous 300 RPS load to verify system stability and resource consumption.
4.  **Phase 4: Shock Spike** | 25 to 30 minutes | A 5-minute multi-threaded sub-phase inside Phase 3 that increases load to 500 RPS, mimicking our maximum spike scenario.
5.  **Phase 5: Cool Down / Soak** | 45 to 50 minutes | Immediate step down to 50 RPS for 5 minutes to confirm connection draining and resource cleanup.

## 3. Traffic Shape

- **Endpoint Split Ratio:** Traffic is split into 90% synchronous operations (`POST /v1/predict`) and 10% batch operations (`POST /v1/predict-batch`).
- **Payload Size Distribution:** Synthesized test sets will utilize real-world varied payloads: 70% small compressed images (under 500 KB), 20% medium images (1 MB to 3 MB), and 10% heavy edge-case images matching our maximum allowed limit (4.9 MB).
- **Concurrency Model:** The execution engine will use an open-model arrival rate architecture (`constant-arrival-rate` in k6) to maintain exact target RPS injection levels regardless of backend system degradation.

## 4. Pass/Fail Criteria

The continuous execution test run will be marked as a failure if any of the following parameters are breached:

- **p95 Latency Threshold:** $\le 250\text{ ms}$ for the synchronous `/v1/predict` path across the full duration of the test.
- **p99 Latency Threshold:** $\le 450\text{ ms}$ across the test (safeguarding the critical 500 ms partner refund barrier).
- **Error Rate Ceiling:** Total HTTP 5xx responses must be $\le 0.2\%$ of all submitted traffic.
- **Throughput Target:** The system must successfully sustain 500 RPS during the spike window with $\le 1\%$ shedding of unauthenticated endpoints.

## 5. Bottleneck Checklist

Engineers will continuously monitor the following resource metrics across our architecture during the test lifecycle:

- **Replica CPU & Memory Utilization:** Ensure no containers hit memory limits (OOM kills) or suffer from CPU throttling.
- **GPU Engine Metrics:** Monitor `NVML GPU Utilization` and tensor memory usage to confirm dynamic batching effectively saturates the T4 cores.
- **Downstream Redis Connection Pool:** Inspect feature lookup response times to ensure p95 values do not exceed 8 ms under heavy parallel load.
- **Autoscaling Acceleration Velocity:** Measure the exact lag time between a 500 RPS alert trigger and new cluster nodes successfully serving requests.

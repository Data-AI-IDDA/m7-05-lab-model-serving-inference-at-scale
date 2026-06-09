# Load Test Plan — Vision Moderation Service

## 1. Tool Choice

**Tool:** **k6**
**Justification:** k6 allows for precise scripting of complex traffic distributions (90% synchronous vs. 10% batch) using JavaScript and provides excellent support for threshold-based pass/fail criteria and real-time visualization.

## 2. Test Phases

| Phase | Duration | Traffic Level | Goal |
|---|---|---|---|
| **Warmup** | 5 mins | 50 RPS | Pre-heat Redis caches, initialize ONNX runtime, and allow JIT compilation to settle. |
| **Ramp-up** | 10 mins | 50 -> 300 RPS | Observe system behavior and autoscaling triggers as load increases to sustained peak. |
| **Sustained Peak** | 30 mins | 300 RPS | Verify p95 latency and stability under normal peak conditions. |
| **Spike** | 5 mins | 500 RPS | Stress test the system’s ability to handle maximum burst traffic and trigger horizontal scaling. |
| **Soak** | 2 hours | 200 RPS | Long-term stability test to identify memory leaks, file descriptor exhaustion, or gradual performance degradation. |

## 3. Traffic Shape

- **Endpoint Ratio:** 90% Synchronous (`/v1/moderate`), 10% Batch (`/v1/batch`).
- **Payload Size Distribution:** JSON payloads ranging from 2KB to 15KB, simulating varying numbers of image metadata tags.
- **Concurrency Model:** Arrival-rate based (constant RPS) to simulate real-world traffic patterns rather than fixed VU loops.
- **Network Simulation:** Add 10ms of synthetic jitter to match operational facts.

## 4. Pass/Fail Criteria

The test is considered **passed** only if all the following conditions are met:
- **p95 Latency:** ≤ 250 ms for all synchronous requests during Sustained Peak.
- **Error Rate:** < 0.1% (HTTP 5xx status codes) across all phases.
- **SLA Threshold:** p95 Latency must not exceed 500 ms during the Spike phase (to avoid SLA refunds).
- **Availability:** 100% successful requests during the Soak phase.

## 5. Bottleneck Checklist

During and after the test, the following metrics must be inspected on each replica and downstream dependency:
- **Replica CPU & Memory:** Ensure no linear growth in memory (leaks) and CPU remains < 70% at sustained peak.
- **GPU Utilization:** Monitor T4 utilization; aim for 60-80% saturation to ensure batching is efficient without hitting compute ceilings.
- **Redis Latency:** Check if Redis p95 latency drifts above 8ms under high connection concurrency.
- **Dynamic Batching Efficiency:** Monitor average batch size; if it's consistently 1, the `max_wait_window_ms` may need adjustment.
- **Autoscaling Latency:** Time taken from spike start to new replicas being "Ready" and receiving traffic.

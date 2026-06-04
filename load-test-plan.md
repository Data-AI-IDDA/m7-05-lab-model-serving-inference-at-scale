# Task 3 — Load test plan

## 1. Tool choice and why

We select **k6** because it allows writing test scenarios in JavaScript to model our synchronous/batch traffic split dynamically, and offers native, code-defined thresholds to enforce SLA criteria automatically.

## 2. Test phases

*   **Warmup**: 5 minutes at a constant 30 RPS (10% of sustained load) to warm up ONNX runtime buffers, connection pools, and caches.
*   **Ramp-up**: 5 minutes scaling linearly from 30 RPS to 300 RPS.
*   **Sustained Peak**: 30 minutes at a constant 300 RPS to evaluate system stability under normal load.
*   **Spike**: 5 minutes at 500 RPS (representing peak burst) followed by a 2-minute cooldown back to 300 RPS.
*   **Soak**: 2 hours at 300 RPS to monitor for memory leaks, connection exhaustion, and state degradation.

## 3. Traffic shape

*   **Endpoint Ratio**: 90% synchronous requests (`POST /v1/moderate/sync`), 10% batch requests (`POST /v1/moderate/batch`).
*   **Payload Size Distribution**: Image uploads mirroring production mix: 80% small (<200 KB), 15% medium (200 KB–1 MB), and 5% large (1 MB–2 MB).
*   **Concurrency Model**: Open-loop concurrency using k6’s `constant-arrival-rate` executor to ensure target RPS is sustained independently of target response times.

## 4. Pass/fail criteria

*   `http_req_duration{endpoint:sync}`: p95 <= 250 ms, p99 <= 400 ms.
*   `http_req_failed`: <= 0.1% overall error rate (99.9% availability).
*   `redis_lookup_latency`: p95 <= 8 ms.
*   `http_req_duration{endpoint:batch}`: p95 <= 1000 ms.
*   Zero occurrences of HTTP 5xx errors or client-side request timeouts (timeout = 2000 ms).

## 5. Bottleneck checklist

*   **Replica CPU Utilization**: Confirm CPU stays <= 70% during sustained peak and does not saturate (100%) during the 500 RPS spike.
*   **Replica Memory Profile**: Inspect memory consumption over the 2-hour soak phase to detect any leaks from ONNX models or image buffers.
*   **Redis Latency & Connections**: Monitor Redis CPU, active connection count, and command latency to ensure it is not a shared bottleneck.
*   **Thread/Socket Contention**: Watch TCP connection state (e.g., `TIME_WAIT` pileups) and web server worker thread pool exhaustion.

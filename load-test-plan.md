# Load Test Plan — Vision Moderation Service

---

## Tool Choice

**Tool: k6** (Grafana Labs, open-source)

k6 is chosen because it natively models per-virtual-user latency distributions (enabling p95/p99 assertions in-process), supports scripted traffic shapes with arbitrary ramp functions, and ships a built-in `thresholds` block that fails the test run automatically when pass/fail criteria are violated. Its JavaScript DSL makes it straightforward to mix synchronous and batch endpoint calls in a weighted ratio. Alternatives considered: vegeta is excellent for constant-rate HTTP but lacks programmable scenarios; Locust is Python-based and adds GIL-related overhead at high RPS; wrk2 is low-level and does not natively support multi-endpoint weighted traffic.

---

## Test Phases

All durations are wall-clock time. RPS targets are for the combined sync + batch traffic; the sync/batch split is maintained throughout (see Traffic Shape).

| Phase | Duration | Target RPS | Purpose |
|---|---|---|---|
| Warmup | 5 min | 30 RPS | Allow JIT compilation, connection pool fill, Redis cache warm-up, autoscaler stabilization |
| Ramp | 10 min | 30 → 300 RPS (linear) | Observe latency and error rate as load increases; identify the saturation knee |
| Sustained peak | 20 min | 300 RPS | Validate steady-state SLOs; collect stable p95/p99 distributions |
| Spike | 5 min | 500 RPS | Validate autoscaler response; confirm p95 stays within budget at spike load |
| Recovery | 5 min | 300 RPS | Confirm metrics return to baseline after spike; no latency residue |
| Soak | 60 min | 300 RPS | Detect memory leaks, connection-pool exhaustion, Redis TTL issues over time |

**Total test duration: ~105 minutes.**

The spike phase is placed after the sustained phase (not before) so the baseline p95 is established before stressing the autoscaler. The 60-minute soak runs at sustained peak to catch gradual degradation; a shorter soak would not expose leak-class bugs in a typical JVM or Python runtime.

---

## Traffic Shape

**Endpoint split:** 90% synchronous (`POST /v1/moderate`), 10% batch (`POST /v1/moderate/batch`). Implemented as two k6 scenarios with weighted VU allocation sharing the same executor clock.

**Payload size distribution (synchronous):**

| Payload class | Weight | Image size | Notes |
|---|---|---|---|
| Small | 40% | 50–100 KB JPEG | Mobile upload, low-resolution |
| Medium | 50% | 150–250 KB JPEG | Web upload, typical |
| Large | 10% | 400–600 KB JPEG | High-resolution, stress-test parse stage |

Images are pre-generated and stored in a k6 shared array to eliminate client-side I/O from latency measurements. Payloads are selected randomly per request using `SharedArray` + `Math.random()`.

**Batch payloads:** Each batch request contains 8–16 images drawn from the same distribution above, with a uniform random count per request.

**Concurrency model:** Open-arrival model (`constant-arrival-rate` executor in k6) — the test maintains the target RPS regardless of response time. This correctly models production traffic and avoids the coordinated-omission problem that closed-loop (VU-pool) models produce at high latency.

---

## Pass/Fail Criteria

The test run is marked **FAIL** if any of the following thresholds are breached during the **sustained peak** or **spike** phases (warmup and ramp phases are excluded from threshold evaluation):

| Metric | Threshold | Phase |
|---|---|---|
| HTTP p95 latency (sync endpoint) | ≤ 250 ms | Sustained peak |
| HTTP p95 latency (sync endpoint) | ≤ 350 ms | Spike (500 RPS) |
| HTTP p99 latency (sync endpoint) | ≤ 500 ms | Sustained peak |
| HTTP p99 latency (sync endpoint) | ≤ 600 ms | Spike (500 RPS) |
| HTTP error rate (5xx + timeouts) | ≤ 0.3% | Sustained peak |
| HTTP error rate (5xx + timeouts) | ≤ 1.0% | Spike (500 RPS) |
| HTTP 429 (shed requests) rate | ≤ 0.5% | Spike (500 RPS) |
| Latency increase over soak (p95 delta) | ≤ 15 ms vs baseline | Soak end vs soak start |
| Autoscaler scale-up time | ≤ 90 s from spike start | Spike |

The spike latency thresholds are relaxed relative to sustained peak because the autoscaler has a 60-second scale-up window; requests during that window may queue briefly. The 350 ms p95 spike threshold is still well within the 500 ms partner SLA ceiling.

---

## Bottleneck Checklist

Collect the following metrics on **each replica** at 10-second intervals throughout the test, correlated with the k6 timeline:

**Compute (per replica):**
- `nvidia-smi` GPU utilization (%) and GPU memory used (MB) — expected: <80% util at 300 RPS, <95% at 500 RPS
- CPU utilization (%) across all cores — expected: <70% at 300 RPS (pre/post processing threads)
- Container memory RSS (MB) — watch for monotonic growth during soak (leak indicator)
- JVM/Python heap GC pause time (ms) if applicable — spikes here inflate p99

**Inference pipeline:**
- ONNX Runtime session latency histogram (p50, p95, p99) — should match the 22 ms baseline
- Dynamic batching fill rate (average batch size achieved vs. max=4) — low fill rate means wait window is too long
- Queue depth in the inference worker pool — sustained depth >5 indicates GPU saturation

**Downstream dependencies:**
- Redis command latency (p95, p99) from application metrics — watch for p95 exceeding 10 ms budget
- Redis connection pool exhaustion events (blocked_clients > 0)
- Redis memory and eviction rate — evictions during soak corrupt feature lookups

**Network and ingress:**
- Ingress proxy active connections and request queue depth
- TCP retransmit rate on the replica NIC — elevated retransmits indicate network saturation
- Load balancer backend health check pass rate — a replica failing health checks under load indicates resource exhaustion

**Autoscaler:**
- HPA replica count over time — confirm scale-up begins within 30 s of spike and completes within 90 s
- Node provisioning time (if cluster autoscaler is also involved) — must not be the bottleneck

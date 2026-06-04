# Load Test Plan — Vision Moderation Service

All latency values are in **milliseconds (ms)**. All throughput values are in **requests per second (RPS)**. All durations are in **minutes (min)** unless marked otherwise.

---

## 1. Tool Choice

**k6** (Grafana k6, open-source).

k6 has native `stages` support for phased execution — warmup, ramp, sustained, spike, and soak are defined declaratively in a single config without shell glue. Its `thresholds` block makes pass/fail criteria executable: the test process exits non-zero if any threshold is violated, which integrates cleanly with CI. Mixed traffic shapes (90% synchronous, 10% batch) are handled as separate scenario groups with independent VU pools and RPS weights, keeping the two endpoint types cleanly isolated in results.

---

## 2. Test Phases

Total runtime: **67 minutes**.

| Phase | Duration | Start RPS | End RPS | Purpose |
|---|---|---|---|---|
| Warmup | 2 min | 30 | 30 | ~10% of sustained load; allows GPU replicas to complete JIT warm-up, Redis connection pools to fill, and the dynamic batching layer to stabilize. Errors and latency during this phase are recorded but do not count toward pass/fail. |
| Ramp | 8 min | 30 | 300 | Linear increase from warmup to sustained peak. Catches failures or latency inflections that appear at specific load thresholds rather than only at peak. |
| Sustained peak | 20 min | 300 | 300 | Primary measurement window. 300 RPS × 1,200 sec = ~360,000 requests — sufficient sample size for stable p95 and p99 estimates. All pass/fail thresholds apply from the first second of this phase. |
| Spike | 5 min | 300 | 500 | Matches the scenario spec exactly. Validates queue-shedding behavior: synchronous requests should be served or fast-failed (503), batch requests should queue. p95 is held to the SLA hard ceiling (500 ms), not the design target. |
| Scale-down | 2 min | 500 | 300 | Verifies recovery. Latency and error rate must return to sustained-peak thresholds within this window. A failure to recover here indicates replica drain issues or connection pool exhaustion. |
| Soak | 30 min | 300 | 300 | Detects slow-moving failure modes: memory leaks, GPU memory fragmentation, Redis connection exhaustion, thread pool saturation. Same pass/fail thresholds as sustained peak. |

---

## 3. Traffic Shape

**Endpoint split:** 90% synchronous, 10% batch — matching the scenario's stated traffic composition. Implemented as two separate k6 scenario groups with `executor: constant-arrival-rate`, each targeting its own endpoint. This ensures the split holds precisely at every RPS level rather than drifting with VU scheduling.

**Payload size distribution:**

- Synchronous requests: image URL payload, ~500 bytes per request (URL + headers + metadata). URL-based requests are the dominant real-world pattern for a moderation service receiving links from an upstream upload handler.
- Batch requests: JSON array of 10–50 image URLs per request, ~5–25 KB per request. Distribution is uniform across that range. Partners aggregating uploads send variable batch sizes; a uniform distribution is a reasonable approximation for load testing purposes.

**Concurrency model:** constant-arrival-rate executors in k6. VUs are pre-allocated to maintain the target RPS regardless of response time — this is the correct model for a capacity test, as it accurately represents an external caller that does not back off when the service slows down. Open-loop (arrival-rate) rather than closed-loop (fixed VU count) is essential here: a closed-loop model would artificially reduce load at exactly the moment the service degrades, masking the failure mode we are trying to observe.

---

## 4. Pass/Fail Criteria

All thresholds apply to the **sustained peak**, **scale-down**, and **soak** phases. The warmup phase is excluded. The spike phase uses its own thresholds (noted below).

| Metric | Phase | Threshold | Source |
|---|---|---|---|
| p95 latency (sync endpoint) | Sustained, scale-down, soak | ≤ 250 ms | `latency_p95` SLO objective |
| p99 latency (sync endpoint) | Sustained, scale-down, soak | ≤ 400 ms | `latency_p99` SLO objective |
| Error rate (all endpoints) | Sustained, scale-down, soak | ≤ 0.3% | Availability SLO error budget at 1× burn rate |
| p95 latency (sync endpoint) | Spike | ≤ 500 ms | Partner SLA hard ceiling — refund threshold |
| Error rate (sync endpoint) | Spike | ≤ 5% | Queue-shedding tolerance: 503s are expected above 10 replicas × 45 RPS = 450 RPS; error rate above 5% indicates failure beyond the shedding layer |
| Error rate (batch endpoint) | Spike | ≤ 0% (no 5xx) | Batch requests must queue, not fail; a 5xx on the batch endpoint during a spike means the queue itself has failed |
| p95 latency recovery | Scale-down | ≤ 250 ms by end of phase | Confirms replicas drain and return to baseline within 2 minutes of spike end |
| p95 latency (sync endpoint) | Soak | ≤ 250 ms | No latency drift permitted over 30 minutes at sustained load |
| Error rate | Soak | ≤ 0.3% | No error rate creep permitted — soak drift is a leak signal |

**Test verdict:** PASS only if every threshold in every applicable phase is met. A single threshold violation in any phase is a FAIL. The k6 `thresholds` block encodes all of the above; the CI job reports the specific violated threshold and the observed value.

---

## 5. Bottleneck Checklist

Inspect the following on each replica during the test, sampled at 15-second intervals:

**GPU replicas (g4dn.xlarge):**
- GPU utilization % (`nvidia-smi`) — expected 60–80% at sustained peak with dynamic batching; >95% sustained indicates the replica is saturated and batching is not providing relief
- GPU memory used / total — watch for monotonic growth during soak; fragmentation shows up here before it causes OOM errors
- CPU utilization % — pre/post-processing runs on CPU; >80% CPU alongside high GPU utilization means the CPU is becoming the bottleneck, not the GPU
- Container memory RSS — watch for growth during soak phase; a leak in the Python pre/post-processing layer shows up here

**Redis:**
- Command latency p95 — should stay at or below the 8 ms budget; a spike here directly adds to end-to-end latency
- Connected clients — watch for connection pool exhaustion as VU count rises during ramp
- Eviction rate — should be zero; any eviction means the feature store is under memory pressure and lookups are missing

**Load balancer / queue layer:**
- Active connections per replica — should distribute evenly; skew indicates a sticky-session or health-check misconfiguration
- Batch queue depth (Redis-backed) — should spike during the 500 RPS phase and drain within 2–3 minutes of scale-down; failure to drain is a consumer-side processing bottleneck
- 503 rate by endpoint — synchronous 503s during spike are expected and budgeted; batch 503s are not

**Network:**
- Ingress bandwidth per replica — confirm payload sizes match the traffic shape spec; unexpected bandwidth spikes indicate oversized payloads in the test harness
- TCP retransmit rate — elevated retransmits during soak indicate connection pool churn or keep-alive misconfiguration
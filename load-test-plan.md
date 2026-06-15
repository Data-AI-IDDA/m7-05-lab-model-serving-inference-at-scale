# Vision Moderation — Load Test Plan

## 1. Tool choice

**k6.** Its constant-arrival-rate executor drives an exact RPS target
independent of response latency — matching the brief's "300 RPS sustained /
500 RPS spike" framing directly — and its built-in `thresholds` map straight
onto the pass/fail criteria below. Weighted scenarios let us script the 90/10
sync/batch mix with different payload sizes in a single test file.

## 2. Test phases

| Phase | Duration | Profile |
|---|---|---|
| Warmup | 5 min | Ramp 0 → 300 RPS. Lets GPU memory paging, connection pools, and Redis client pools warm up before measurements count. |
| Ramp | 10 min | Ramp 300 → 500 RPS, simulating spike onset. |
| Sustained peak | 5 min | Hold at 500 RPS, matching the spec's "500 RPS for 5-minute spikes." |
| Recovery | 5 min | Ramp 500 → 300 RPS, confirm the system de-scales/settles cleanly. |
| Soak | 60 min | Hold at 300 RPS. Surfaces memory leaks, GC pauses, connection-pool exhaustion, and Redis eviction issues that short tests miss. |

## 3. Traffic shape

- **Endpoint mix:** 90% synchronous / 10% batch, via k6 scenario weighting —
  matches the production traffic split.
- **Sync payload size:** log-normal distribution, ~50KB–2MB, peaking around
  300KB (typical single-image upload after client-side compression).
- **Batch payload size:** 1MB–20MB (partner-aggregated multi-image bundles).
- **Concurrency model:** constant-arrival-rate executor — k6 auto-scales
  virtual users to hold the target RPS regardless of response time, so the
  test faithfully represents a fixed external request rate rather than a
  fixed concurrency level.

## 4. Pass/fail criteria

| Metric | Threshold |
|---|---|
| Sync p95 latency | ≤ 250ms |
| Sync p99 latency | ≤ 400ms |
| Sync requests ≤ 500ms | ≥ 98% (SLA margin check) |
| Batch p95 latency | ≤ 5,000ms |
| Error rate (5xx + timeouts), overall | ≤ 0.1% |
| Replica restarts / OOM kills during sustained peak | 0 |

## 5. Bottleneck checklist

During the ramp, sustained-peak, and soak phases, inspect per replica:

- **GPU pool:** GPU utilization %, GPU memory usage, dynamic-batch queue
  depth and wait time, inference latency histogram, CPU% for pre/post-processing
  (watch the ~3.4/4 vCPU budget from the capacity plan).
- **CPU pool:** CPU utilization per core, memory usage, batch queue depth.
- **Redis:** p50/p95/p99 latency, connection pool saturation, eviction rate.
- **Network:** ingress/egress throughput, open connections, retransmits.
- **Autoscaler / orchestrator:** scale event timing — confirm the GPU pool's
  3 warm replicas don't need to scale during the spike.
- **Application:** request queue depth, thread/worker pool saturation, GC
  pause times.

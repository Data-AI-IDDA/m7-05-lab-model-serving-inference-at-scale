# Load Test Plan: Vision Moderation Service

This document describes the validation strategy to ensure the vision moderation service meets its concurrency, latency, and scaling requirements under simulated production load.

---

## 1. Tool Choice

We select **k6** as our primary load testing engine.

**Justification:**
- Lightweight and efficient (Go-based runtime)
- Supports constant-arrival-rate (open model), matching real-world traffic
- Enables clean simulation of 90/10 sync-to-batch workload
- Provides built-in latency and error metrics

---

## 2. Test Phases

The execution profile mimics realistic production behavior including ramp-up, sustained load, spike testing, and long-duration soak.

```
500 RPS +------------------------+      (Spike Phase)
         |                        |
300 RPS  |    +-------------------+----+ (Sustained & Soak)
         |    |                        |
  0 RPS  +----+                        +
         0m   3m                  13m 18m 48m
```

### Phase 1: Warmup (3 minutes)
- Linear ramp from 0 → 300 RPS  
- Validates connection setup, cache warmup, and runtime readiness  

### Phase 2: Sustained Load (10 minutes)
- Constant 300 RPS  
- Establishes baseline latency and error rates  

### Phase 3: Spike Test (5 minutes)
- Instant jump from 300 → 500 RPS  
- Tests autoscaling responsiveness and system limits  

### Phase 4: Soak Test (30 minutes)
- Sustained 300 RPS  
- Detects memory leaks, GC issues, and long-term degradation  

---

## 3. Traffic Shape

### Endpoint Distribution
- 90% `/v1/moderate/sync`
- 10% `/v1/moderate/batch`

### Payload Characteristics
- Synchronous requests:
  - Realistic image payloads (~100–300 KB per request)
- Batch requests:
  - 5–10 images per request (~0.5–2 MB payloads)

### Concurrency Model
- Open model using k6 `constant-arrival-rate`
- Ensures fixed RPS independent of system slowdown

---

## 4. Pass/Fail Criteria

The test is considered **FAILED** if any of the following occur:

- p95 latency > 250 ms (synchronous endpoint)
- p99 latency > 500 ms
- Error rate > 0.5% (5xx + network failures)
- Availability < 99.5%
- Latency does not recover within 2 minutes after spike
- Autoscaling fails to provision required replicas within 60 seconds

---

## 5. Bottleneck Checklist

During execution, monitor:

- [ ] CPU utilization (<85% per replica)
- [ ] Memory stability (no upward trend during soak)
- [ ] Thread pool saturation / queue buildup
- [ ] Redis latency (p95 ≤ 10 ms)
- [ ] Autoscaling response time (scale-out within SLA window)
- [ ] Load distribution across replicas (no hotspotting)

---

## 6. Success Criteria

The system passes validation if:

- Sustains 300 RPS without SLA violations
- Handles 500 RPS spike without cascading failures
- Recovers quickly after spike
- Shows stable performance during soak test
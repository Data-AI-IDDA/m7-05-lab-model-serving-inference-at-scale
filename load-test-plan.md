# Load Test Plan — Vision Moderation Service

## Tool Choice

**k6**

k6 provides deterministic load generation, percentile latency reporting, cloud/container integration, and supports realistic traffic shaping. It is widely used for API performance validation and integrates well with CI/CD pipelines.

---

## Test Phases

### Phase 1: Warmup

Duration: 10 minutes

Traffic:

- Start at 20 RPS
- Increase linearly to 150 RPS

Purpose:

- Warm model caches
- Warm Redis connections
- Stabilize autoscaling metrics
- Eliminate cold-start effects

---

### Phase 2: Ramp

Duration: 15 minutes

Traffic:

- Increase from 150 RPS to 300 RPS

Purpose:

- Validate scaling behavior
- Observe latency growth curve
- Verify steady-state performance

---

### Phase 3: Sustained Peak

Duration: 30 minutes

Traffic:

- Hold at 300 RPS

Purpose:

- Validate production target throughput
- Measure p95 and p99 latency
- Verify SLO compliance

---

### Phase 4: Spike Test

Duration: 5 minutes

Traffic:

- Increase to 500 RPS

Purpose:

- Validate autoscaling
- Measure queueing behavior
- Confirm service remains available

---

### Phase 5: Soak Test

Duration: 4 hours

Traffic:

- Constant 300 RPS

Purpose:

- Detect memory leaks
- Detect GPU memory growth
- Observe long-term Redis behavior
- Validate operational stability

---

## Traffic Shape

### Endpoint Mix

| Endpoint | Percentage |
|-----------|-----------:|
| Synchronous | 90% |
| Batch | 10% |

### Payload Distribution

| Size | Percentage |
|--------|----------:|
| Small (100 KB) | 50% |
| Medium (500 KB) | 40% |
| Large (2 MB) | 10% |

### Concurrency Model

Open-loop arrival process using target RPS control.

This avoids coordinated omission and better represents real client behavior under latency degradation.

---

## Pass / Fail Criteria

### Sustained Peak (300 RPS)

| Metric | Threshold |
|----------|----------|
| Availability | ≥ 99.9% |
| Error Rate | < 0.1% |
| p95 Latency | ≤ 250 ms |
| p99 Latency | ≤ 500 ms |
| Redis p95 | ≤ 15 ms |
| Replica CPU | < 80% |
| GPU Utilization | < 85% sustained |
| Memory Usage | < 80% |

### Spike Test (500 RPS)

| Metric | Threshold |
|----------|----------|
| Availability | ≥ 99.5% |
| Error Rate | < 0.5% |
| p95 Latency | ≤ 500 ms |
| Autoscaling Success | New replicas ready within 2 minutes |

Failure of any threshold constitutes a failed test.

---

## Bottleneck Checklist

Inspect on every replica during each phase:

### Application

- Request queue depth
- Worker utilization
- Thread pool saturation
- Error counts
- Retry rates

### CPU

- CPU utilization %
- Context-switch rate
- Run queue length

### Memory

- RSS memory
- Heap growth
- OOM events
- GC pause times

### GPU

- GPU utilization %
- GPU memory utilization %
- Inference queue depth
- Batch size distribution

### Redis

- p50 / p95 latency
- Connection pool utilization
- Timeout rate
- Throughput

### Kubernetes / Infrastructure

- Pod restarts
- HPA scaling events
- Node pressure
- Network throughput
- Container throttling

---

## Success Criteria

The service passes if:

1. All sustained-load thresholds are met.
2. The 500 RPS spike completes without availability dropping below 99.5%.
3. No resource exhibits sustained saturation (>90%) during steady-state operation.
4. No memory leak or degradation is observed during the 4-hour soak test.
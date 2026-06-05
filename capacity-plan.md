# Capacity Plan

## 1. Latency Budget Breakdown

The service has a p95 latency target of 250 ms for synchronous requests.

| Stage | Budget (ms) | Notes |
|---------|---------:|---------|
| Network In | 5 | Client to load balancer |
| Auth + Routing | 5 | API gateway and routing |
| Payload Parsing | 10 | JSON validation and decoding |
| Feature Lookup (Redis) | 15 | Actual p95 ≈ 8 ms plus buffer |
| Pre-processing | 15 | Image normalization and preparation |
| Model Inference | 40 | NVIDIA T4 GPU target p95 |
| Post-processing | 10 | Score aggregation and formatting |
| Serialization | 5 | JSON encoding |
| Network Out | 5 | Response transmission |
| Queueing / Scheduling | 40 | Burst absorption |
| Headroom | 100 | Safety margin for tail latency |
| **Total** | **250** | |

The latency budget intentionally reserves 100 ms of headroom to accommodate infrastructure variance, transient queueing, and tail-latency effects while maintaining the p95 target.

---

## 2. CPU vs GPU Decision

### Decision: GPU Serving (NVIDIA T4)

Raw model performance:

| Platform | Median Inference |
|----------|----------:|
| CPU | 75 ms |
| T4 GPU | 22 ms |

Estimated throughput without batching:

| Platform | Approximate Throughput |
|----------|----------:|
| Single CPU Core | ~13 RPS |
| T4 GPU | ~45 RPS |

The service must sustain 300 RPS and tolerate spikes of 500 RPS while maintaining a 250 ms p95 latency objective. CPU serving would require a significantly larger fleet and provide less headroom during spikes.

Dynamic batching is enabled for GPU serving. With batch sizes up to 8 requests and a maximum wait time of 10 ms, effective throughput is expected to reach approximately 150–180 RPS per replica while remaining within latency objectives.

Estimated monthly costs:

| Instance Type | Monthly Cost |
|----------|----------:|
| c6i.xlarge | ~$124 |
| g4dn.xlarge (T4) | ~$384 |

Although GPU instances cost more individually, the reduced replica count results in lower operational complexity and comfortably fits within the $4,000 monthly serving budget.

---

## 3. Replica Sizing

### Sustained Traffic

Target traffic:

300 RPS

Required capacity with 30% headroom:

390 RPS

Assuming effective throughput of 180 RPS per GPU replica with dynamic batching enabled:

390 / 180 = 2.17

Rounded up:

**3 replicas**

### Spike Traffic

Target traffic:

500 RPS

Required capacity with 30% headroom:

650 RPS

650 / 180 = 3.61

Rounded up:

**4 replicas**

| Scenario | Target RPS | Capacity Required | Replica Capacity | Replicas |
|----------|----------:|----------:|----------:|----------:|
| Sustained | 300 | 390 | 180 | 3 |
| Spike | 500 | 650 | 180 | 4 |

Estimated monthly serving cost:

| Replicas | Monthly Cost |
|----------|----------:|
| 3 | ~$1,152 |
| 4 | ~$1,536 |

### Spike Handling Strategy

The service will maintain three warm replicas under normal conditions and use horizontal autoscaling to add a fourth replica during sustained spikes.

Scaling triggers:

- GPU utilization > 75%
- CPU utilization > 70%
- Queue depth threshold exceeded
- Sustained latency increase

---

## 4. Batching Decision

Dynamic batching will be enabled.

Configuration:

```yaml
max_batch_size: 8
max_wait_window_ms: 10
```

The synchronous endpoint represents 90% of all traffic, so batching must improve throughput without introducing significant latency.

A maximum wait time of 10 ms consumes only 4% of the total 250 ms latency budget. This allows requests arriving close together to share GPU execution while preserving responsiveness.

Batch size 8 provides a practical balance between throughput and tail latency. Larger batches may improve GPU utilization slightly but increase queueing delays and risk violating p95 objectives during bursts.
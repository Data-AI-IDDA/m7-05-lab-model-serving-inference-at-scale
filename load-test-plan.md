# Load Test Plan — Vision Moderation Service

## Tool choice

I will use **k6** because it is simple for HTTP API load testing and supports ramp-up, sustained load, thresholds, and scripted traffic mixes. It is also easy to run locally or in CI, which makes the load test repeatable.

## Test phases

| Phase | Duration | Target load | Purpose |
|---|---:|---:|---|
| Warmup | 5 minutes | 50 RPS | Warm up model, caches, Redis connections, and autoscaling signals |
| Ramp to sustained | 10 minutes | 50 → 300 RPS | Gradually reach normal sustained peak traffic |
| Sustained peak | 30 minutes | 300 RPS | Verify the service can handle expected sustained traffic |
| Spike test | 5 minutes | 500 RPS | Verify the service can survive short 5-minute traffic spikes |
| Soak test | 2 hours | 300 RPS | Detect memory leaks, queue buildup, Redis degradation, and latency drift |
| Cooldown | 5 minutes | 300 → 0 RPS | Confirm recovery after sustained load |

## Traffic shape

Traffic will follow the expected production mix:

- **90%** `POST /v1/predict` synchronous single-image requests
- **10%** `POST /v1/predict-batch` batch requests

Payload size distribution:

- **70% small images**: under 500 KB
- **25% medium images**: 500 KB to 2 MB
- **5% large images**: 2 MB to 5 MB

Batch requests will contain between **4 and 32 images**, with an average batch size of **12 images**. The load test will use an open workload model based on target RPS, meaning k6 generates requests at the configured rate instead of relying only on a fixed number of virtual users. API keys will be included in all valid requests, and a small controlled percentage of invalid-key requests may be used separately to verify `401` handling.

## Pass/fail criteria

The test passes only if all of the following are true:

| Metric | Passing threshold |
|---|---:|
| Sustained 300 RPS p95 latency | ≤ 250 ms |
| 500 RPS spike p95 latency | ≤ 500 ms |
| p99 latency during sustained traffic | ≤ 500 ms |
| 5xx error rate | ≤ 0.5% |
| Timeout rate | ≤ 0.1% |
| Availability during test | ≥ 99.5% |
| Redis p95 latency | ≤ 15 ms |
| Autoscaling during spike | Reaches required replicas before sustained 500 RPS period ends |
| Queue depth | Does not grow continuously for more than 2 minutes |

Client-side `400`, `401`, `413`, `422`, and `429` responses are not counted as service failures when they are caused by intentionally invalid requests or rate-limit checks. Unexpected `5xx` responses and timeouts always count as failures.

## Bottleneck checklist

During the test, I will inspect the following metrics on each replica:

- CPU utilization
- Memory usage and memory growth over time
- GPU utilization
- GPU memory usage
- Model inference latency
- Pre-processing and post-processing latency
- Request queue depth
- Number of active requests per replica
- Redis p95 and p99 latency
- Redis connection errors or saturation
- 429 rate-limit responses
- 503 service unavailable responses
- Container restarts
- Autoscaling events and replica count
- Network throughput and packet errors

If p95 latency rises while GPU utilization is low, I will inspect Redis, preprocessing, queueing, and network overhead. If GPU utilization is high and queue depth grows, I will increase replicas, tune dynamic batching, or reduce the max batch wait window.
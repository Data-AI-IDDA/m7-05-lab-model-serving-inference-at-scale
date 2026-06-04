# Capacity Plan — Vision Moderation Service

## 1. Latency budget breakdown

Target p95 latency budget for synchronous requests: **250 ms**.

| Stage | Budget (ms) | Notes |
|---|---:|---|
| Network in | 5 | Inbound request transfer and TLS overhead |
| Auth + routing | 3 | API key validation and routing to the prediction service |
| Payload parse | 8 | JSON parsing and base64/image metadata validation |
| Feature lookup (Redis) | 8 | Given Redis p95 is approximately 8 ms |
| Pre-processing | 8 | Image decode, resize, normalization |
| Model inference | 35 | GPU path using T4; scenario gives approximately 22 ms median, so 35 ms leaves p95 headroom |
| Post-processing | 7 | Top-K label selection and probability formatting |
| Serialization | 6 | JSON response serialization |
| Network out | 5 | Response transfer overhead |
| Headroom | 165 | Remaining buffer for p95 variance, queueing, GC, and noisy neighbors |
| Total | 250 | 5 + 3 + 8 + 8 + 8 + 35 + 7 + 6 + 5 + 165 = 250 |

**Headroom calculation:**  
250 - (5 + 3 + 8 + 8 + 8 + 35 + 7 + 6 + 5) = **165 ms positive headroom**.

## 2. CPU vs GPU decision

I choose the **GPU deployment** using NVIDIA T4 instances. The scenario gives approximately **22 ms median inference on T4 GPU** versus **75 ms median inference on a single CPU core**, so the GPU path gives much better latency headroom for the 250 ms p95 target. A conservative GPU replica throughput estimate is **80 RPS per replica**, assuming batching/concurrency and leaving safety margin for Redis, preprocessing, and network overhead. A comparable CPU path would need more replicas because single-core inference is slower; even if a 4-vCPU CPU replica reaches around **35 RPS**, it would require many more replicas to handle 300–500 RPS with 30% headroom. For cost, `g4dn.xlarge` is about **$0.526/hour**, or about **$384/month**, while `c7i.xlarge` is about **$0.1785/hour**, or about **$130/month**. Even though each GPU replica is more expensive, the lower replica count and stronger latency margin make GPU the safer production choice under the $4,000/month serving budget. :contentReference[oaicite:1]{index=1}

## 3. Replica sizing

Assumptions:

- GPU instance: `g4dn.xlarge`
- Approximate cost: **$0.526/hour**
- Monthly estimate: **$0.526 × 730 = $383.98/month per replica**
- Conservative per-replica throughput: **80 RPS**
- Required capacity includes **30% headroom**

| Traffic case | Target RPS | Target RPS with 30% headroom | Per-replica throughput | Replicas needed | Monthly cost estimate |
|---|---:|---:|---:|---:|---:|
| Sustained peak | 300 | 390 | 80 RPS | 5 | 5 × $383.98 = **$1,919.90/month** |
| 5-minute spike | 500 | 650 | 80 RPS | 9 | 9 × $383.98 = **$3,455.82/month** |

For normal sustained traffic, I would run **5 warm GPU replicas**. For 5-minute spikes, I would use **autoscaling up to 9 replicas**, triggered by request rate, p95 latency, and queue depth. This keeps the service under the **$4,000/month** serving budget even at the spike replica count, while avoiding unnecessary overprovisioning during normal traffic.

## 4. Batching decision

I would enable **dynamic batching**, but only with a small latency-safe window. The maximum dynamic batch size would be **8**, and the maximum wait window would be **10 ms**. This is small enough to protect the synchronous p95 latency budget of 250 ms, while still giving the GPU more efficient work units under high concurrency. Since the model inference stage has a 35 ms p95 budget and the overall plan leaves 165 ms of headroom, a 10 ms batching wait is acceptable.

For the batch endpoint, partners already send grouped uploads, so the service can process those requests as explicit batches up to the API limit. For the synchronous endpoint, dynamic batching should be opportunistic only: the system should never wait longer than 10 ms just to form a larger batch. If traffic is low, requests should run immediately; if traffic is high, batching can improve GPU utilization and help absorb the 300 RPS sustained load and 500 RPS short spikes.
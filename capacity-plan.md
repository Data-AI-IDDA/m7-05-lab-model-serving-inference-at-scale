# Vision Moderation — Capacity Plan

**Traffic:** 300 RPS sustained, 500 RPS spikes (5 min) · **Budget:** $4,000/month · **Sync p95:** 250 ms

## 1. Latency Budget (sync)

| Stage | ms |
|-------|-----|
| Network in | 5 |
| Auth + routing | 5 |
| Payload parse + validation | 8 |
| Feature lookup (Redis) | 12 |
| Dynamic batching wait window | 15 |
| Pre-processing | 10 |
| Model inference (T4 GPU) | 70 |
| Post-processing | 5 |
| Serialization | 5 |
| Network out | 5 |
| Headroom | 110 |
| **Total** | **250** |

## 2. CPU vs GPU

**Pick:** AWS g4dn.xlarge (NVIDIA T4).

| | Per-replica throughput | Sustained replicas (300 RPS + 30%) | Spike replicas (500 RPS + 30%) | $/month |
|--|------------------------|-------------------------------------|----------------------------------|---------|
| **GPU g4dn.xlarge** @ $0.526/h | 100 RPS | ceil(300×1.3/100) = **4** | ceil(500×1.3/100) = **7** | 4×$384 ≈ **$1,536** · 7×$384 ≈ **$2,688** |
| **CPU c7i.xlarge** @ $0.179/h | 35 RPS | ceil(300×1.3/35) = **12** | ceil(500×1.3/35) = **19** | 12×$131 ≈ **$1,572** · 19×$131 ≈ **$2,489** |

Pricing: [g4dn.xlarge](https://instances.vantage.sh/aws/ec2/g4dn.xlarge) · [c7i.xlarge](https://instances.vantage.sh/aws/ec2/c7i.xlarge) ($384/mo and $131/mo at 730 h).

**Why GPU (numbers):**
- Inference median: 22 ms (T4) vs 75 ms (1 CPU core) on 180 MB ONNX — GPU fits the 70 ms budget line; CPU does not without eating headroom.
- Same sustained load: 4 replicas vs 12.
- Spike: 7 GPU ($2,688/mo) vs 19 CPU ($2,489/mo) — CPU is slightly cheaper at spike but needs 2.7× replicas and tighter latency margin.
- Both options sit under $4,000/mo; GPU buys replica count and latency slack.

## 3. Replica Sizing

| Traffic case | Target RPS | Throughput/replica | Formula | Replicas | $/month | Strategy |
|--------------|------------|--------------------|---------|----------|---------|----------|
| Sustained | 300 | 100 RPS | ceil(300×1.3/100) | 4 | ~$1,536 | 4 warm GPU replicas |
| Spike (5 min) | 500 | 100 RPS | ceil(500×1.3/100) | 7 | ~$2,688 | Autoscale to 7 |

**Spike fallback:** +1 warm buffer replica in high-risk windows, or shed batch traffic (10%) via 429 if scale-out is slow.

## 4. Dynamic Batching

| Setting | Value |
|---------|-------|
| Enabled | yes |
| Sync max batch size | 8 |
| Max wait window | 15 ms |
| Batch endpoint max | 32 images |
| Internal microbatches | 8 or 16 (by GPU utilization) |

15 ms is in the budget table above (~6% of 250 ms). Leaves 110 ms headroom for inference and Redis variance.

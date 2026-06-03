# Capacity Plan

## 1. Latency Budget Breakdown

| Stage           | Budget (ms) | Notes              |
| --------------- | ----------: | ------------------ |
| Network In      |           5 | Request arrives    |
| Auth + Routing  |           3 | API key validation |
| Payload Parse   |           5 | Request parsing    |
| Redis Lookup    |          10 | Feature lookup     |
| Pre-processing  |          10 | Image preparation  |
| Model Inference |          30 | GPU inference      |
| Post-processing |           5 | Ranking labels     |
| Serialization   |           2 | JSON response      |
| Network Out     |           5 | Send response      |
| **Headroom**    |     **175** | Buffer for spikes  |
| **Total**       |     **250** |                    |

The large headroom helps absorb traffic spikes and temporary slowdowns while keeping p95 latency below 250 ms.

---

## 2. CPU vs GPU Decision

I would use **GPU serving**. The model takes about 22 ms on a T4 GPU compared to 75 ms on a CPU core, which gives much better latency and throughput.

Although GPU instances cost more, fewer replicas are needed to handle traffic and meet the latency target.

---

## 3. Replica Sizing

| Scenario  | Target RPS | Per Replica RPS | Replicas Needed | With 30% Headroom |
| --------- | ---------: | --------------: | --------------: | ----------------: |
| Sustained |        300 |              20 |              15 |                20 |
| Spike     |        500 |              20 |              25 |                33 |

To handle short spikes, I would use **horizontal autoscaling** instead of permanently running extra replicas.

---

## 4. Batching Decision

I would enable dynamic batching with a maximum batch size of **8** and a maximum wait time of **10 ms**.

This improves GPU utilization during busy periods without adding enough delay to threaten the 250 ms latency target. Small batches provide a good balance between throughput and response time.

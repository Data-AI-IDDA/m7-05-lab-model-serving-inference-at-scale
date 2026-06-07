# Load Test Plan — Vision Moderation Service

## 1. Tool Choice
I selected **k6** as the load-testing tool for this service. k6 supports native JavaScript scripting, which allows me to easily model the distinct split behavior between synchronous and batch payload structures. Furthermore, its open-arrival rate executor decouples virtual users from target throughput, ensuring I can hit the system with exactly 300 or 500 requests per second regardless of downstream performance slowdowns.

## 2. Test Phases
I designed a 50-minute testing execution blocks matrix to validate system stability, warm up caches, observe autoscaling transitions, and look for prolonged performance degradation.

* **Warmup Phase (5 minutes | 0 $\rightarrow$ 50 RPS):** A gradual ramp-up to initialize connection pools, wake up Redis caches, and allow JIT compilation without shocking the service.
* **Ramp Phase (5 minutes | 50 $\rightarrow$ 300 RPS):** A steady linear scale up to our standard expected baseline load.
* **Sustained Peak Phase (10 minutes | 300 RPS baseline with 500 RPS Spike):** The service runs at 300 RPS sustained. At the 5-minute mark, I will introduce a sudden, unmitigated spike to **500 RPS for exactly 5 minutes** to force the Horizontal Pod Autoscaler (HPA) to scale out, and then observe how the system recovers as it drops back to 300 RPS.
* **Soak Phase (25 minutes | 300 RPS sustained):** A prolonged execution phase to monitor the system for memory leaks, container crashes, thread pool exhaustion, or slow Redis connection degradation.
* **Cool Down Phase (5 minutes | 300 $\rightarrow$ 0 RPS):** Dropping all traffic to verify the service scales back down gracefully and safely releases resources.

## 3. Traffic Shape
* **Endpoint Split Ratio:** Traffic will strictly mimic our production profile: 90% directed to the synchronous path (`/v1/moderate/sync`) and 10% directed to the partner aggregation batch path (`/v1/moderate/batch`).
* **Payload Distribution:** Synchronous requests will dispatch a standard 1.5 MB multipart image form-data payload. Batch requests will supply an array containing 10 object URI references.
* **Concurrency Model:** Open-arrival rate framing. This ensures that even if the backend stalls or approaches our 250 ms limit, the test runner will continue pushing the mandatory target RPS into the gateways to see if the system completely tips over.

## 4. Pass/Fail Criteria
The test run will be marked as a failure if it breaks any of the following boundaries:
* **P95 Latency:** Must remain $\le 250$ ms on the synchronous endpoint during the 300 RPS sustained phase.
* **P99 Latency:** Must remain $\le 500$ ms at all times (including during the 500 RPS spikes) to prevent violating our partner SLA refund policies.
* **Error Rate:** Total HTTP 5xx responses must be $\le 0.1\%$ across the entire test sequence.

## 5. Bottleneck Checklist
During the test execution, I will actively inspect the following infrastructure signals across the cluster:
* [ ] **GPU Core Utilization:** Verify that CUDA utilization scales predictably with traffic and safely remains under 85% at max spike capacity.
* [ ] **Host CPU & Memory footprint:** Ensure memory usage climbs to a flat line and stabilizes without any step-ladder shapes that suggest Python or framework memory leaks.
* [ ] **Redis Command Latency:** Track if the P95 connection time climbs above 8 ms under concurrent loads, which points to connection pool starvation.
* [ ] **Inference Server Queue Depth:** Check if requests are queuing heavily right before the model execution phase, indicating our dynamic batching configurations need tuning.
# Purposes
1. Sharing facts/data/experiences/knol about large scale (tens/hundreds of thousands of hollow nodes) k8s kubemark test
1. Recording random/systematic thoughts about effectiveness/improvement/cost-saving
1. Keeping tracks of improvement attempts and their effects
1. If it makes sense, come up with a guideline of pragmatic kubemark perf testing which balances with accuracy/utility and economy/affordability

# Status Quo
We are implementing scale-able k8s system which aims to support 100K+ nodes and 1M+ pods. One of the critical aspects is to verify that system is indeed of expected capacity. The well-received tool is kubemark perf test. However, conducting kubemark at large scale, turns out very time consuming, and very very very expensive: one single test density-30 run with 30K nodes takes 15 hours, $3000+ estimated cost from GCP. Oh my, prohibitive to run such perf tests frequently.

Time distribution of density-30 test (clusterloader2) w/ 30,000 nodes
| step                 | approx hours |
| -------------------- |:------------:|
| infra spin-up        | 1:00  |
| saturation spin-up   | 6:30' |
| latency test         | 1:00' |
| saturation tear-down | 6:00' |
| infra tidy-up        | 1:00' |

We had made significant improvement to the costly process, including
* raised components QPS (GC-controller etc) to increase throughput (saturation tear-down was shorten by half)
* streamed line of kubemark tool

The latest road bump is the throughput of kube-scheduler. Being such a large system having 900K+ pods, the scheduler seems only able to achieve 30- binding/per-sec for one instance. Scheduler is the apparent bottleneck. However, simple raising its QPS won't help the throughput at all.

# Brainstorm of thoughts
## Optimize kube-scheduler for better QPS 
* tune percentOfNodeToScore
* identify the inefficiency of scheduling and optimize them out
* leverage newer k8s scheduler (v1.18.5+ scheduler seems to have much better performance)
## further streamline/simplify the infra spin up/down 
* re-order ha-proxy & TP to eliminate haproxy re-config & restartings
* use GCP preemptible instances for nodes
* not to create resources that won't be used (like TP/RP minion related resources)
* brute-force the clean-up of infra
* parallel infra spin up/down
## strive to have less physical nodes to accommodate big number of virtual ones
* TODO
## spend less time on saturation phase
* faster qps for saturation phase
* hand-populated saturation pods

# Tacked attempts and effects
| attempt | lead dev | brief desc | observed effect |
| ------- |:--------:|:------------:|:------------:|
| double GC-c QPS        | YingH   | increased from 20 to 40 | saturation tear-down took half the time as before |
| improve kube-scheduler | Yunwen  | sched QPS increased from 30 to 57 (10K nodes) | obsoleted by 1.18.5 scheduler |
| sync in 1.18.5         | YingH   | port k8s v1.18.5 scheduler   | sched QPS reached 100 (5x10K) |
| alter infra cleanup    | Hongwei | brute-force delete GCP resources | cleanup takes about 5' (was 10'? for 1000 nodes) |
| re-order haproxy startup | yunwen | start haproxy as the last step in kube-up | WIP |
| hand-saturation        | Hongwei | saturation pods created with node assigned |     |
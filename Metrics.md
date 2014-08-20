Inspeqtor collects two types of metrics:

* overall host-based metrics for the machine
* per-process metrics for each service being monitored

Metrics are named like `memory(rss)` where memory is the **family** and rss is the metric within that family.

## Metrics

### Host-wide

* load(1)
* load(5)
* load(15)
* swap
* cpu(user)
* cpu(system)
* cpu(steal)
* cpu(iowait)

### Per-process

* memory(rss)
* cpu(user)
* cpu(system)
* cpu(total_user)
* cpu(total_system)

Have ideas for other metrics to track?  Open an issue with your use case.
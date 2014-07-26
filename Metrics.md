Inspeqtor collects two types of metrics:

* overall host-based metrics for the machine
* per-process metrics for each service being monitored

Metrics are named like `memory(rss)` where memory is the **family** and rss is the metric within that family.

## Metrics

### Host-wide

* loadavg
  * 1m
  * 5m
  * 15m
* swap
* memory
  * free
* cpu
  * user
  * system
  * steal
  * iowait
  * guest

### Per-process

* memory
  * rss
  * vsz
* cpu
  * system
  * user
  * cuser
  * csystem
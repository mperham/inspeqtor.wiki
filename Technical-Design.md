Inspeqtor scans the host system, taking a **snapshot** every 30 seconds.  This 30 sec period is known as a **cycle**.  You can create rules based on the metrics collected in each snapshot and how they trend over 1 or more cycles.

Requires Linux 3.0+.

## Metrics

Metrics are collected every cycle, per-host always and per-process as needed.

### Host

1. User, system, idle and steal CPU

## Cycle

The cycle works like so:

1. Collect host-level metrics and any specific metrics for monitored processes.  We do not collect per-process metrics unless there is a rule requiring that metric.
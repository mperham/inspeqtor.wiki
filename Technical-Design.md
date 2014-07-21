Inspeqtor is a service monitoring daemon which runs on each virtual host system.

* A service is a logical entity to be monitored, e.g. `mysql`.
* A service maps onto a process with a PID if it is running, e.g. `mysql` => PID 1234.
* Inspeqtor can take action if the process does not exist or a process-specific metric has gone over a given threshold for N cycles.
* A cycle is 15 seconds.

Requires Linux 3.0+.

## Metrics

Metrics are collected every cycle, per-host always and per-process as needed.

### Host

1. User, system, idle and steal CPU

## Cycle

The cycle works like so:

* For each service, collect metrics with its associated process.
  - If the process does not exist, ask init system for new PID.  Mark as DNE.
* For the host, collect host metrics.
* For each rule, run associated logic.
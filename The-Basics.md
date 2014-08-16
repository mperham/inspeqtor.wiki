## Control

To start or stop Inspeqtor:

```
sv start inspeqtor
sv stop inspeqtor
sv restart inspeqtor
```

Inspeqtor's process control scripts are found in `/etc/sv/inspeqtor`.

## Global Configuration

Edit `/etc/inspeqtor/inspeqtor.conf` to define notification settings (i.e. where to email alerts) and a few key global settings.

## Inq Configuration

Each thing you want to monitor should have a *.inq file in `/etc/inspeqtor/conf.d`.  By convention, the host machine's configuration goes in `system.inq`.  Each service you wish to monitor should have its own .inq file.

A note about CPU metrics: all CPU metrics are in percentage of a single core.  If you have an eight core machine (quite normal these days), it's possible to have 800% CPU usage.

## Service

Services can check the following metrics:

 - memory(rss) - the amount of physical memory consumed by the process
 - cpu(user) - the percentage of user CPU time consumed by this process
 - cpu(system) - the percentage of system CPU time consumed by this process
 - cpu(total_user) - the percentage of user CPU time consumed by this process and all children
 - cpu(total_system) - the percentage of system CPU time consumed by this process and all children

```
check service memcached
  if memory(rss) > 100m for 2 cycles then alert, restart
  if cpu(user) > 4% then alert
```

### Host

Host can check the following metrics:

 - swap - percentage of swap in use
 - cpu(user) - the percentage of user CPU time consumed in total
 - cpu(system) - the percentage of system CPU time consumed in total
 - cpu(iowait) - the percentage of CPU time consumed waiting on I/O
 - cpu(steal) - the percentage of CPU time where this host wanted to run but the hypervisor ran another guest instead (only applies to VMs)
 - load(1) - the 1 minute load average
 - load(5) - the 5 minute load average
 - load(15) - the 15 minute load average
 - disk(&lt;mountpoint&gt;) - the percent usage of the mounted disk


```
check host
  if load(1) > 20 for 2 cycles then alert
  if load(5) > 10 for 4 cycles then alert
  if cpu(user) > 95% for 2 cycles then alert
  if swap > 20% for 2 cycles then alert
  if disk(/) > 90% for 2 cycles then alert
```
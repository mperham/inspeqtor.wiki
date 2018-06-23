Inspeqtor monitors your application infrastructure.  You write very simple rules about the daemons in your application, inspeqtor monitors those metrics and alerts you if something is wrong.

## Getting Started

1. [Install](Installation) it.
2. Edit your alert settings in [[Global Configuration]]
3. Add service rules to [[INQ Configuration]]
4. [Restart](Installation#control) it!

Read more about various topics:

* [[Installation]]
* [[Global Configuration]]
* [[INQ Configuration]]
* [[Daemon Specific Metrics]]
* [[Deployments]]
* [[Commands]]
* [[Design]]
* [[Development]]
* Why not [X](Other-Solutions)?

Features

* [[Channels]] - pipe alerts to your chatroom
* [[Ownership]] - create teams which own pieces of infrastructure
* [[Recurring Jobs]] - monitor cron jobs
* [[Statsd]] - send collected metrics to Statsd
* [[Go Memory Monitoring]] - monitor memory usage in Go daemons

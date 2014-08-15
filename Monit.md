To be blunt, Inspeqtor was written to replace Monit.  I've used Monit for the last 5 years and it's the only thing that does what I want:

* Monitor key processes for existence, memory and CPU usage.
* Monitor host system swap and disk usage

But its problems are legion:

* Does not understand the concept of a "deploy" where things are changing so it sends a crap ton of email for normal changes, leading to alert fatigue
* `monit: action failed -- Other action already in progress -- please try again later`
* Tons of unnecessary features add bulk and complexity

Things Inspeqtor will never do:

* **Verify files or checksums** - you want an IDS or run on a read-only filesystem.  Inspeqtor is not a security solution.
* **Start/Stop/Restart processes directly** - if you want Inspeqtor to monitor it, it's important enough to integrate into your init system.  Inspeqtor will use your init system to control the process.
* **Connection testing** - you should verify your network resources from outside the network with Pingdom, et al.

In short, Inspeqtor will not try to be the end-all monitoring solution.  Monitoring is like an onion: you will need many layers and use many tools to monitor properly.
Inspeqtor was written to replace Monit.  It is a trimmed down version of monit **designed for application engineers**.  I've used Monit for the last 5 years to monitor server applications and it's the only thing that does what I want in an efficient, reliable package:

* Monitor key processes for existence, memory and CPU usage.
* Monitor host system CPU, swap and disk usage

But it has several key problems:

* Does not understand the concept of a "deploy" where things are changing so it sends a crap ton of email for normal changes, leading to alert fatigue
* Running several operations in a row can arbitrarily fail: `monit: action failed -- Other action already in progress -- please try again later`
* Lots of unnecessary features add bulk and complexity

Things Inspeqtor will never do:

* **Verify files or checksums** - you want an IDS or run on a read-only filesystem.  Inspeqtor is not a security solution.
* **Start/Stop/Restart processes directly** - if you want Inspeqtor to monitor it, it's important enough to integrate into your init system.  Inspeqtor will use your init system to control the process.
* **Connection testing** - you should verify your network resources from outside the network with Pingdom, et al.  Firewalls make local network connection testing questionable.

In short, Inspeqtor does not try to be a poor man's complete monitoring solution.  Good, reliable monitoring is like an onion: you want to use many tools in layers to monitor properly.  Inspeqtor is designed to be one of those tools.
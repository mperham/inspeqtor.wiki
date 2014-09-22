Inspeqtor is opinionated software, making specific design trade-offs in the belief that they will lead you to build more reliable server-side applications.

# Use your Init

Every Unix system comes with an init system designed to start and supervise system daemons like mysql, memcached, postfix, etc.  **Inspeqtor does not know how to start/stop/restart processes** but it knows the most popular handful of init systems - it defers process control to any detected init system.  Your operating system's init system is the most reliable way to ensure a daemon is running: learn it and use it.  I highly recommend [[Systemd]], [[Upstart]], or [runit](http://www.mikeperham.com/2014/07/07/use-runit/).  [[Systemd]] is known for being bloated but since it's been accepted as the future init system for all major distros, it's a good idea to learn it.

**Please don't use sysvinit aka /etc/init.d**: it's a relic from 20 years ago and needlessly complicated.  There are better, smarter and **easier** init systems.

# No Dependencies

**Inspeqtor has no runtime dependencies at all.**  This makes it portable, easy to install, easy to maintain, reliable and very resource-efficient.  Some other process monitoring systems (e.g. God, Bluepill, and supervisord) require a Python or Ruby runtime and/or other 3rd party libraries to be installed.  A more complex runtime stack means more things to maintain and more things that can break.
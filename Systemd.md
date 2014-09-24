Systemd is the init system that all major Linux distributions will be using in the future.  I personally believe that systemd is overengineered but like it or not, it's a good idea to learn systemd if only because it will be available everywhere.

# Overview

Systemd manages **units**; one type of unit is a service which is what we care about.  Unit files go in `/usr/lib/systemd/system`.  When you _enable_ a service, systemd will create a symlink in `/etc/systemd/system/multi-user.target.wants`.  This is a complicated way of saying "when the machine boots normally, start my service".  Everything in this multi-user.target.wants directory is started on normal bootup.

# Simple Example

Inspeqtor's service unit file in [`/usr/lib/systemd/system/inspeqtor.service`](https://github.com/mperham/inspeqtor/blob/master/packaging/root/usr/share/inspeqtor/systemd/inspeqtor.service) is straightforward to understand.


# More Examples

See your own system's `/usr/lib/systemd/system` directory for more examples.
Systemd is the init system that all major Linux distributions will be using in the future.  I personally believe that systemd is overengineered but like it or not, it's a good idea to learn systemd if only because it will be available everywhere.

# Overview

Systemd manages **units**; one type of unit is a service which is what we care about.  Unit files go in `/usr/lib/systemd/system`.  When you _enable_ a service, systemd will create a symlink in `/etc/systemd/system/multi-user.target.wants`.  This is a complicated way of saying "when the machine boots normally, start my service".  Everything in this multi-user.target.wants directory is started on normal bootup.

# Simple Example

Inspeqtor's service unit file in `/usr/lib/systemd/system/inspeqtor.service` is straightforward to understand:

```
[Unit]
# don't start until the network and logging subsystems are available
After=syslog.target network.target

# For more info, see:
# http://0pointer.de/public/systemd-man/systemd.service.html
# http://0pointer.de/public/systemd-man/systemd.exec.html
[Service]
Type=simple
ExecStart=/usr/bin/inspeqtor -c /etc/inspeqtor -s /var/run/inspeqtor.sock
# allow `systemctl reload inspeqtor`
ExecReload=/bin/kill -HUP $MAINPID
# Inspeqtor logs to STDOUT, route that output to the system's syslog daemon
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=inspeqtor
# need to set these if you want systemd to restart the service if it crashes!
RestartSec=1
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

## Installation

When installed, Inspeqtor runs the following commands:

```
# pull in the latest unit files
systemctl daemon-reload

# ensure the symlink is created in /etc/systemd
systemctl enable inspeqtor

# start or restart inspeqtor as necessary
systemctl restart inspeqtor
```

# More Examples

See your own system's `/usr/lib/systemd/system` directory for more examples.
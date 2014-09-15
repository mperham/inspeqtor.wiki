Inspeqtor is designed for developers running business-critical services on a machine.  It can answer questions like:

* Is my application leaking or using too much memory?
* Is my service burning too much CPU time?
* Are my disks running out of space?
* Is my machine swapping to disk, hurting performance?
* Is my host overloaded with work?

It does this by scanning important machine and process metrics every 15 seconds and comparing them to simple rules you define.

## Installation

Inspeqtor requires a 64-bit install of Linux 3.0+.  I test Inspeqtor on CentOS 7 and Ubuntu 14.04 LTS servers.

Inspeqtor binaries are available via [packagecloud.io](https://packagecloud.io).  Go to the Inspeqtor release repository, install it for your platform and then install the `inspeqtor` package.

### Ubuntu / Debian

```
# add packagecloud
sudo apt-get update
sudo apt-get install inspeqtor
```

### CentOS / Fedora

```
# add packagecloud
yum install inspeqtor
```

## Control

To start or stop Inspeqtor:

### CentOS 6 / Ubuntu with Upstart

```
start inspeqtor
stop inspeqtor
restart inspeqtor
```

Inspeqtor logs to STDOUT only.  It's up to the operating system and init system to send that output somewhere.  In Ubuntu 14.04 LTS, Inspeqtor's log output goes to `/var/log/upstart/inspeqtor.log`.

### CentOS 7 with systemd

```
systemctl start inspeqtor
systemctl stop inspeqtor
systemctl restart inspeqtor
```

Inspeqtor logs to STDOUT only.  It's up to the operating system and init system to send that output somewhere.  In CentOS 7, Inspeqtor's log output goes to `/var/log/messages`.


## Customize

Once installed, you'll now need to customize Inspeqtor:

1. Update Inspeqtor's [/etc/inspeqtor/inspeqtor.conf](Global-Configuration) config file so it can send you alerts.
2. Add [*.inq](INQ-Configuration) files in /etc/inspeqtor/conf.d to monitor your services and host.
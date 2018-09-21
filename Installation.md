## Ubuntu 14.04, 16.04, 18.04

Download the appropriate .DEB for your system from [[https://github.com/mperham/inspeqtor/releases]].

```
sudo apt-get install inspeqtor
```

## CentOS 6.5 and 7

Download the appropriate .RPM for your system from [[https://github.com/mperham/inspeqtor/releases]].

```
sudo yum install -y nc inspeqtor
```

Inspeqtor requires a 64-bit install of Linux 3.0+.  Inspeqtor binaries are available via [the release page](https://github.com/mperham/inspeqtor/releases).

Inspeqtor runs as `root:adm`.  Add your user to the `adm` group and you won't need to use sudo to communicate with Inspeqtor:

```
sudo usermod -a -G adm $USER
```

## Control

To start or stop Inspeqtor:

### Upstart-based systems

```
initctl start inspeqtor
initctl stop inspeqtor
initctl restart inspeqtor
```

Inspeqtor logs to stdout.  It's up to the operating system and init system to send that output somewhere.  In Ubuntu 14.04 LTS, Inspeqtor's log output goes to `/var/log/upstart/inspeqtor.log`.

### Systemd-based systems

```
systemctl start inspeqtor
systemctl stop inspeqtor
systemctl restart inspeqtor
```

Inspeqtor logs to syslog.  It's up to the operating system and init system to send that output somewhere.  In CentOS 7, Inspeqtor's syslog output goes to `/var/log/messages`.


## Customize

Once installed, you'll now need to customize Inspeqtor:

1. Update Inspeqtor's [/etc/inspeqtor/inspeqtor.conf](Global-Configuration) config file so it can send you alerts.
2. Add [*.inq](INQ-Configuration) files in /etc/inspeqtor/services.d to monitor your services.
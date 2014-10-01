Inspeqtor is opinionated software and tries to guide you to build better, more reliable applications.  Because of this, Inspeqtor does not support the legacy /etc/init.d system as it's an inconsistent relic of the 1980s that should not be used anymore: no sane developer should need 100 line bash scripts and PID files to track and manage services.

I have documentation on [[Upstart]] and [[Systemd]] if you want to learn how to control your services with a more modern init system.  However many people have legacy services still using init.d.  Inspeqtor Pro does support init.d-based services.  For this we need a PID file.

## PID Files, easy

If you have a service named `apache2` in /etc/init.d and it exposes a PID file in `/var/run/apache2.pid` or `/var/run/apache2/apache2.pid`, then Inspeqtor Pro will automatically find and monitor the process.

```
check service apache2
  if memory:rss > 500m then alert
```

## PID Files, slightly less easy

If you have a service named `website` in /etc/init.d and it exposes a PID file in `/opt/website/shared/tmp/pids/unicorn.pid`, then you need to tell Inspeqtor Pro where to find the PID file:

```
check service website with pidfile /opt/website/shared/tmp/pids/unicorn.pid
  if memory:rss > 500m then alert
```

## Caveats

If you want Inspeqtor Pro to be able to restart your service, the init.d script must handle the restart verb, i.e. `/etc/init.d/<service> restart`.
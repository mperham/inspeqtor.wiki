Upstart is the init system used by CentOS 6 and previous Ubuntu releases.  CentOS 7 and future Ubuntu releases (14.10 and up) use systemd instead.

Using upstart to manage your service isn't hard.  You'll create a file `/etc/init/<service>.conf` with instructions telling Upstart how to start and stop your service.  Here's a few examples to get you started building your own Upstart integration.

## Inspeqtor

Inspeqtor's own Upstart integration in `/etc/init/inspeqtor.conf` is pretty simple:

```
# start Inspeqtor when the machine boots and local disks have been mounted
start on local-filesystems
# stop Inspeqtor when shutting down the machine
stop on runlevel [016]

# if Inspeqtor does not exit cleanly (i.e. via initctl stop inspeqtor), respawn it
respawn

# limit Upstart to 5 restarts within 5 seconds
# this is useful if your daemon crashes on startup
respawn limit 5 5

# run inspeqtor with this command
exec /usr/bin/inspeqtor -c /etc/inspeqtor -s /var/run/inspeqtor.sock
```

## Sidekiq

Sidekiq is a Ruby-based daemon.  It can be a little more complicated to start a Ruby daemon if you are using something like RVM, rbenv or chruby to manage your rubies.  We'll need to declare a custom script to handle the setup.

```
start on runlevel [2345]
stop on runlevel [016]

# start Sidekiq under a non-root user
setuid deploy
setgid deploy
env HOME=/home/deploy

# explained above
respawn
respawn limit 3 30

# Allow a TERM signal from any source to stop Sidekiq cleanly.
# TERM is sent by sidekiqctl when stopping.
# Without declaring these as normal exit codes, it will respawn.
normal exit 0 TERM

script
# scripts run in /bin/sh by default
# respawn as bash so we can source in rbenv
exec /bin/bash <<EOT
  # use syslog for logging
  exec &> /dev/kmsg

  # pull in system rbenv
  source /etc/profile.d/rbenv.sh

  cd /opt/myapp/current
  # we are using a Bundler binstub to start Sidekiq
  exec bin/sidekiq -e production
EOT
end script
```
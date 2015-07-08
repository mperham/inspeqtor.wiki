Upstart is the init system used by CentOS 6, Ubuntu 12.04 and 14.04 releases.  CentOS 7 and future Ubuntu releases (14.10 and up) use [[Systemd]] instead.

Using upstart to manage your service isn't hard.  You'll create a file `/etc/init/<service>.conf` with instructions telling Upstart how to start and stop your service.  Here's a few examples to get you started building your own Upstart integration.

## Inspeqtor

Inspeqtor's own Upstart integration in [`/etc/init/inspeqtor.conf`](https://github.com/mperham/inspeqtor/blob/master/packaging/root/usr/share/inspeqtor/init/inspeqtor.conf) is pretty simple.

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

script
# scripts run in /bin/sh by default
# respawn as bash so we can source in rbenv
exec /bin/bash <<EOT
  # pull in system rbenv
  source /etc/profile.d/rbenv.sh

  cd /opt/myapp/current
  # we are using a Bundler binstub to start Sidekiq
  exec bin/sidekiq -e production
EOT
end script
```

## puma

[How to use `reload` to do phased restarts in puma with Inspeqtor](https://github.com/mperham/inspeqtor/issues/99).

## More?

The [Upstart Cookbook](http://upstart.ubuntu.com/cookbook/) is the canonical source of documentation on Upstart.  Take a look at the .conf files in /etc/init for other examples.
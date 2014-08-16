Inspeqtor is written in Go and compiles to a single binary installed to `/usr/bin/inspeqtor`.  It opens a Unix socket for runtime commands at `/var/run/inspeqtor.sock`.  Log files are found in `/var/log/inspeqtor` and are automatically rotated.

## Control

Inspeqtor depends on runit to start Inspeqtor at boot and keep it running.  runit keeps a pid file in `/etc/service/inspeqtor/supervise/pid` and automatically manages Inspeqtor's log output.

## Running as Root?

Inspeqtor doesn't insist that it run as root, but most systems require it to run as root to control services via an init system.  At this point in time, Inspeqtor never writes anything to disk except to open the Unix socket.
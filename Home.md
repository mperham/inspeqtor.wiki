Inspeqtor is a next generation system and process monitoring daemon, designed as a replacement/alternative to monit.


Design

**Inspeqtor** runs as a system service and monitors arbitrary processes and system metrics running on a single host.

Types
 - System (loadavg, CPU, swap)
 - Application
   - Deploy
     - Timeout
     - Services affected
 - Services
   - Type: upstart, systemd, init.d
   - Inspeqtor does **not** execute arbitrary cmds, only (re)starts supported types of service

Checks
 - existence
 - max RSS
 - max CPU

Notifications
 - Email
 - Webhook


Deploy mode
 - Signal an app deploy start
 - Inspeqtor will ignore all PID changes and existence checks during the deploy period
 - Signal an app deploy end or timeout
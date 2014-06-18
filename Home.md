Inspeqtor is a next generation system and process monitoring daemon, designed as a replacement/alternative to monit.


Design

**Inspeqtor** runs as a system service and monitors arbitrary processes and system metrics running on a single host.

Types
 - System (loadavg, CPU, swap)
 - Application
   - Deploy
     - Time window
     - services affected
 - Services
   - Type: upstart, systemd, init.d
   - Inspeqtor does **not** execute arbitrary cmds, must be a supported type of service

Checks
 - existence
 - max RSS
 - max CPU

Notifications
 - Email
 - Webhook


New features:
Deploy mode

Signal an app deploy, inspeqtor will ignore all PID changes and existence checks during the deploy period.
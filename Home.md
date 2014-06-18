Inspeqtor is a next generation system and process monitoring daemon, designed as a replacement/alternative to monit.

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

Signal a deploy, inspeqtor will ignore all PID changes and existence checks during the deploy period.
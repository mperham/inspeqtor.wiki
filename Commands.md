Inspeqtor opens a Unix socket at `/var/run/inspeqtor.sock` to accept commands from localhost.

## Supported Commands

- **start deploy** - silences Inspeqtor for `deploy_length` seconds or until **finish deploy** is sent.  Inspeqtor will not trigger any actions (e.g. alert, restart, etc)
- **finish deploy** - tells Inspeqtor to start evaluating rule thresholds and triggering actions.
- **info** - prints out a summary of all tracked metrics and their current status

Run a command via `inspeqtorctl <command>`.
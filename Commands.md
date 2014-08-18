Inspeqtor opens a Unix socket at `/var/run/inspeqtor.sock` to accept commands from localhost.

## Supported Commands

- **start deploy** - silences Inspeqtor for `deploy_length` seconds or until **finish deploy** is sent.
- **finish deploy** - tells Inspeqtor to start evaluating rule thresholds and triggering actions.
- **info** - prints out a summary of all rules and their status
- **♡** - spreads the love!

Run a command via `echo <cmd> | nc -U /var/run/inspeqtor.sock`
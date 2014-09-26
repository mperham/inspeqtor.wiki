## Supported Commands

- **start deploy** - silences Inspeqtor for `deploy_length` seconds or until **finish deploy** is sent.  Inspeqtor will not trigger any actions (e.g. alert, restart, etc)
- **finish deploy** - tells Inspeqtor to start evaluating rule thresholds and triggering actions.
- **status** - prints out a summary of all tracked metrics and their current status
- **spark** ["host"|<servicename>] <metricname> - prints out a sparkline graph of the metric data in your terminal

Run a command via `inspeqtorctl <command>`.

## Examples

```
inspeqtorctl status
inspeqtorctl spark mysql memory(rss)
inspeqtorctl spark host cpu
```
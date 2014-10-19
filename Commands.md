## Supported Commands

- **start deploy** - silences Inspeqtor for `deploy_length` seconds or until **finish deploy** is sent.  Inspeqtor will not trigger any actions (e.g. alert, restart, etc)
- **finish deploy** - tells Inspeqtor to start evaluating rule thresholds and triggering actions.
- **status** - prints out a summary of all tracked metrics and their current status
![status](http://www.mikeperham.com/wp-content/uploads/2014/09/Screen-Shot-2014-09-29-at-10.15.39.png)
- **show ["host"|servicename] metricname** - prints out a sparkline graph of the metric data in your terminal
![show](http://www.mikeperham.com/wp-content/uploads/2014/09/Screen-Shot-2014-09-26-at-10.39.09.png)
- **export** - dump the latest collected metrics as JSON.

Run a command via `inspeqtorctl <command>`.

## Examples

```
inspeqtorctl status
inspeqtorctl show mysql memory:rss
inspeqtorctl show host load:1
```



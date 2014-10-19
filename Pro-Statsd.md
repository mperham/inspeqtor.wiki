Inspeqtor Pro can send all collected metrics to [Statsd](https://github.com/etsy/statsd) for distribution to Graphite, [Librato](http://librato.com), [Datadog](http://datadoghq.com) or any other statsd-friendly service.

## Configuration

In your global `/etc/inspeqtor/inspeqtor.conf`, add the following `set`:

```
set statsd_location localhost:8125
```

That's it.  Done.  Metrics will be sent every cycle.
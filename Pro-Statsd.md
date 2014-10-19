Inspeqtor Pro can send all collected metrics to [Statsd](https://github.com/etsy/statsd) for distribution to Graphite, [Librato](http://blog.librato.com/posts/statsd), [Datadog](http://docs.datadoghq.com/guides/dogstatsd/) or any other statsd-friendly service.

## Configuration

In your global `/etc/inspeqtor/inspeqtor.conf`, point Inspeqtor Pro to your Statsd listen address:

```
set statsd_location localhost:8125
```

That's it.  Metrics will be sent every cycle.
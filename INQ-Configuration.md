## Services

An .inq file in `/etc/inspeqtor/conf.d/$NAME.inq` corresponds to a service you want to monitor and the set of rules to be verified during each cycle.  The generic format:

```
check service $NAME [with owner $TEAMNAME]
  if $METRIC $OP $THRESHOLD [for $COUNT cycles] then $ACTIONS
```

Here's an example:

```
check service memcached with owner ops
  if memory(rss) > 1200m for 4 cycles then alert
  if cpu(user) > 40% for 2 cycles then restart
```

* NAME must be the exact name of the service as controlled by your init system.
* TEAMNAME is optional, use it to route all alerts for this service to a non-default route.
* METRIC will be one of the metrics listed on the [[Metrics]] page.
* OP must be > or <.
* THRESHOLD is a raw number, percent or suffixed with k, m, g, t, or p
* COUNT means the rule won't trigger actions unless it fails multiple cycles in a row
* ACTIONS tell Inspeqtor what to do once the rule fails.  There are only two available actions: `alert [TEAMNAME]` or `restart`

## Host

Inspeqtor reserves `/etc/inspeqtor/conf.d/host.inq` for host-specific rules.  The syntax is almost identical as with services:

```
check host [with owner $TEAMNAME]
  if $METRIC $OP $THRESHOLD [for $COUNT cycles] then alert
```

Two differences versus services:

* The metrics available to check are different (it makes sense to check swap usage, it does not make sense to check memory usage)
* Inspeqtor cannot restart the host if a rule fails.  The only action available is `alert [TEAMNAME]`

Next: [[Metrics]]
Inspeqtor has two configurations: global and inq.

# Global

Global configuration resides in `/etc/inspeqtor/inspeqtor.conf`.  There is where you configure alert routes and other miscellaneous elements.

## Alert Routes

When you want Inspeqtor to alert someone, you've got to tell it how.  An alert route tells Inspeqtor how to contact a team.  The generic syntax looks like this:

```
send alerts [to $TEAMNAME] via $CHANNEL with $KEY $VALUE, $KEY $VALUE
```

* TEAMNAME - if you don't include `to $TEAMNAME`, it indicates this is the default alert route.
* CHANNEL - Inspeqtor supports two channels: `email` and `gmail`.  `gmail` is just an alias for email which automatically fills in Google's SMTP setup for you.
* KEY/VALUE - allow you to configure various elements of the channel

NB: Values are somewhat limited in the characters they can contain.  No whitespace, quotes, etc so an [XKCD-style password](https://xkcd.com/936/) won't work.  Sorry about that, improvements to the global grammar file in `conf/global/format.bnf` are welcomed.


### gmail

```
send alerts to ops 
  via gmail with username mygmail@example.com, password foobarBaz, email ops@example.com
```

### email

```
send alerts to accounting 
  via email with username bubba, password foobarBaz, hostname smtp.example.com, email accounting@example.com
```

Your SMTP server must accept TLS connections on port 587.

## Miscellaneous

Use `set $KEY $VALUE` to twiddle various knobs that Inspeqtor exposes.

```
set deploy_length 300
set cycle_time 15
set log_level info
```

# Inq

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
* ACTIONS tell Inspeqtor what to do once the rule fails.

## Host

Inspeqtor reserves `/etc/inspeqtor/conf.d/system.inq` for host-specific rules.  The syntax is almost identical as with services:

```
check host [with owner $TEAMNAME]
  if $METRIC $OP $THRESHOLD [for $COUNT cycles] then alert
```

Two differences versus services:

* The metrics available to check are different (it makes sense to check swap usage, it does not make sense to check memory usage)
* Inspeqtor cannot restart the host if a rule fails.  The only action available is `alert`
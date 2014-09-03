Inspeqtor supports monitoring standard process metrics: rss/vsz memory, user/system CPU, etc.  Inspeqtor Pro supports monitoring daemon-specific metrics.

# Supported Daemons

- [memcached](#memcached)
- [mysql](#mysql)
- [redis](#redis)

Customers are welcome to request support for additional daemons.  My policy is not to expose every single metrics possible but to pick the most relevant, useful **global** metrics someone might want to monitor.  Inspeqtor Pro will not monitor context-specific metrics.  If you want to monitor something context-specific in your daemon, that's a sign you should be using a more specific tool suited to monitoring that daemon (for example, the Percona Toolkit contains a large number of useful tools for monitoring MySQL).

You activate daemon-specific support by monitoring a daemon-specific metric in a rule for the given process.  Use `with` parameters so Inspeqtor Pro knows how to connect to the daemon correctly; the examples below show the available parameters and their default values.  Note that metrics are case-sensitive and Inspeqtor Pro does not change the metric name in any way from how the daemon outputs it.

# memcached

Inspeqtor Pro can monitor any metric output by memcached's `stats` command; a few I suggest you consider:

- curr_connections - the number of open connections to memcached
- cmd_get - number of get operations
- cmd_set - number of set operations

Determining the threshold for each metric is up to you, there's no "right" value for everyone.

```
check service memcached [with hostname localhost, port 11211]
  if memory(rss) > 1g then alert
  if memcached(curr_connections) > 200 then alert
```

# mysql

Inspeqtor Pro can monitor any metric output by mysql's `show status` command; a few I suggest you consider:

- Max_used_connections - The max number of connections that have been in use simultaneously since the server started.
- Open_files - the number of files mysql has open currently
- Slow_queries - the number of slow queries executed by the server
- Seconds_Behind_Master - the number of seconds the replication slave is behind the master

Determining the threshold for each metric is up to you, there's no "right" value for everyone.

```
check service percona-server [with hostname localhost, port 3306, username root, password <none>, socket /tmp/mysql.sock]
  if memory(rss) > 1g then alert
  if mysql(Queries) > 200 then alert
  if mysql(Seconds_Behind_Master) > 30 then alert
```

## Replication

Inspeqtor Pro's mysql support has special support to monitor replication, a common case you'll absolutely want to verify.  The `Seconds_Behind_Master` metric is available to monitor if the mysql instance is a slave.  If replication is not running mysql will return NULL for Seconds_Behind_Master; in this case, Inspeqtor Pro will return the special constant 999999, ensuring the rule will trigger if replication stops for some reason. 

# Redis

Inspeqtor Pro can monitor any metric output by `redis-cli info`; a few I suggest you consider:

- connected_clients - the number of open connections to Redis
- latest_fork_usec - how long did it take Redis to fork for persistence, slow forks could mean that Redis is too large and needs to be pruned or that the machine is overloaded.
- instantaneous_ops_per_sec - the number of operations performed by Redis in the previous second
- rdb_last_bgsave_time_sec - slow saves are indicative of an overloaded disk or Redis is too large
- used_memory_rss - the size of your Redis dataset in memory, it's important to know your average dataset size and monitor it to ensure you know when it inflates greatly, e.g. enqueuing 100,000 Sidekiq jobs.

Determining the threshold for each metric is up to you, there's no "right" value for everyone.

You activate the Redis support by monitoring a metric in the `redis` metric family.  Note the use of the `with` parameters so Inspeqtor Pro knows how to call `redis-cli` with the proper connection parameters.  The `with` parameters are optional: by default, Inspeqtor Pro will connect to localhost:6379 with no password.

```
check service redis-6379 [with hostname localhost, password <none>, port 6379, socket <none>]
  if memory(rss) > 1g then alert
  if redis(instantaneous_ops_per_sec) > 1000 then alert
```


Inspeqtor supports monitoring standard process metrics: rss/vsz memory, user/system CPU, etc.  Inspeqtor Pro supports monitoring daemon-specific metrics.

# Supported Daemons

- memcached
- mysql
- postgresql
- [redis](#redis)

Customers are welcome to request additional daemon support.

# Redis

There are a handful of really important metrics to monitor when running your own Redis instance.  Inspeqtor Pro can monitor any metric output by `redis-cli info`; a few I suggest you consider:

- connected_clients - the number of open connections to Redis
- latest_fork_usec - how long did it take Redis to fork for persistence, slow forks could mean that Redis is too large and needs to be pruned or that the machine is overloaded.
- instantaneous_ops_per_sec - the number of operations performed by Redis in the previous second
- rdb_last_bgsave_time_sec - slow saves are indicative of an overloaded disk or Redis is too large
- used_memory_rss - the size of your Redis dataset in memory, it's important to know your average dataset size and monitor it to ensure you know when it inflates greatly, e.g. enqueuing 100,000 Sidekiq jobs.

Determining the threshold for each metric is up to you, there's no "right" value for everyone.

You activate the Redis support by monitoring a metric in the `redis` metric family.  Note the use of the `with` parameters so Inspeqtor Pro knows how to call `redis-cli` with the proper connection parameters.  The `with` parameters are optional: by default, Inspeqtor Pro will connect to localhost:6379 with no password.

```
check service redis-6379 with password abc123, port 6379, socket /var/run/redis-6379.sock
  if memory(rss) > 1g then alert
  if redis(instantaneous_ops_per_sec) > 1000 then alert
```


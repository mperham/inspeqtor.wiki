Inspeqtor supports monitoring standard process metrics: rss/vsz memory, user/system CPU, etc.  Inspeqtor Pro supports monitoring daemon-specific metrics.

Want another daemon supported?  Open an issue and describe which metrics which would be useful to monitor.

# Supported Daemons

- [memcached](#memcached)
- [mysql](#mysql)
- [redis](#redis)
- [nginx](#nginx)

Customers are welcome to request support for additional daemons.  My policy is not to expose every single metrics possible but to pick the most relevant, useful **global** metrics someone might want to monitor.  Inspeqtor Pro will not monitor context-specific metrics.  If you want to monitor something context-specific in your daemon, that's a sign you should be using a more specific tool suited to monitoring that daemon (for example, the Percona Toolkit contains a large number of useful tools for monitoring MySQL).

You activate daemon-specific support by monitoring a daemon-specific metric in a rule for the given process.  Use `with` parameters so Inspeqtor Pro knows how to connect to the daemon correctly; the examples below show the available parameters and their default values.  Note that metrics are case-sensitive and Inspeqtor Pro does not change the metric name in any way from how the daemon outputs it except to turn any spaces to underscore (e.g. nginx's 'Active connections' -> 'Active_connections').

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

Inspeqtor Pro can monitor about 250 of the metrics output by mysql's `show status` command; a few I suggest you consider:

- Max_used_connections - The max number of connections that have been in use simultaneously since the server started.
- Open_files - the number of files mysql has open currently
- Slow_queries - the number of slow queries executed by the server
- Queries - the number of queries performed during the last cycle

Determining the threshold for each metric is up to you, there's no "right" value for everyone.

```
check service percona-server [with hostname localhost, port 3306, username root, password <none>, socket /tmp/mysql.sock]
  if memory(rss) > 1g then alert
  if mysql(Queries) > 200 then alert
  if mysql(Seconds_Behind_Master) > 30 then alert
```

## Replication

Inspeqtor Pro's mysql support includes the ability to monitor replication.  The `Seconds_Behind_Master` metric is available to monitor if the mysql instance is a slave.  If replication is not running mysql will return NULL for Seconds_Behind_Master; in this case, Inspeqtor Pro will return the special constant 999999, ensuring the rule will trigger if replication stops for some reason. 

# Redis

Inspeqtor Pro can monitor most of the metrics output by `redis-cli info`; a few I suggest you consider:

- connected_clients - the number of open connections to Redis
- latest_fork_usec - how long did it take Redis to fork for persistence, slow forks could mean that Redis is too large and needs to be pruned or that the machine is overloaded.
- instantaneous_ops_per_sec - the number of operations performed by Redis in the previous second
- rdb_last_bgsave_time_sec - slow saves are indicative of an overloaded disk or Redis is too large
- used_memory_rss - the size of your Redis dataset in memory, it's important to know your average dataset size and monitor it to ensure you know when it inflates greatly, e.g. enqueuing 100,000 Sidekiq jobs.

Determining the threshold for each metric is up to you, there's no "right" value for everyone.

```
check service redis-6379 [with hostname localhost, password <none>, port 6379, socket <none>]
  if memory(rss) > 1g then alert
  if redis(instantaneous_ops_per_sec) > 1000 then alert
```

# Nginx

Inspeqtor Pro can monitor the output of nginx's [http_stub_status module](http://nginx.org/en/docs/http/ngx_http_stub_status_module.html).  Example metrics:

- Active_connections - current number of active client connections including Waiting connections.
- accepts - total number of accepted client connections.
- handled - total number of handled connections. Generally, the parameter value is the same as accepts
  unless some resource limits have been reached (for example, the worker_connections limit).
- requests - total number of client requests.
- Reading - current number of connections where nginx is reading the request header.
- Writing - current number of connections where nginx is writing the response back to the client.
- Waiting - current number of idle client connections waiting for a request.

(Please note the inconsistent casing in the metric names when writing your rules)  Determining the threshold for each rule is up to you, there's no "right" value for everyone.

```
check service nginx [with hostname localhost, port 8080, endpoint /status]
  if memory(rss) > 1g then alert
  if nginx(Active_connections) > 500 then alert
  if nginx(requests) > 1000 then alert
```

Note this configuration says the status page can be found at `http://localhost:8080/status`.
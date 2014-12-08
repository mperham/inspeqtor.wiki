Inspeqtor supports monitoring metrics for popular bits of application infrastructure.

# Supported Daemons

- [memcached](#memcached)
- [mysql](#mysql)
- [redis](#redis)
- [nginx](#nginx)
- [postgresql](#postgresql)

My policy is not to expose every single metric possible but to pick the most relevant, useful **global** metrics someone might want to monitor.

Note that metrics are case-sensitive and Inspeqtor does not change the metric name in any way from how the daemon outputs it except to turn any spaces to underscore (e.g. nginx's 'Active connections' -> 'Active_connections').

Want support for another daemon?  Open an issue and tell me what you want to monitor.  I'd **love** to support apache, postgresql, mongodb, varnish, haproxy, etc.

Use `with` parameters so Inspeqtor knows how to connect to the daemon correctly; the examples below show the available parameters and their default values.

# memcached

Inspeqtor can monitor any metric output by memcached's `stats` command, e.g.:

- curr_connections - the number of open connections to memcached
- cmd_get - number of get operations
- cmd_set - number of set operations

Determining the threshold for each metric is up to you, there's no "right" value for everyone.

```
check service memcached with hostname localhost, port 11211
  if memory:rss > 1g then alert
  if memcached:curr_connections > 200 then alert
  if memcached:cmd_get > 1000/sec then alert
```

# mysql

Inspeqtor can monitor about 50 of the metrics output by mysql's `show status` command, e.g.:

- Seconds_Behind_Master - if this mysql instance is a slave, this will monitor replication lag
- Slow_queries - the number of slow queries executed by the server
- Queries - the number of queries performed during the last cycle
- Max_used_connections - The max number of connections that have been in use simultaneously since the server started.

Determining the threshold for each metric is up to you, there's no "right" value for everyone.

```
check service percona-server with hostname localhost, port 3306, username root, socket /tmp/mysql.sock
  if memory:rss > 1g then alert
  if mysql:Queries > 500/sec then alert
  if mysql:Seconds_Behind_Master > 30 then alert
```

## Replication

Inspeqtor's mysql support includes the ability to monitor replication.  The `Seconds_Behind_Master` metric is available to monitor if the mysql instance is a slave.  If replication is not running mysql will return NULL for Seconds_Behind_Master; in this case, Inspeqtor will return the special constant 999999, ensuring the rule will trigger if replication stops for some reason. 

# Redis

Inspeqtor can monitor most of the metrics output by `redis-cli info`, e.g.:

- connected_clients - the number of open connections to Redis
- latest_fork_usec - how long did it take Redis to fork for persistence, slow forks could mean that Redis is too large and needs to be pruned or that the machine is overloaded.
- instantaneous_ops_per_sec - the number of operations performed by Redis in the previous second
- rdb_last_bgsave_time_sec - slow saves are indicative of an overloaded disk or Redis is too large
- used_memory_rss - the size of your Redis dataset in memory, it's important to know your average dataset size and monitor it to ensure you know when it inflates greatly, e.g. enqueuing 100,000 Sidekiq jobs.

Determining the threshold for each metric is up to you, there's no "right" value for everyone.

```
check service redis-6379 with hostname localhost, port 6379, password fuzzy
  if memory:rss > 1g then alert
  if redis:connected_clients > 1000 then alert
  if redis:instantaneous_ops_per_sec > 1000 then alert
  if redis:latest_fork_usec > 100000 then alert
```

# Nginx

Inspeqtor can monitor the output of nginx's [http_stub_status module](http://nginx.org/en/docs/http/ngx_http_stub_status_module.html), e.g.:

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
check service nginx with hostname localhost, port 8080, endpoint /status
  if memory:rss > 100m then alert
  if nginx:Active_connections > 500 then alert
  if nginx:requests > 1000/sec then alert
```

Note this configuration says the status page can be found at `http://localhost:8080/status`.

# PostgreSQL

Inspeqtor can monitor a few custom Postgresql (**9.2+**) metrics.  Note that unlike MySQL, PostgreSQL does not have any "global" metrics so these metrics are calculated by Inspeqtor via custom SQL:

- **numbackends** `select sum(numbackends) from pg_stats_database` This corresponds to the total number of connections to your Postgresql instance.
- **rollbacks** `select sum(xact_rollback) from pg_stats_database` The count of transaction rollbacks
- **deadlocks** `select sum(deadlocks) from pg_stats_database` The count of deadlocks
- **blk_hit_rate** `select sum(blks_hit) / (sum(blks_read) + sum(blks_hit)) from pg_stats_database` Your overall block hit ratio, tells you if Postgresql needs more memory for cache
- **total_size** `select sum(pg_total_relation_size(pg_class.oid)) FROM pg_class LEFT JOIN pg_namespace N ON (N.oid = pg_class.relnamespace)	WHERE nspname NOT IN ('pg_catalog', 'information_schema') AND nspname !~ '^pg_toast' AND relkind IN ('r')` Total size of all Postgresql data
- **seq_scans** `select sum(seq_scan) from pg_stat_user_tables` The count of full table scans, indicating possible slow queries which require optimization

Determining the threshold for each rule is up to you, there's no "right" value for everyone.

```
check service postgresql with username root, database app_production, hostname localhost, port 5432
  if memory:rss > 100m then alert
  if postgresql:blk_hit_rate < 95% then alert
  if postgresql:total_size > 10g then alert
  if postgresql:numbackends > 100 then alert
```

If you need a password for Inspeqtor to connect as the given user, you need to create a [`/root/.pgpass`](http://www.postgresql.org/docs/current/static/libpq-pgpass.html) file.
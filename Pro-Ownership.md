With Inspeqtor Pro, you can route alerts for different components to different teams or specific team members.

## Global

In your global configuration, you add a new alert route for each team or team member with `send alerts to <NAME>`:

```
send alerts to mike via gmail with 
  to_email mike@example.com, username foobar, password foobar

send alerts to sysadmins via gmail with 
  to_email sysadmins@example.com, username foobar, password foobar

send alerts to analytics via gmail with 
  to_email analytics@example.com, username foobar, password foobar
```

## INQ

You can mark the host as owned by another team, perhaps your company's sysadmin team.  All host alerts will go to "sysadmins":

```
check host with owner sysadmins
  if ...
```

Of course you can mark a service as owned too.  Here "mike" will get all alerts for the "sidekiq" service:

```
check service sidekiq with owner mike
  if memory(rss) > 1g then alert
```

You can even route alerts for a specific rule, overriding the host/service owner.  "mike" owns the database but he knows that the analytics team is constantly running inefficient SQL queries and pegging the CPU so they should be notified, not him.

```
check service mysql with owner mike
  # alert analytics if they peg a CPU for more than a minute
  if cpu(user) > 95% for 4 cycles then alert analytics
```
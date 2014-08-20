Inspeqtor has two configurations: global and inq.

# Global

Global configuration resides in `/etc/inspeqtor/inspeqtor.conf`.  There is where you configure alert routes and other miscellaneous elements.

## Alert Routes

When you want Inspeqtor to alert someone, you've got to tell it how.  An alert route tells Inspeqtor how to contact a team.  The generic syntax looks like this:

```
send alerts [to $TEAMNAME] via $CHANNEL with $KEY $VALUE, $KEY $VALUE
```

If you don't include `to $ROUTE_NAME`, it becomes the default alert route.  Inspeqtor supports two channels: email and gmail.  `gmail` is just an alias for email which automatically fills in Google's SMTP setup for you.

NB: Values are somewhat limited in the characters they can contain.  No whitespace, quotes, etc so an [XKCD-style password](https://xkcd.com/936/) won't work.  Sorry about that, improvements to the global grammar file in `conf/global/format.bnf` are welcomed.


### gmail

```
send alerts to ops via gmail with username mygmail@example.com, password foobarBaz, email ops@example.com
```

### email

```
send alerts to accounting via email with username bubba, password foobarBaz, hostname smtp.example.com, email accounting@example.com
```

Your SMTP server must accept TLS connections on port 587.

## 
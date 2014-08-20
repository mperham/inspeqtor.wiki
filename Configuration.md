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
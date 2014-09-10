In Inspeqtor you "route" alerts to a "team" via a "channel", e.g. `send alerts to <team> via <channel>`.  Inspeqtor only supports email as a channel.  Inspeqtor Pro adds support for other channels besides email.

# Slack

Configure Inspeqtor Pro to send some or all alerts to your team's [Slack](http://slack.com/) chat room:

1. Create a new `Incoming Webhook` integration on your Integrations page: `https://$TEAMNAME.slack.com/services/new`.  Note the token for the created integration.
2. Add an entry to your `/etc/inspeqtor/inspeqtor.conf` for the integration:

```
send alerts to slack_room
  via slack with team $TEAMNAME, token $TOKEN, icon_emoji ghost
```

and then send specific alerts to it:

```
if memory(rss) > 100m then alert slack_room, restart
```

Or even make all alerts go to Slack by default:

```
send alerts
  via slack with team $TEAMNAME, token $TOKEN
```

# Want Another?

Customers can request support for other services.  What services do you use to collaborate?  HipChat?  FlowDock?  Campfire?  IRC?  Another?
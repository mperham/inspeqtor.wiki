Inspeqtor Pro has the ability to send alerts to other channels besides email.

# Slack

Configure Inspeqtor Pro to send some or all alerts to your team's [Slack](http://slackhq.com/) chat room:

1. Create a new `Incoming Webhook` integration on your Integrations page: `https://<teamname>.slack.com/services/new`.  Note the token for the created integration.
2. Add an entry to your `/etc/inspeqtor/inspeqtor.conf` for the integration:

```
send alerts to slack_room
  via slack with team <teamname>, token <yourtoken>
```

and then send specific alerts to it:

```
if memory(rss) > 100m then alert slack_room, restart
```

Or even make all alerts go to Slack by default:

```
send alerts
  via slack with team <team>, token <yourtoken>
```

# Want Another?

Customers can request support for other services.  What services do you use to collaborate?  HipChat?  FlowDock?  Campfire?  IRC?  Another?
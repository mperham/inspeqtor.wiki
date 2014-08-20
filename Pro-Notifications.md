Inspeqtor Pro has the ability to send alerts to other channels besides email.

# Slack

Configure Inspeqtor Pro to send some or all alerts to your team's Slack chat room:

1. Create a new `Incoming Webhook` integration on your Integrations page: `https://<team>.slack.com/services/new`.  Note the token for the created integration.
2. Add an entry to your `/etc/inspeqtor/inspeqtor.conf` for the integration:

```
send alerts to slack_room
  via slack with team <team>, token <yourtoken>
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
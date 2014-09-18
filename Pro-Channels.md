In Inspeqtor you send alerts via a "channel", e.g. `send alerts via <channel>`.  Inspeqtor only supports email as a channel.  Inspeqtor Pro adds support for other channels besides email.

# Slack

Configure Inspeqtor Pro to send some or all alerts to your org's [Slack](http://slack.com/) chat room:

1. Create a new `Incoming Webhook` integration on your Integrations page: `https://$TEAMNAME.slack.com/services/new`.  Note the token for the created integration.
2. Add an entry to your `/etc/inspeqtor/inspeqtor.conf` for the integration:

```
send alerts to slack_room
  via slack with team $TEAMNAME, token $TOKEN, icon_emoji ghost
```

and then make it the owner or send specific alerts to it:

```
check service memcached with owner slack_room
  if memory(rss) > 100m then alert, restart
```

Or even make all alerts go to Slack by default:

```
send alerts
  via slack with team $TEAMNAME, token $TOKEN
```

# Campfire

Configure Inspeqtor Pro to send some or all alerts to your org's [Campfire](https://www.campfirenow.com/) chat room:

1. Note your team name and Room ID in your campfire URL: `https://$TEAMNAME.campfirenow.com/room/$ROOMID`.
2. Go to the "My Info" page for the Campfire user you want Inspeqtor to use to speak in the room and note that user's API authentication token.
3. Add an entry to your `/etc/inspeqtor/inspeqtor.conf` for the integration:

```
send alerts to campfire_room
  via campfire with team $TEAMNAME, room $ROOMID, token $TOKEN
```

and then give it ownership or send specific alerts to it:

```
check service memcached with owner ops_campfire
  if memory(rss) > 100m then alert ops_campfire, restart
```

Or even make all alerts go to Campfire by default:

```
send alerts
  via campfire with team $TEAMNAME, room $ROOMID, token $TOKEN
```

# Want Another?

Customers can request support for other services.  What services do you use to collaborate?  HipChat?  FlowDock?  IRC?  Another?
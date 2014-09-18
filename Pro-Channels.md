In Inspeqtor you send alerts via a "channel", e.g. `send alerts via <channel>`.  Inspeqtor only supports email as a channel.  Inspeqtor Pro adds support for other channels besides email.

* [Slack](#slack)
* [Campfire](#campfire)
* [HipChat](#hipchat)
* [Flowdock](#flowdock)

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

# HipChat

Configure Inspeqtor Pro to send some or all alerts to your org's [HipChat](https://www.hipchat.com/) chat room:

1. Note your Room ID by going to your Room's Chat History and look at the URL: `https://YOURORG.hipchat.com/history/room/$ROOMID`.
2. Create a Notification token for Inspeqtor using the v1 API page `https://YOURORG.hipchat.com/admin/api`.  Note the token.
3. Add an entry to your `/etc/inspeqtor/inspeqtor.conf` for the integration:

```
send alerts to ops_room
  via hipchat with room $ROOMID, token $TOKEN
```

and then give it ownership or send specific alerts to it:

```
check service memcached with owner ops_room
  if memory(rss) > 100m then alert ops_room, restart
```

Or even make all alerts go to HipChat by default:

```
send alerts
  via hipchat with room $ROOMID, token $TOKEN
```

# Flowdock

Configure Inspeqtor Pro to send some or all alerts to your org's [Flowdock](https://www.flowdock.com/) chat room:

1. Find the Flow API token for your Flow by going to Settings > Inbox Settings.  Note the token.
3. Add an entry to your `/etc/inspeqtor/inspeqtor.conf` for the integration:

```
send alerts to ops_flow
  via flowdock with token $TOKEN
```

and then give it ownership or send specific alerts to it:

```
check service memcached with owner ops_flow
  if memory(rss) > 100m then alert ops_flow, restart
```

Or even make all alerts go to HipChat by default:

```
send alerts
  via flowdock with token $TOKEN
```

# Want Another?

Open an issue to request support for other services.
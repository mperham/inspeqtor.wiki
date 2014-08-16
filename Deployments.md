Inspeqtor's main use case is monitoring the host machine and the critical processes on that host.  These critical processes can change frequently if, for example, you are a developer deploying functional changes to your application server.  In this case, change is normal, expected and "anything goes".  Inspeqtor is designed to ignore all rules monitoring during a deploy window.

## Triggering a Deploy

Inspeqtor accepts commands via its command socket, usually found at `/var/run/inspeqtor.sock`.  To tell Inspeqtor a deploy is starting:

```
echo start deploy | nc -U /var/run/inspeqtor.sock
```

To tell Inspeqtor a deploy is finished:

```
echo finish deploy | nc -U /var/run/inspeqtor.sock
```

Fun fact: Inspeqtor only looks at the first character of the input so `s` and `f` are the start and finish deploy commands.  The longer input just makes it easier to comprehend.
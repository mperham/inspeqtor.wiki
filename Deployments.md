Inspeqtor's main use case is monitoring the host machine and the critical processes on that host.  These critical processes can change frequently if, for example, you are a developer deploying functional changes to your application server.  In this case, change is normal, expected and "anything goes".  Inspeqtor is designed to ignore all rules monitoring during a deploy window and resume monitoring once a deploy is finished.

## Triggering a Deploy

Inspeqtor accepts commands via its command socket, usually found at `/var/run/inspeqtor.sock`.  To tell Inspeqtor a deploy is starting:

```
echo start deploy | nc -U /var/run/inspeqtor.sock
```

To tell Inspeqtor a deploy is finished:

```
echo finish deploy | nc -U /var/run/inspeqtor.sock
```

By default, the deploy silence will time out after 5 minutes if you don't send the finish command.  You can adjust this timeout length with `set deploy_length <seconds>` in inspeqtor.conf.

Fun fact: Inspeqtor only looks at the first character of the input so `s` and `f` are the start and finish deploy commands.  The longer input just makes it easier to understand.  You could just as easily send `snuggle bear` and `frozen kumquat` if you want to confuse and anger your coworkers.
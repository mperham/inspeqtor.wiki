Inspeqtor's main use case is monitoring the host machine and the critical processes on that host.  These critical processes can change frequently if, for example, you are a developer deploying functional changes to your application server.  In this case, change is normal, expected and "anything goes".  Inspeqtor should ignore all rules monitoring during a deploy window.

Inspeqtor accepts commands via its command socket, usually found at `/var/run/inspeqtor.sock`.  You send it commands like so:

```
echo start deploy | nc -U /var/run/inspeqtor.sock
# run a bunch of commands
echo finish deploy | nc -U /var/run/inspeqtor.sock
```

Fun fact: Inspeqtor only looks at the first character of the input so `s` and `f` are the start and finish deploy commands.
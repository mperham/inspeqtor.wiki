Recurring jobs are a common requirement in applications: process new data hourly, clean up temporary files daily, create a monthly accounting report, etc.  Often though you don't know if these recurring jobs fail to process, bugs happen and they can cause jobs to silently fail.  Inspeqtor provides a recurring check for easy alerting if your recurring job does not complete as scheduled.

## Configuration

```
check tasks [with owner ops]
  processNew hourly,
  cleanUp daily,
  accountingReport weekly
```

## Signaling a Job

When your application runs a job, it should signal **successful completion** to Inspeqtor with the `job $NAME` command: `echo 'job cleanUp' | nc -U /var/run/inspeqtor.sock`

If Inspeqtor does not see a signal for each job within the specified window, it will fire off an alert.
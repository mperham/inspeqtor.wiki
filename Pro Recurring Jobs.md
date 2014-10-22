Applications often run dozens of recurring jobs (aka cron jobs) for batch processing.  Do you know if your jobs are running successfully or possibly exiting silently with an error?  As you deploy new changes, code can break and jobs start to silently fail...

Inspeqtor Pro will verify that a recurring job has run within a given time period.  If it does not get a job notification, Inspeqtor Pro will send an alert.

## Configuration

Place one or more .inq files in `/etc/inspeqtor/jobs.d` like this:

```
check jobs
  temp_cleanup happens every 5 minutes
  verify-deposits happens every hour
  process-credit-batches happens every day
```

The generic format is:

```
check job [with owner X]
  <name> happens every [N] [minute|minutes|hour|hours|day|days]
```
You just need to give the job a name and the recurring time window in which it will occur.  Unlike service rules where you say `if foo > 10 then alert <NAME>`, alerting is implicit and you can't target an owner.  Use `check jobs with owner <NAME>` if you want to target alerts to someone else.

## Notification

To notify Inspeqtor Pro that a recurring job ran, run `inspeqtorctl job_done <name>` as the last step in the job.  This will reset the countdown timer for that job and prevent an alert.  For example, in Ruby you can do this:

```ruby
job_name = "daily-bank-transfer"
output = `inspeqtorctl job_done #{job_name}`
raise "Unable to contact Inspeqtor: #{output}" if output.strip != "OK"
```
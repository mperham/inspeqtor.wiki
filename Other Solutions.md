Inspeqtor is not a unique snowflake, there are other packages that do similar things.  Why did I build Inspeqtor if these things already exist?

## Monit

Inspeqtor is heavily influenced by monit but is **designed for application engineers**.  I used Monit for the last 5 years to monitor server applications and it's the only thing that does what I want in an efficient, reliable package but it has several key problems:

* Does not understand the concept of a "deploy" where things are changing so it sends a lot of email for normal changes, leading to alert fatigue
* Running several operations in a row can arbitrarily fail: `monit: action failed -- Other action already in progress -- please try again later`
* Overly complex: lots of unnecessary features which aren't useful for application engineers

## Collectd

Collectd is designed to collect machine and process metrics and pipe them to a central aggregator, it was not designed to monitor metrics.  Rules were added well after the project started and are written in a weird "sortof-XML" format:

```
<Threshold>
   <Host "hostname">
     <Type "cpu">
       Instance "idle"
       FailureMin 10
     </Type>
   </Host>
 </Threshold>
```

The same rule in Inspeqtor:

```
check host
  if cpu(idle) < 10% then alert
```

I hope Inspeqtor's rules are simple to configure and easy to read by comparison.

## God, Bluepill, Supervisord

All of these tools require a Ruby or Python stack.  This adds complexity and more moving parts which can fail.

## Complexity

You'll notice a theme in much of the software I write: simplicity.  Complexity compounds exponentially as features are added; I've always believed in drawing a firm line in what my software does but also **what it won't do**.  Much of Inspeqtor's competition tries to be as pluggable and generic as possible to solve everyone's problem but making the product that little bit harder to use for everyone.

I hope people appreciate this focus and understand its value.
Inspeqtor is designed for developers running business-critical services on a machine.  It can answer questions like:

* Is my application leaking or using too much memory?
* Is my service burning too much CPU time?
* Are my disks running out of space?
* Is my machine swapping to disk, hurting performance?
* Is my host overloaded with work?

It does this by scanning important machine and process metrics every 15 seconds and comparing them to simple rules you define.

## Installation



## Control

To start or stop Inspeqtor:

```
sv start inspeqtor
sv stop inspeqtor
sv restart inspeqtor
```
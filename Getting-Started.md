The advice here is for radiators to be hosted on buildradiator.org, but will also work for your own instance, just change the domain in the commands below.

# Creating Radiators

```
$ curl -X POST -F 'stepNames=<FirstStep>,<SecondStep>,<etc>' \
    http://buildradiator.org/r/create
```
Look at the response that comes back and note the 'radiator code' (code). It will be something like `dca82kmq5m7skgt8ad`.

If you know all your [egress](https://en.wikipedia.org/wiki/Egress_filtering) IP addresses and want to restrict updating and viewing of your radiator to those IP
addresses, then add one more param:

```
$ curl -X POST -F 'stepNames=<FirstStep>,<SecondStep>,<etc>' \
    -F 'ips=111.222.111.222,123.123.123.123' http://buildradiator.org/r/create
```

Note: For all of the above, steps can have spaces in their name and be any case (as long as you're consistent) in using that in the update cycle, it will all work. 
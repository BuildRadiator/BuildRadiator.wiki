# Creating a radiator that anyone anywhere with the URL can see

Run this command for a new radiator:

```
$ curl -X POST -F 'stepNames=<FirstStep>,<SecondStep>,<etc>' \
    http://buildradiator.org/r/create
```
Look at the response that comes back and note the 'radiator code' (code). It will be something like `dca82kmq5m7skgt8ad`. Also note the 'secret' which is similar but slightly shorter (that one only the build engineers need to know).

# Creating a radiator that is locked down to certain TCP/IP addresses

If you know all your [egress](https://en.wikipedia.org/wiki/Egress_filtering) IP addresses and want to restrict updating and viewing of your radiator to those IP
addresses, then add one more param:

```
$ curl -X POST -F 'stepNames=<FirstStep>,<SecondStep>,<etc>' \
    -F 'ips=111.222.111.222,123.123.123.123' http://buildradiator.org/r/create
```

Note: For all of the above, steps can have spaces in their name and be any case (as long as you're consistent) in using that in the update cycle, it will all work. 
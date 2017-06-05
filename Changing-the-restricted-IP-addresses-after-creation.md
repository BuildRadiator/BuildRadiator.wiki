You may or may not have made some IP address restrictions during the original creation of a radiator.

You can change them, any time you like:

```
$ curl -X POST -F 'ips=111.222.111.222,123.123.123.123' -F 'secret=<secret>' \ 
      http://buildradiator.org/r/<radiatorCode>/updateIPs
``` 
Make sure you do this operation from an IP address that is already approved.
# In lieu of a plugin for your build technology
 
For all of the above, steps can have spaces in their name and be any case (as long as you're consistent). 
 
## Build  has started
  
```
$ curl -X POST -F 'build=<build num>' -F 'step=<step name>' http://<domain and port>/r/<radiatorCode>/startStep
```
^ The build implicitly starts too
 
## Step has passed
 
```
$ curl -X POST -F 'build=<build num>' -F 'step=<step name>' http://<domain and port>/r/<radiatorCode>/stepPassed
```

## Step has failed
 
```
$ curl -X POST -F 'build=<build num>' -F 'step=<step name>' http://<domain and port>/r/<radiatorCode>/stepFailed
```

## Build has been cancelled
 
```
$ curl -X POST -F 'build=<build num>' http://<domain and port>/r/<radiatorCode>/buildCancelled
```

# Maven Plugin

TODO - something in the style of https://github.com/takari/maven-profiler


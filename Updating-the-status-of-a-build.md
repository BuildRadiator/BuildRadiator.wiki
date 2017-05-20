# In lieu of a plugin for your build technology
 
## A build has started
  
```
$ curl -X POST -F 'build=<build num>' -F 'step=<step name>' \
    http://buildradiator.org/r/<radiatorCode>/startStep
```
^ The build implicitly starts too
 
## A build step has passed
 
```
$ curl -X POST -F 'build=<build num>' -F 'step=<step name>' \
    http://buildradiator.org/r/<radiatorCode>/stepPassed
```

## A build step has failed
 
```
$ curl -X POST -F 'build=<build num>' -F 'step=<step name>' \
    http://buildradiator.org/r/<radiatorCode>/stepFailed
```

## A build has been cancelled
 
```
$ curl -X POST -F 'build=<build num>' http://buildradiator.org/r/<radiatorCode>/buildCancelled
```

# Maven Plugin

TODO - something in the style of https://github.com/takari/maven-profiler


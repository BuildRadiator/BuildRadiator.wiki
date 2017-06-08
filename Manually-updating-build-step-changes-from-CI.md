## In lieu of a plugin/extension for your build technology
 
Note: The secret should not be checked into source-control. Jenkins users read about [Injecting Secrets into Jenkins Build Jobs](https://support.cloudbees.com/hc/en-us/articles/203802500-Injecting-Secrets-into-Jenkins-Build-Jobs).

### A build or a step for a build has started
  
```
$ curl -X POST -F 'build=<build id>' -F 'step=<step name>' -F 'secret=<secret>' \
    http://buildradiator.org/r/<radiatorCode>/startStep
```
 
Note: If the preceding step was not updated with `stepPassed` (below), then it is marked as passed anyway. Thus you can just do `startStep` for all your steps, apart from the last one which has to be `stepPassed`

### A build step has passed
 
```
$ curl -X POST -F 'build=<build id>' -F 'step=<step name>' -F 'secret=<secret>' \
    http://buildradiator.org/r/<radiatorCode>/stepPassed
```

### A build step has failed
 
```
$ curl -X POST -F 'build=<build id>' -F 'step=<step name>' -F 'secret=<secret>' \
    http://buildradiator.org/r/<radiatorCode>/stepFailed
```

### A build has been cancelled
 
```
$ curl -X POST -F 'build=<build id>' -F 'secret=<secret>' \
    http://buildradiator.org/r/<radiatorCode>/buildCancelled
```

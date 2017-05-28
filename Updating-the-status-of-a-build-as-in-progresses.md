# Plugins

[Build Radiator Event Spy](https://github.com/BuildRadiator/BuildRadiatorEventSpy) is an extension to Java's **Maven** build technology that will update `buildradiator.org` for the steps of a build, except build cancellation.

# In lieu of a plugin for your build technology
 
Note: The secret should not be checked into source-control. Jenkins users read about [Injecting Secrets into Jenkins Build Jobs](https://support.cloudbees.com/hc/en-us/articles/203802500-Injecting-Secrets-into-Jenkins-Build-Jobs).

## A build has started
  
```
$ curl -X POST -F 'build=<build id>' -F 'step=<step name>' -F 'secret=<secret>' \
    http://buildradiator.org/r/<radiatorCode>/startStep
```
 
## A build step has passed
 
```
$ curl -X POST -F 'build=<build id>' -F 'step=<step name>' -F 'secret=<secret>' \
    http://buildradiator.org/r/<radiatorCode>/stepPassed
```

## A build step has passed and another has started (single operation)
 
```
$ curl -X POST -F 'build=<build id>' -F 'pStep=<previous step name>' -F 'step=<step name>' -F 'secret=<secret>' \
    http://buildradiator.org/r/<radiatorCode>/stepPassedAndStartStep
```

## A build step has failed
 
```
$ curl -X POST -F 'build=<build id>' -F 'step=<step name>' -F 'secret=<secret>' \
    http://buildradiator.org/r/<radiatorCode>/stepFailed
```

## A build has been cancelled
 
```
$ curl -X POST -F 'build=<build id>' -F 'secret=<secret>' \
    http://buildradiator.org/r/<radiatorCode>/buildCancelled
```

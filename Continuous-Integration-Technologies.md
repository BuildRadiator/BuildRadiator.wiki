# Circle CI Service

You have to edit your `circle.yml` file. 

```
test:
  override:
    - your build command that includes some mechanism to update buildradiator.org
```

If you want to have a step that represents the Circle CI setup time (well some of it), then:

```
machine:
  post:
    - curl -X POST -F "build=${buildId}" -F "step=<step name for Circle CI startup>" -F "secret=${radiatorSecret}"  "https://buildradiator.org/r/${radiatorCode}/startStep"

```
In the settings for your Circle CI job, you'll need three or more env vars. See [here](https://circleci.com/gh/BuildRadiator/BuildRadiator/edit#env-vars) for the BuildRadiator itself that are needed for the Build Radiator Maven Extension. CIRCLE_BUILD_NUM is the env var that Circle CI sets per build


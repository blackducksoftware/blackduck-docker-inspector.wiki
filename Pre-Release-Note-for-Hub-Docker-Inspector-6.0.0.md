Docker Inspector 6.0.0 will introduce a new mode of execution: REST client mode. In it's original/default “command exec” mode, Docker Inspector executes a Docker Inspector command inside an image inspector container using the equivalent of a “docker exec” command. In the new (optional) REST client mode, instead of the exec, Docker Inspector makes a RESTful web service call to the image inspector container. Eventually, the original command exec mode will be phased out, replaced completely by REST client mode.

The advantages of the REST client mode: It will (when we are able to phase out the original command exec mode) enable significant downsizing and simplification of the Docker Inspector code, which should enable more rapid feature development and bug fixes, and make it easier for the open source community to participate in its development.

To the user, the noticeable differences in REST client mode are:
* Docker Inspector now uses 3 ports on the host machine. 
* The ports it uses are configurable, so in the case where the user wants to override the defaults, up to 3 additional properties must be set (via the command line or properties file).
* Performance: When inspecting very small images (such as alpine), Docker Inspector may take a little longer to run in REST client mode. However, you may be able to more than offset this difference by following the recommendation under Improving Performance below.

## Trying Docker Inspector 6.0.0-SNAPSHOT

### hub-docker-inspector.sh Users

To try the new (pre-release) version of Docker Inspector that has the new REST client mode, set environment variable DOCKER_INSPECTOR_VERSION to 6.0.0-SNAPSHOT:
```
     export DOCKER_INSPECTOR_VERSION=6.0.0-SNAPSHOT
```

This will cause hub-docker-inspector.sh to download and run the 6.0.0-SNAPSHOT version of the Hub Docker Inspector .jar. By default, this will run in command exec mode (the same as version 5.1.0). To try the new REST client mode using the default ports (9000, 9001, 9002): Add the following to the hub-docker-inspector.sh command line:
```
    --imageinspector.service.start=true
```

To adjust the ports used, also add the following to the command line:
```
    --imageinspector.service.port.alpine=<first available port>
    --imageinspector.service.port.alpine=<second available port>
    --imageinspector.service.port.alpine=<third available port>
```
    
For example:
* Command exec mode: `./hub-docker-inspector.sh --upload.bdio=false --output.path=/tmp/out --docker.image=alpine:latest`
* REST client mode: `./hub-docker-inspector.sh --upload.bdio=false --output.path=/tmp/out --docker.image=alpine:latest --imageinspector.service.start=true`

In REST client mode, some of the log messages will be different, but the results should be identical to command exec mode and version 5.1.0.

### Detect Users

To try the new (pre-release) version of Docker Inspector that has the new REST client mode, set environment variable DETECT_DOCKER_PASSTHROUGH_DOCKER_INSPECTOR_VERSION to 6.0.0-SNAPSHOT:
```
     export DETECT_DOCKER_PASSTHROUGH_DOCKER_INSPECTOR_VERSION=6.0.0-SNAPSHOT
```

This will cause hub-docker-inspector.sh (called from Detect) to download and run the 6.0.0-SNAPSHOT version of the Hub Docker Inspector .jar. By default, this will run in command exec mode (the same as version 5.1.0). To try the new REST client mode using the default ports (9000, 9001, 9002): Add the following to the hub-docker-inspector.sh command line:
```
    --detect.docker.passthrough.imageinspector.service.start=true
```

To adjust the ports used, also add the following to the command line:
```
    --detect.docker.passthrough.imageinspector.service.port.alpine=<first available port>
    --detect.docker.passthrough.imageinspector.service.port.alpine=<second available port>
    --detect.docker.passthrough.imageinspector.service.port.alpine=<third available port>
```
    
For example:
* Command exec mode: `./hub-detect.sh <Hub credentials arguments> --detect.docker.image=alpine:latest`
* REST client mode: `./hub-detect.sh <Hub credentials arguments> --detect.docker.image=alpine:latest --detect.docker.passthrough.imageinspector.service.start=true

In REST client mode, some of the log messages will be different, but the results should be identical to command exec mode and Hub Docker Inspector version 5.1.0.

## Improving Performance

By default, upon completion, Docker Inspector will stop and remove the image inspector container(s) that it used. In situations where containers should not be left behind (for example: CI system builds), this is the best mode. However, in situations where it is OK to leave containers running, Docker Inspector will run considerably faster (especially on the second and subsequent runs) if you tell it to leave image inspector containers running, by adding the following property to the command line:
```
    --cleanup.inspector.container=false
```
If you are using Detect, then you need to set that property by adding the following to the command line:
```
    --detect.docker.passthrough.cleanup.inspector.container=false
```

# Introduction

Docker Inspector 6.0.0 introduces a new “REST client” mode, where Docker Inspector interacts with the containers it uses via HTTP GET operations to REST APIs, rather than via docker exec operations as it has previously. We suggest you start testing and using the new REST client mode as soon as possible to help ensure a smooth transition. Information on how to use the new REST client mode can be found below. 

In REST client mode:
* Docker Inspector uses 3 ports on the host machine. It uses these ports to communicate with its own container-based services via HTTP GET operations on localhost URLs.
* The ports are configurable. In the case where you want to override the default ports, up to 3 additional properties must be set (via the command line or properties file).

# Using REST client mode in Docker Inspector 6.x

## hub-docker-inspector.sh users

To use the new REST client mode using the default ports (9000, 9001, 9002): Add the following to the hub-docker-inspector.sh command line:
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
* Docker exec mode: `./hub-docker-inspector.sh --upload.bdio=false --output.path=/tmp/out --docker.image=alpine:latest`
* REST client mode: `./hub-docker-inspector.sh --upload.bdio=false --output.path=/tmp/out --docker.image=alpine:latest --imageinspector.service.start=true`

In REST client mode, some of the log messages will be different, but the results should be identical to docker exec mode and version 5.1.0.

## Detect users

To use the new REST client mode using the default ports (9000, 9001, 9002): Add the following to the hub-docker-inspector.sh command line:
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
* Docker exec mode: `./hub-detect.sh <Hub credentials arguments> --detect.docker.image=alpine:latest`
* REST client mode: `./hub-detect.sh <Hub credentials arguments> --detect.docker.image=alpine:latest --detect.docker.passthrough.imageinspector.service.start=true

In REST client mode, some of the log messages will be different, but the results should be identical to docker exec mode and Hub Docker Inspector version 5.1.0.

# docker exec mode retirement plan

In Docker Inspector 6.x, Docker Inspector runs in docker exec mode by default (the same as 5.x). REST client mode is available as a new option.

In Docker Inspector 7.x, Docker Inspector will run in REST client mode by default, but it will be possible to enable docker exec mode by setting a property. Docker exec mode should only be used as a temporary workaround in case of problems running in REST client mode.

In Docker Inspector 8.x, Docker Inspector will only support REST client mode.  



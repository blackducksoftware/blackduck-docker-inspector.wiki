# Background

Hub Docker Inspector was designed for, and must continue to support, pure Docker environments. This provides some challenges running inside container application platforms like Kubernetes and OpenShift. Because the security model of container application platforms differs from that of the pure Docker environment that Hub Docker Inspector was designed for, Hub Docker Inspector (which is usually invoked via Hub Detect) must be run differently on these platforms.

The simplest way to run Hub Docker Inspector in a container application platform is to add arguments to the command line to instruct it to deploy the image inspector service.

This capability is currently only available in a snapshot version of Hub Docker Inspector. To try this version, set the appropriate environment variable as follows:
* If you are invoking Hub Docker Inspector directly: `export export DOCKER_INSPECTOR_VERSION=6.0.5-SNAPSHOT`
* If you are invoking Hub Docker Inspector via Detect: `export DETECT_DOCKER_PASSTHROUGH_DOCKER_INSPECTOR_VERSION=6.0.5-SNAPSHOT`

# Determining the image inspector service IP address

In this document, "service" refers to "web service" (not, say, "Kubernetes service", or "OpenShift service"). The web service is created using only Docker commands (docker create..., docker start...).

When you use the method described below, Hub Docker Inspector will start a container that runs a web service (the image inspector service). Hub Docker Inspector will then make requests to that service.  You will need to provide Hub Docker Inspector with the IP address of that service.

In the container application platforms tested so far, the IP address of the image inspector service is the IP address of the docker engine. You can convert the value of the environment variable DOCKER_HOST to the image inspector URL by changing the scheme to "http", and changing the port to "9002". For example, if the value of environment variable DOCKER_HOST is tcp://192.168.99.100:2376, then the image inspector URL is http://192.168.99.100:9002.

(In fact, that port is configurable, so if you specify different values for the image inspector ports when you run Hub Docker Inspector, you may need to adjust that port number accordingly.) 

# Running Hub Docker Inspector via Detect

To instruct Hub Docker Inspector, when invoked from Detect, to start and use the image inspector service in a container application platform, add the following arguments to the command line:
* `--detect.docker.passthrough.imageinspector.service.start=true`
* `--detect.docker.passthrough.imageinspector.service.url=http://<image inspector service IP address>:9002`

For example:
```
./hub-detect.sh --blackduck.hub.url=https://hub.mydomain.com --blackduck.hub.username=hubuser --blackduck.hub.password=hubpassword --detect.docker.passthrough.imageinspector.service.start=true --detect.docker.passthrough.imageinspector.service.url=http://999.999.999.999:9002  --detect.docker.image=alpine:latest
```

# Running Hub Docker Inspector directly

To instruct Hub Docker Inspector, when invoked from Detect, to start and use the image inspector service in a container application platform, add the following arguments to the command line:
* `--imageinspector.service.start=true`
* `--imageinspector.service.url=http://<image inspector service IP address>:9002`

For example:
```
./hub-docker-inspector.sh --hub.url=https://hub.mydomain.com --hub.username=hubuser --hub.password=hubpassword --imageinspector.service.start=true --imageinspector.service.url=http://999.999.999.999:9002 --docker.image=alpine:latest
```

# Background

Black Duck Docker Inspector can be run in pure Docker environments, or inside container application platforms like Kubernetes and OpenShift. Due to differences between these environments, Black Duck Docker Inspector (which is usually invoked via Detect) must be run differently in container application platforms.

The simplest way to run Black Duck Docker Inspector in a container application platform is to run it in Rest Client mode, and provide it with the image inspector service URL. This works in some environments, but not in others, due to differences in the way different environments treat mounted volumes, and the different ways companies configure these environments.

# Determining the image inspector service IP address

In this document, "image inspector service" refers to a web service (not, say, a Kubernetes service, or an OpenShift service). The web service is launched using only Docker commands (docker create..., docker start...).

When you use the method described below, Black Duck Docker Inspector will start a container that runs the image inspector service, and then make requests to that service.  When you run Black Duck Docker Inspector in a container application platform, you will need to provide Black Duck Docker Inspector with the IP address or hostname of that service.

Here are two possible approaches to determining the image inspector IP address or hostname:

## Determining the image inspector IP address or hostname using kubectl

The image inspector service will usually run on the virtual machine on which the container application platform runs. In Kubernetes you can get this by running `kubectl cluster-info` and getting the IP address or server name from the Kubernetes master URL. For example, if `kubectl cluster-info` prints "Kubernetes master is running at https://192.168.99.100:8443", then the image inspector URL is http://192.168.99.100:9002.

## Determining the image inspector IP address or hostname from DOCKER_HOST

If you are not able to run kubectl, you may be able to get the image inspector service hostname or IP from the value of the DOCKER_HOST environment variable. The image inspector service will run on the docker engine host. If you have access to it, you can convert the value of the environment variable DOCKER_HOST to the image inspector URL by changing the scheme to "http", and changing the port to "9002". For example, if the value of environment variable DOCKER_HOST is tcp://192.168.99.100:2376, then the image inspector URL is http://192.168.99.100:9002.

(In fact, that port number is configurable, so if you specify different values for the image inspector ports when you run Black Duck Docker Inspector, you may need to adjust that port number accordingly.) 

# Running Black Duck Docker Inspector via Detect

To instruct Black Duck Docker Inspector, invoked from Detect, to start and use the image inspector service in a container application platform, add the following arguments to the command line:
* `--detect.docker.passthrough.imageinspector.service.start=true`
* `--detect.docker.passthrough.imageinspector.service.url=http://<image inspector service IP address>:9002`

For example:
```
./hub-detect.sh \
--blackduck.url=https://blackduck.mydomain.com --blackduck.username=blackduckuser \
--blackduck.password=blackduckpassword \
--detect.docker.passthrough.imageinspector.service.start=true \
--detect.docker.passthrough.imageinspector.service.url=http://999.999.999.999:9002  \
--detect.docker.image=alpine:latest
```

If your /tmp directory is a symbolic link, you will also need to set the value of detect.docker.passthrough.shared.dir.path.local to point to a directory with no symbolic link in the path.

# Running Black Duck Docker Inspector directly

To instruct Black Duck Docker Inspector, when invoked directly, to start and use the image inspector service in a container application platform, add the following arguments to the command line:
* `--imageinspector.service.start=true`
* `--imageinspector.service.url=http://<image inspector service IP address>:9002`

For example:
```
./blackduck-docker-inspector.sh \
--blackduck.url=https://blackduck.mydomain.com --blackduck.username=blackduckuser \
--blackduck.password=blackduckpassword --imageinspector.service.start=true \
--imageinspector.service.url=http://999.999.999.999:9002 \
--docker.image=alpine:latest
```

If your /tmp directory is a symbolic link, you will also need to set the value of shared.dir.path.local to point to a directory with no symbolic link in the path.
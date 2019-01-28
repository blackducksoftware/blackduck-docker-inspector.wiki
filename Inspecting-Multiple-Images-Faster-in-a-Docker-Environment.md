By default, docker inspector will start, use, and then stop/remove either one or two containerized image inspector services per run (per target image inspected). This may be appropriate when scanning a single image, but when scanning many images, it is highly inefficient. 

The scanning of many images can be completed significantly faster by starting the image inspector services once, and running multiple instances of docker inspector so that each one sends requests to the already-running image inspector services.

The following script illustrates how this could be done in a Docker environment:
```
curl -O https://raw.githubusercontent.com/blackducksoftware/blackduck-docker-inspector/master/deployment/docker/batchedImageInspection.sh
```

To keep the example simple, this script only starts the alpine image inspector service. In general, you will likely also need to start two more services: the ubuntu image inspector service (for inspecting images built from dpkg-based linux distros), and the centos image inspector service (for inspecting images built from rpm-based linux distros). It doesn't matter which service receives the request; any service will redirect if necessary.
By default, docker inspector will start, use, and then stop/remove either one or two containerized image inspector services each run (each image inspected). This may be appropriate when scanning a single image, but when scanning many images at once, it is highly inefficient. 

The scanning of many images can be completed faster by starting the services once, and running multiple instances of docker inspector in parallel so that each one sends requests to the already-running image inspector services.

The following script illustrates how this could be done in a Docker environment:
```
curl -O https://raw.githubusercontent.com/blackducksoftware/blackduck-docker-inspector/master/deployment/docker/concurrentImageInspection.sh
```
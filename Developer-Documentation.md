The following steps represent a way hub-docker developers can build and test hub-docker. (Much of this will be automated before hub-docker is released.)

`<hub-docker-src>` refers to the hub-docker source directory (created when you clone the project from git-hub). The name of this directory is hub-docker.

You will create a different directory (in a different location, such as /tmp) also named hub-docker in which you will build the runtime environment (that you will then add to the Docker image that you will use to run hub-docker).

## To Build the hub-docker Docker Image

    cd <hub-docker-src>
    gradle clean buildDockerImage

## Save Your Docker Image (the one you want to inspect) to a .tar file

    docker save --output <image name>.tar <image name>

## Running hub-docker

### Create the hub-docker Docker container

    docker run --name hub-docker -it -d blackduck/hub-docker:1.0 bash

### Configure hub-docker

    docker cp hub-docker:/opt/blackduck/hub-docker/config/application.properties .
    vi application.properties # Set hub connection details
    docker cp application.properties hub-docker:/opt/blackduck/hub-docker/config

### Inspect your docker image tar file

    docker cp <image name>.tar hub-docker:/tmp
    docker attach hub-docker
    vi /opt/blackduck/hub-common/config/application.properties
    Control-P, Control-Q
    docker exec hub-docker /opt/blackduck/hub-docker/scan-docker-image-tar.sh /tmp/<image name>.tar
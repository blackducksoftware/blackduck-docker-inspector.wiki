The following steps represent a way hub-docker developers can build and test hub-docker.

`<hub-docker-src>` refers to the hub-docker source directory (created when you clone the project from git-hub). The name of this directory is hub-docker.

## Save Your Docker Image (the one you want to inspect) to a .tar file

You don't need to do this if you are going to inspect an image that hub-docker can pull from a repository.

    docker save --output <image name>.tar <image name>

## To Build the hub-docker Docker Images

The following builds the docker images, but does not push them to any remote repository.

    cd <hub-docker-src>
    gradle clean buildDockerImages

## Running hub-docker

### Create the hub-docker Docker container

#### For testing (to use hub-docker images from host machine)

Ubuntu:

    docker run --name hub-docker -it -d -v /var/run/docker.sock:/var/run/docker.sock hub-docker-ubuntu:1.0 /bin/bash

CentOS:

    docker run --name hub-docker -it -d -v /var/run/docker.sock:/var/run/docker.sock hub-docker-centos:1.0 /bin/bash

#### For production (to pull hub-docker images from host Docker Hub)

Ubuntu:

    docker run --name hub-docker -it -d --privileged hub-docker-ubuntu:1.0 /bin/bash

CentOS:

    docker run --name hub-docker -it -d --privileged hub-docker-centos:1.0 /bin/bash

### Configure hub-docker

    docker cp hub-docker:/opt/blackduck/hub-docker/config/application.properties .
    vi application.properties # Set hub connection details
    docker cp application.properties hub-docker:/opt/blackduck/hub-docker/config

### Inspect a docker image tar file

    docker cp <image name>.tar hub-docker:/opt/blackduck/hub-docker/working
    docker exec hub-docker /opt/blackduck/hub-docker/scan-docker-image-tar.sh /opt/blackduck/hub-docker/working/<image name>.tar

### To inspect a docker image pulled from a repository

    docker exec hub-docker /opt/blackduck/hub-docker/scan-docker-image-from-repo.sh <docker image name> [<docker image version>]
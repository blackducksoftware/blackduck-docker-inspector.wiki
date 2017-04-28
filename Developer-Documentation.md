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

### Create the master hub-docker Docker container

Only the ubuntu image is built with docker installed, so is the only image that can be used for the master container in a production environment.

#### For testing (to use hub-docker images from host machine)

    docker run --name hub-docker -it -d -v /var/run/docker.sock:/var/run/docker.sock hub-docker-ubuntu:0.0.1 /bin/bash

#### For production (to pull hub-docker images from host Docker Hub)

    docker run --name hub-docker -it -d --privileged hub-docker-ubuntu:0.0.1 /bin/bash

### Configure hub-docker

    docker cp hub-docker:/opt/blackduck/hub-docker/config/application.properties .
    vi application.properties # Set hub connection details
    docker cp application.properties hub-docker:/opt/blackduck/hub-docker/config

### Inspect a docker image tar file

    docker cp <image name>.tar hub-docker:/opt/blackduck/hub-docker/target
    docker exec hub-docker /opt/blackduck/hub-docker/scan-docker-image-tar.sh /opt/blackduck/hub-docker/target/<image name>.tar

### To inspect a docker image pulled from a repository

    docker exec hub-docker /opt/blackduck/hub-docker/scan-docker-image-from-repo.sh <docker image name> [<docker image version>]

### To Specify the Linux Distro

In some cases, hub-docker cannot detect which linux distro the target image is built on. In those cases, it will log an error to that effect. When this happens, specify the linux distro by adding the following option at the end of the command line (to either scan-docker-image-from-repo.sh or scan-docker-image-tar.sh):

    --linux.distro=<linux distro name>

where <linux distro name> is one of the following: alpine, centos, debian, fedora, ubuntu, redhat 

### Logging

To adjust the logging level, adjust the line similar to the following in application.properties:

    logging.level.com.blackducksoftware=INFO
The following steps represent a way hub-inspector developers can build and test hub-inspector.

`<hub-inspector-src>` refers to the hub-inspector source directory (created when you clone the project from git-hub). The name of this directory is hub-docker.

## Save Your Docker Image (the one you want to inspect) to a .tar file

You don't need to do this if you are going to inspect an image that hub-inspector can pull from a repository.

    docker save --output <image name>.tar <image name>

## To Build the hub-inspector Docker Images

The following builds the docker images, but does not push them to any remote repository.

    cd <hub-inspector-src>
    gradle clean buildDockerImages

## Running hub-inspector

### Create the master hub-inspector Docker container

Only the ubuntu image (named hub-inspector) is built with docker installed, so is the only image that can be used to inspect any docker image.

#### For testing (to use hub-inspector images from host machine)

    docker run --name hub-inspector -it -d -v /var/run/docker.sock:/var/run/docker.sock hub-inspector:0.0.1 /bin/bash

#### For production (to pull hub-inspector images from host Docker Hub)

    docker run --name hub-inspector -it -d --privileged hub-inspector:0.0.1 /bin/bash

### Configure hub-inspector

    docker cp hub-inspector:/opt/blackduck/hub-inspector/config/application.properties .
    vi application.properties # Set hub connection details
    docker cp application.properties hub-inspector:/opt/blackduck/hub-inspector/config

### Inspect a docker image tar file

    docker cp <image name>.tar hub-inspector:/opt/blackduck/hub-inspector/target
    docker exec hub-inspector /opt/blackduck/hub-inspector/inspect-docker-image-tar.sh /opt/blackduck/hub-inspector/target/<image name>.tar

### To inspect a docker image pulled from a repository

    docker exec hub-inspector /opt/blackduck/hub-inspector/inspect-docker-image-from-repo.sh <docker image name>[:<docker image version>]

### To Specify the Linux Distro

In some cases, hub-inspector cannot detect which linux distro the target image is built on. In those cases, it will log an error to that effect. When this happens, specify the linux distro by adding the following option at the end of the command line (to either inspect-docker-image-from-repo.sh or inspect-docker-image-tar.sh):

    --linux.distro=<linux distro name>

where <linux distro name> is one of the following: alpine, centos, debian, fedora, ubuntu, redhat 

### Logging

To adjust the logging level, adjust the line similar to the following in application.properties:

    logging.level.com.blackducksoftware=INFO
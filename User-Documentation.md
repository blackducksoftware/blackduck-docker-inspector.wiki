# Running Hub Docker Inspector

## [Optional] Save Your Docker Image (the one you want to inspect) to a .tar file

You don't need to do this if you are going to inspect an image that hub-docker-inspector can pull from a repository.

    docker save --output <image name>.tar <image name>

## Running hub-docker-inspector

### Log into Docker Hub

The hub-docker-inspector Docker images currently reside in private repositories, so you will need to log into Docker Hub using a user account that can access those repositories:

    docker login

### Create the master hub-docker-inspector Docker container

    docker run --name hub-docker-inspector -it -d --privileged blackducksoftware/hub-docker-inspector:0.0.1 /bin/bash

### Configure hub-docker-inspector

    docker cp hub-docker-inspector:/opt/blackduck/hub-docker-inspector/config/application.properties .
    vi application.properties # Set Hub and Docker Hub connection/login details
    docker cp application.properties hub-docker-inspector:/opt/blackduck/hub-docker-inspector/config

### To Inspect a docker image tar file

    docker cp <image name>.tar hub-docker-inspector:/opt/blackduck/hub-docker-inspector/target
    docker exec hub-docker-inspector /opt/blackduck/hub-docker-inspector/inspect-docker-image-tar.sh /opt/blackduck/hub-docker-inspector/target/<image name>.tar

### To inspect a docker image that resides in a repository

    docker exec hub-docker-inspector /opt/blackduck/hub-docker-inspector/inspect-docker-image-from-repo.sh <docker image name>[:<docker image version>]

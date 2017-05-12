# Running Hub Docker Inspector

## What you need

To run Hub Docker Inspector you need:
1. A linux machine running Docker.
1. `hub-docker-<version>-script.zip`, unzipped.

## [Optional] Save Your Docker Image (the one you want to inspect) to a .tar file

You don't need to do this if you are going to inspect an image that Hub Docker Inspector can pull from a repository.

    docker save --output <image name>.tar <image name>

## Configure Hub Docker Inspector

    vi application.properties # Set Hub and (if needed) Docker Hub connection/login details

## To Inspect a Docker image that you've saved to a .tar file

    ./hub-docker-inspector.sh <saved image>.tar

## To inspect a docker image that Hub Docker Inspector can pull from a repository

    ./hub-docker-inspector.sh <docker image name>[:<docker image version>]

### Examples:

    ./hub-docker-inspector.sh ubuntu
    ./hub-docker-inspector.sh ubuntu:16.04
    ./hub-docker-inspector.sh mysavedubuntuimage.tar

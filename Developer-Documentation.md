The following are some procedures hub-docker developers can use to build and test hub-docker. (These need to be improved, and much of this may be automated.)

`<hub-docker-src>` refers to the hub-docker source directory (created when you clone the project from git-hub). The name of this directory is hub-docker.

You will create a different directory (in a different location, such as /tmp) also named hub-docker in which you will build the runtime environment (that you will then add to the Docker image that you will use to run hub-docker).

## To Build hub-docker

    cd <hub-docker-src>
    gradle clean produceFinalZip

## Running hub-docker

### Create the hub-docker run directory
    mkdir hub-docker-run
    cd hub-docker-run
    unzip <hub-docker-src>/build/distributions/hub-docker-<version>.zip
    vi config/application.properties (set property values for your Hub server)
    cp <hub-docker-src>/hub-docker/src/main/resources/scan-docker-image-tar.sh .
    cd ..
    tar cvf hub-docker-run.tar hub-docker-run
### Create the hub-docker Docker image
    docker run --name ubuntu-hub-docker -it -d ubuntu bash
    docker cp hub-docker-run.tar ubuntu-hub-docker:/opt/blackduck
    docker attach ubuntu-hub-docker
    apt-get update
    apt-get install default-jre
    apt-get install vim
    mkdir /opt/blackduck
    cd /opt/blackduck
    tar xvf hub-docker-run.tar
    mv hub-docker-run hub-docker
    rm hub-docker-run.tar
    mkdir /tmp/hub-docker
    vi hub-docker-run/config/application.properties
      set working.directory=/tmp/hub-docker/working
    Control-P Control-Q
    docker commit ubuntu-hub-docker blackduck/ubuntu-hub-docker:v1

### Create the hub-docker Docker container

    docker run --name hub-docker1 -it -d blackduck/ubuntu-hub-docker:v2 bash

## Save Your Docker Image (the one you want to inspect) to a .tar file

    docker save --output <image name>.tar <image name>

# To inspect your docker image tar file

    docker cp <image name>.tar hub-docker1:/tmp/hub-docker
    docker exec hub-docker1 /opt/blackduck/hub-docker/scan-docker-image-tar.sh /tmp/hub-docker/<image name>.tar
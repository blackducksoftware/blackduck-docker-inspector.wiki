The following steps represent a way hub-docker-inspector developers can build and test hub-docker-inspector.

`<hub-docker-inspector-src>` refers to the hub-docker-inspector source directory (created when you clone the project from git-hub). The name of this directory is hub-docker.

## Save Your Docker Image (the one you want to inspect) to a .tar file

You don't need to do this if you are going to inspect an image that hub-docker-inspector can pull from a repository.

    docker save --output <image name>.tar <image name>

## To Build the hub-docker-inspector Docker Images

The following builds the docker images, but does not push them to any remote repository.

    cd <hub-docker-inspector-src>
    gradle clean buildDockerImages

## Running hub-docker-inspector

### Create the master hub-docker-inspector Docker container

Only the ubuntu image (named hub-docker-inspector) is built with docker installed, so is the only image that can be used to inspect any docker image.

#### For testing (to use hub-docker-inspector images from host machine)

    docker run --name hub-docker-inspector -it -d -v /var/run/docker.sock:/var/run/docker.sock blackducksoftware/hub-docker-inspector:0.0.1 /bin/bash

#### For production (to pull hub-docker-inspector images from host Docker Hub)

    docker run --name hub-docker-inspector -it -d --privileged blackducksoftware/hub-docker-inspector:0.0.1 /bin/bash

### Configure hub-docker-inspector

    docker cp hub-docker-inspector:/opt/blackduck/hub-docker-inspector/config/application.properties .
    vi application.properties # Set hub connection details
    docker cp application.properties hub-docker-inspector:/opt/blackduck/hub-docker-inspector/config

### Inspect a docker image tar file

    docker cp <image name>.tar hub-docker-inspector:/opt/blackduck/hub-docker-inspector/target
    docker exec hub-docker-inspector /opt/blackduck/hub-docker-inspector/inspect-docker-image-tar.sh /opt/blackduck/hub-docker-inspector/target/<image name>.tar

### To inspect a docker image pulled from a repository

    docker exec hub-docker-inspector /opt/blackduck/hub-docker-inspector/inspect-docker-image-from-repo.sh <docker image name>[:<docker image version>]

### To Adjust the Logging Level

To adjust the logging level, adjust the line similar to the following in application.properties:

    logging.level.com.blackducksoftware=INFO

### To Specify Additional Command Line Options

hub-docker-inspector accepts additional command line options. You can get the name of these options from the application.properties file. You can specify any additional options by adding them at the end of the command line (using either shell script):

    --<option name>=<value>

For example, to set the logging level to debug, you could use a command similar to:

    docker exec hub-docker-inspector /opt/blackduck/hub-docker-inspector/inspect-docker-image-from-repo.sh ubuntu:latest --logging.level.com.blackducksoftware=DEBUG

### To Execute the .jar Directly

To run the .jar file directly (without using either shell script), set all required options via the command line. For example:

    java -jar hub-docker-1.0.0.jar --working.directory=/opt/blackduck/hub-docker-inspector/working --docker.image=ubuntu:latest --hub.url=https://hub.server.com --hub.username=user --hub.password=password
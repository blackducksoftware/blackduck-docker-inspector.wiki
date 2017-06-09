# Running Hub Docker Inspector

## What you need

To run Hub Docker Inspector you need:
1. A linux machine running Docker.
1. `hub-docker-<version>-script.zip`, unzipped.

## Migrating to a new version

If you are upgrading from one version of Hub Docker Inspector to a newer version, be sure to stop the old hub-docker-inspector container on your machine:

    docker stop hub-docker-inspector

## [Optional] Save Your Docker Image (the one you want to inspect) to a .tar file

You don't need to do this if you are going to inspect an image that Hub Docker Inspector can pull from a repository.

When saving the image, you must specify the image either by name or by name:tag (Hub Docker Inspector cannot process images saved by image ID):

    docker save --output <image name>.tar <image name>
    docker save --output <image name>.tar <image name>:<tag name>

## Configure Hub Docker Inspector

To configure Hub Docker Inspector, edit the application.properties file. You will need to configure your Hub URL, username, and password. If you want Hub Docker Inspector to pull the target image from a private repository, or from a registry other than Docker Hub, you will also need to configure the registry connection details.

## To Inspect a Docker image that you've saved to a .tar file

    ./hub-docker-inspector.sh [options] <saved image tar filename; must end in .tar>

## To inspect a docker image that Hub Docker Inspector can pull from a repository

    ./hub-docker-inspector.sh [options] <docker image name>[:<docker image version>]

### Examples:

    ./hub-docker-inspector.sh ubuntu
    ./hub-docker-inspector.sh ubuntu:16.04
    ./hub-docker-inspector.sh mysavedubuntuimage.tar
    ./hub-docker-inspector.sh --hub.project.name="My Project" ubuntu

## Passing options / setting properties via the command line

Any property that exists in application.properties can be passed in via the command line by prepending the property name with "--", and appending = followed by the value. These properties must be set before the image name/tarfile command line argument, which must be the last argument. 

For example, to set the Hub project name via the command line:

    `./hub-docker-inspector.sh --hub.project.name="My Project" ubuntu`

Properties set via the command line will override the same property values set via application.properties.

## Properties than can be set via Environment Variables

Certain properties can be set via Environment Variable instead of command line argument or application.properties property. They are:

* Environment Variable BD_HUB_PASSWORD can be set instead of property hub.password
* Any or all of the values for hub.proxy.host, hub.proxy.port, hub.proxy.username, hub.proxy.password can be set via the SCAN_CLI_OPTS environment variable as follows:

    `export SCAN_CLI_OPTS="-Dhttp.proxyHost=<ProxyHostName> -Dhttp.proxyPort=<ProxyPort> -Dhttp.proxyUser=<Username> -Dhttp.proxyPassword=<Password>"`
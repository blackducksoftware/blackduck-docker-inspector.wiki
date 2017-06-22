# Running Hub Docker Inspector

## What you need

To run Hub Docker Inspector you need:
1. A linux machine running Docker.
1. The hub-docker-inspector.sh script, from [here](https://github.com/blackducksoftware/hub-docker-inspector/tree/gh-pages)

## Migrating to a new version

If you are upgrading from one version of Hub Docker Inspector to a newer version, be sure to stop the old hub-docker-inspector container on your machine:

    docker stop hub-docker-inspector

## [Optional] Save Your Docker Image (the one you want to inspect) to a .tar file

You don't need to do this if you are going to inspect an image that Hub Docker Inspector can pull from a repository.

When saving the image, you must specify the image by name:tag (Hub Docker Inspector cannot process images saved by image ID):

    docker save --output <image name>.tar <image name>:<tag name>

## [Optional] Configure Your Hub Password

You can supply the Hub user account password either via a command line argument (`--hub.password=mypassword`), or by setting the environment variable BD_HUB_PASSWORD:

    export BD_HUB_PASSWORD=mypassword

## To Inspect a Docker image that you've saved to a .tar file

    ./hub-docker-inspector.sh --hub.url=<hub url> --hub.username=<hub username> [options] <saved image tar filename; must end in .tar>

## To inspect a docker image that Hub Docker Inspector can pull from a repository

    ./hub-docker-inspector.sh --hub.url=<hub url> --hub.username=<hub username> [options] <docker image name>[:<docker image version>]

### Examples:

    ./hub-docker-inspector.sh --hub.url=https://hub.mydomain.com --hub.username=myusername ubuntu
    ./hub-docker-inspector.sh --hub.url=https://hub.mydomain.com --hub.username=myusername ubuntu:16.04
    ./hub-docker-inspector.sh --hub.url=https://hub.mydomain.com --hub.username=myusername mysavedubuntuimage.tar
    ./hub-docker-inspector.sh --hub.url=https://hub.mydomain.com --hub.username=myusername --hub.project.name="My Project" --hub.project.version=v1 ubuntu

## Passing options / setting properties

Any property from the list below can be set either via the command line (by prepending the property name with "--", and appending = followed by the value), or by adding them to a text file named application.properties in the current directory. When set via the command line, these properties must be set before the image name/tarfile command line argument, which must be the last argument. 

Available properties and their default values (lines starting with '#' are comments):

    # Hub connection details
    hub.url=
    hub.username=
    hub.timeout=120
    hub.password=
    
    # The properties in this section must be set if you must connect to the Hub through a proxy
    hub.proxy.host=
    hub.proxy.port=
    hub.proxy.username=
    hub.proxy.password=
    
    # Docker registry connection details
    docker.host=unix:///var/run/docker.sock
    docker.tls.verify=
    docker.cert.path=
    # docker.registry example : localhost:5000
    docker.registry=
    docker.registry.username=
    docker.registry.password=
    
    # Optional: If using an https Hub server, you can provide the Java keystore password to import the certificate
    key.store.pass=
    
    # Optional : The default project name will be the docker image name
    hub.project.name=
    # Optional : The default version name will be the docker image tag
    hub.project.version=
    
    # Set logging level to ERROR, WARN, INFO, DEBUG, or TRACE
    logging.level.com.blackducksoftware=INFO

For example, to set the Hub project name via the command line:

    ./hub-docker-inspector.sh --hub.project.name="My Project" ubuntu

## Properties than can be set via Environment Variables

Certain properties can be set via Environment Variable instead of command line argument or application.properties property. They are:

* Environment Variable BD_HUB_PASSWORD can be set instead of property hub.password
* Any or all of the values for hub.proxy.host, hub.proxy.port, hub.proxy.username, hub.proxy.password can be set via the SCAN_CLI_OPTS environment variable as follows:

    `export SCAN_CLI_OPTS="-Dhttp.proxyHost=<ProxyHostName> -Dhttp.proxyPort=<ProxyPort> -Dhttp.proxyUser=<Username> -Dhttp.proxyPassword=<Password>"`
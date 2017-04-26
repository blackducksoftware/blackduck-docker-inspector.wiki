Hub-docker is a docker-ized utility that automates the process of using the Black Duck Hub to discover security, license, and operational risks associated with Docker images.

To scan a Docker image with hub-docker you either:
* Execute the hub-docker Docker image with a command that instructs hub-docker to pull your docker image from a Docker repository and inspect it, or:
* Copy your saved Docker image (a .tar file) to a hub-docker container, and execute hub-docker with a command that instructs it to inspect the Docker image you’ve copied to it.

In either scenario, hub-docker utilizes standard Linux package managers (apt, dpkg, rpm, yum) to discover the installed open source packages, and create a Black Duck Hub project consisting of those packages as components.

hub-docker can inspect Docker images that support dpkg, rpm, or apk.

For stripped-down Linux systems (e.g. busybox), hub-docker might not be able to determine the Linix distro of the image. In these cases you can provide the Linux distro value (alpine, centos, debian, fedora, ubuntu, redhat) by setting the Linux distro value via the `--linux.distro=<distro>` command line option.
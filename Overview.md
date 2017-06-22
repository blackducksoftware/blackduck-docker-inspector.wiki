Hub Docker Inspector is a dockerized utility that automates the process of using the Black Duck Hub to discover security, license, and operational risks associated with Docker images. The user needs a shell script (hub-docker-inspector.sh) that will pull the docker image(s) that it requires. The utility discovers components using the target Docker image's package manager, therefore the results are limited to those components (packages) of which the package manager is aware. Hub Docker Inspector does this without running the image, so it is safe to run on un-trusted images.

Hub Docker Inspector can pull the target image (the Docker image you want to inspect) from a Docker registry such as Docker Hub. Alternatively, you can save an image to a tar file (using the docker save command) and run Hub Docker Inspector on that tar file.

In either scenario, Hub Docker Inspector utilizes the appropriate standard Linux package manager (apt, dpkg, rpm, yum) to discover the installed open source packages, and create a Black Duck Hub project with a Bill of Materials consisting of those packages as components.

Hub Docker Inspector can inspect Docker images that support dpkg, rpm, or apk.
# Docker Inspector online help (BETA)

Online help (currently in BETA) is available [here](https://blackducksoftware.github.io/blackduck-docker-inspector/blackduck-docker-inspector-8.2.0-help.html)

# Deploying Docker Inspector

Depending on your situation, Docker Inspector is either a command line utility that runs on Linux and relies on Docker, or it's a toolkit you can use to build an image inspecting solution in a variety of environments that support containers.

* If you want to run Docker Inspector on a Linux server or VM that has Docker installed, you can probably use Docker Inspector as a command line utility, and the [main documentation page](https://synopsys.atlassian.net/wiki/spaces/INTDOCS/pages/622613/Black+Duck+Docker+Inspector) will probably suffice for your needs.
* If you want to run on any of the myriad of platforms that support container-based services: As long as you have a way to start containers that can share a directory and communicate via HTTP requests, you can probably use Docker Inspector successfully as a toolkit to build an image inspecting solution. The pages below provide simple examples showing how Docker Inspector could be deployed in a variety of environments. They are intended only to illustrate potential approaches, not to provide production-ready code. You should understand the provided scripts and their side effects before you run them.

Deployment examples for different container platforms and scenarios:
* [Running Docker Inspector in container application platforms such as Kubernetes and OpenShift](https://github.com/blackducksoftware/blackduck-docker-inspector/wiki/Running-Hub-Docker-Inspector-in-container-application-platforms-such-as-Kubernetes-and-OpenShift)
* [Running Docker Inspector from Detect in CircleCI](https://github.com/blackducksoftware/blackduck-docker-inspector/wiki/Running-Docker-Inspector-from-Detect-in-CircleCI)
* [Running Docker Inspector from Detect in Travis CI](https://github.com/blackducksoftware/blackduck-docker-inspector/wiki/Running-Docker-Inspector-from-Detect-in-Travis-CI)
* [Running Docker Inspector from Detect in GitLab CI](https://github.com/blackducksoftware/blackduck-docker-inspector/wiki/Running-Docker-Inspector-from-Detect-in-GitLab-CI)
* [Inspecting images using Detect running inside a container](https://github.com/blackducksoftware/blackduck-docker-inspector/wiki/Inspecting-images-using-Detect-running-inside-a-container)

Supplemental deployment-related information:
* [Configuring Docker Inspector for your Docker registry](https://github.com/blackducksoftware/blackduck-docker-inspector/wiki/Configuring-Docker-Inspector-for-your-Docker-Registry)
* [Running Detect on project directory that exists within a docker image](https://github.com/blackducksoftware/blackduck-docker-inspector/wiki/Running-Detect-on-project-directory-that-exists-within-a-docker-image)
* [Scanning (with iScan) a specific directory within an image](https://github.com/blackducksoftware/blackduck-docker-inspector/wiki/Scanning-(with-iScan)-a-specific-directory-within-an-image)
* [Running Docker Inspector on Open Container Initiative (OCI) images](https://github.com/blackducksoftware/blackduck-docker-inspector/wiki/Running-Docker-Inspector-on-Open-Container-Initiative-(OCI)-images)
* [Inspecting Multiple Images Faster in a Docker Environment](https://github.com/blackducksoftware/blackduck-docker-inspector/wiki/Inspecting-Multiple-Images-Faster-in-a-Docker-Environment)
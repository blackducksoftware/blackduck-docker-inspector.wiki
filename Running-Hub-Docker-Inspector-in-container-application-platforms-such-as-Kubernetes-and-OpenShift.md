There are two possible methods for running Black Duck Docker Inspector in container application platforms such as Kubernetes and OpenShift.

[Method 1 (simpler): Automatically deploying the image inspector service](https://github.com/blackducksoftware/blackduck-docker-inspector/wiki/Container-Platforms-Method-1:-Automatically-deploying-the-image-inspector-service)

[Method 2 (more flexible): Using platform specific capabilities to deploy the image inspector service](https://github.com/blackducksoftware/blackduck-docker-inspector/wiki/Container-Platforms-Method-2:-Using-platform-specific-capabilities-to-deploy-the-image-inspector-service)

In order for method 1 to work, Docker Inspector must be able to execute docker commands. If docker is not available, you must use Method 2.
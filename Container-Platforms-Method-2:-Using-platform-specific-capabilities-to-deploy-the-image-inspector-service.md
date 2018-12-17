# Background

Black Duck Docker Inspector can be run in pure Docker environments, or inside container application platforms like Kubernetes and OpenShift. Due to differences between these environments, Black Duck Docker Inspector (which is usually invoked via Detect) must be run differently in container application platforms.

This page describes an approach where you configure your environment to start the image inspector services (instead of letting Black Duck Docker Inspector start them). Here's a high level overview of what you must do (see below for more details):
1. Invoke Black Duck Docker Inspector via Detect. If you are not already doing so, please refer to the [Detect documentation](https://blackducksoftware.atlassian.net/wiki/spaces/INTDOCS/pages/49131875/Hub+Detect) to learn how to do this. 
1. Create a directory that will be shared as a volume across the pods, that the different pods/services will use to exchange files.
2. Deploy the three image inspector services (three pods), each with access to that volume, in your cluster.
3. Add arguments to your Detect command line to instruct Detect to use those image inspector services.

The instructions below are written for Kubernetes. We believe they can also be useful (as an example) when deploying Black Duck Docker Inspector in OpenShift.

# Running Black Duck Docker Inspector, via Detect, in Kubernetes

Instructions on deploying and using a simple test environment in Kubernetes can be found in the file setup.txt in the Kubernetes deployment directory. To download it:
```
curl -O https://raw.githubusercontent.com/blackducksoftware/blackduck-docker-inspector/master/deployment/kubernetes/setup.txt
```

Follow the instructions in setup.txt to deploy and test the image inspector services, using a simplified simulation of a build machine.

In this example:
* The build machine and the three image inspector services each run in their own pod.
* The shared directory is a hostPath volume.
* HTTP communication between services uses Service URLs.

# Running Black Duck Docker Inspector, via Detect, in OpenShift

Instructions on deploying and using a simple test environment in OpenShift can be found in the file setup.txt in the OpenShift deployment directory. To download it:
```
curl -O https://raw.githubusercontent.com/blackducksoftware/blackduck-docker-inspector/master/deployment/openshift/setup.txt
```

Follow the instructions in setup.txt to deploy and test the image inspector services, using a simplified simulation of a build machine.

In this example:
* The build machine and the three image inspector services all run in the same pod pod.
* The shared directory is an emptyDir volume.
* HTTP communication between services uses localhost URLs (each service on a different port).

## Troubleshooting Notes

* If you are using the `--detect.docker.image.tar` argument and you get the error `Error inspecting image: String index out of range: <some integer>`, be sure that the tarfile is in or under the shared directory.
* If you get the error `There was a problem trying to GET this item: http://blackduck-imageinspector-ws-<inspectorname>.blackduck-imageinspector-ws/getBdio?...`: Check the named inspector's log for details on the error.

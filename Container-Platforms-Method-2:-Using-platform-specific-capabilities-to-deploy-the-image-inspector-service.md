# Background

Hub Docker Inspector is designed to run in pure Docker environments. This provides some challenges running inside container application (cloud) platforms like Kubernetes and OpenShift. Due to differences between these environments, Hub Docker Inspector (which is usually invoked via Hub Detect) must be run differently on these platforms.

This page describes an approach where you configure your environment to start the image inspector services (instead of letting Hub Docker Inspector start them). Here's a high level overview of what you must do (see below for more details):
1. Invoke Hub Docker Inspector via Hub Detect. If you are not already doing so, please refer to the [Hub Detect documentation](https://blackducksoftware.atlassian.net/wiki/spaces/INTDOCS/pages/49131875/Hub+Detect) to learn how to do this. 
1. Create a directory that will be shared as a volume across the pods, that the different pods/services will use to exchange files.
2. Deploy the three image inspector services (three pods), each with access to that volume, in your cluster.
3. Add arguments to your Hub Detect command line to instruct Hub Detect to use those image inspector services.

The instructions below are written for Kubernetes. We believe they can also be useful (as an example) when deploying Hub Docker Inspector in OpenShift.

# Running Hub Docker Inspector, via Detect, in Kubernetes

Detailed instructions on deploying and using a test environment in Kubernetes can be found in the file setup.txt in the Kubernetes deployment directory. To download it:
```
curl -O https://raw.githubusercontent.com/blackducksoftware/hub-docker-inspector/master/deployment/kubernetes/setup.txt
```

Follow the instructions in setup.txt to deploy and test the image inspector services, and a very simple example build machine.

## Troubleshooting Notes

* If you are using the `--detect.docker.image.tar` argument and you get the error `Error inspecting image: String index out of range: <some integer>`, be sure that the tarfile is in or under the shared directory.
* If you get the error `There was a problem trying to GET this item: http://<imageinspector_service_ip>:<imageinspector_container_port>/getBdio?...`: Lookup the imageinspector container port in deployment/kubernetes/kube-imageinspector-service.yml to determine which imageinspector container reported the error. Then check that container's log for more details.

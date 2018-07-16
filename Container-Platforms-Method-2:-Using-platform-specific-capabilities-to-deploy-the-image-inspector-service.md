# Background

Hub Docker Inspector is designed to run in pure Docker environments. This provides some challenges running inside container application platforms like Kubernetes and OpenShift. Due to differences between these environments, Hub Docker Inspector (which is usually invoked via Hub Detect) must be run differently on container application platforms.

This page describes an approach where you configure your environment to start the image inspector service (instead of letting Hub Docker Inspector start it). Here's a high level overview of what you must do (see below for more details):
1. Invoke Hub Docker Inspector via Hub Detect. If you are not already doing so, please refer to the [Hub Detect documentation](https://blackducksoftware.atlassian.net/wiki/spaces/INTDOCS/pages/49131875/Hub+Detect) to learn how to do this. 
1. Create a directory that will be shared as a volume, that the different containers/services will use to exchange files.
2. Deploy the image inspector service (a pod with three containers), with access to that volume, in your cluster.
3. Add arguments to your Hub Detect command line to instruct Hub Detect to use that image inspector service.

The instructions below are written for Kubernetes. We believe they can also be useful (as an example) when deploying Hub Docker Inspector in OpenShift.

# Running Hub Docker Inspector, via Detect, in Kubernetes

## Deploying the Image Inspector Service

1. Create a directory that will be shared (via a volume) by the machine or container that runs Hub Detect, and the three image inspector containers.
2. Download the template deployment files found in [the kubernetes deployment directory on github](https://github.com/blackducksoftware/hub-docker-inspector/tree/master/deployment/kubernetes):
```
curl -O https://raw.githubusercontent.com/blackducksoftware/hub-docker-inspector/master/deployment/kubernetes/kube-imageinspector-namespace.yml
curl -O https://raw.githubusercontent.com/blackducksoftware/hub-docker-inspector/master/deployment/kubernetes/kube-imageinspector-service.yml
```
3. Edit kube-imageinspector-service.yml as described in the comments at the top of the file.
4. Create the namespace: `kubectl create -f kube-imageinspector-namespace.yml`
5. Create the imageinspector service: `kubectl create -f kube-imageinspector-service.yml`

## Instructing Hub Detect to use the Deployed Image Inspector Service

You must tell Hub Detect to use the deployed image inspector service by adding the following arguments to the hub-docker-inspector.sh command line:
```
--detect.docker.passthrough.imageinspector.service.url=http://<imageinspector_service_ip>:<imageinspector_service_port> # default port: 9000
--detect.docker.passthrough.shared.dir.path.local=<Hub Detect machine's path to shared dir>
--detect.docker.passthrough.shared.dir.path.imageinspector=/opt/blackduck/shared
```

## Troubleshooting Notes

* If you are using the `--detect.docker.image.tar` argument and you get the error `Error inspecting image: String index out of range: <some integer>`, be sure that the tarfile is in or under the shared directory.
* If you get the error `There was a problem trying to GET this item: http://<imageinspector_service_ip>:<imageinspector_container_port>/getBdio?...`: Lookup the imageinspector container port in deployment/kubernetes/kube-imageinspector-service.yml to determine which imageinspector container reported the error. Then check that container's log for more details.

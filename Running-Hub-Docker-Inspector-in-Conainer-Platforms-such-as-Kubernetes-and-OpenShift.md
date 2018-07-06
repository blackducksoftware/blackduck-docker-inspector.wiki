# Background

Because the security model of container application platforms like Kubernetes and OpenShift differs from that of Docker, Hub Docker Inspector (whether invoked directly, or via Detect) must be run differently on these platforms.

To run in a container application platform like Kubernetes or OpenShift, you will:
1. Create a shared volume that the different containers/services will use to exchange files.
2. Deploy three image inspector containers (with access to that shared volume) in your cluster.
3. Add arguments to your Hub Docker Inspector or Hub Detect command line to instruct it to use those image inspector containers.

The instructions below are written for Kubernetes. We believe they can also be useful (as an example) when deploying Hub Docker Inspector in OpenShift.

# Running Hub Docker Inspector in Kubernetes

1. Create a directory that will be shared (via a volume) by the machine or container that runs Hub Docker Inspector or Detect, and the three image inspector containers.
2. Download the following template deployment files: 

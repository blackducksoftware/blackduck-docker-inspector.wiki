When you want to run Detect on a directory that exists within a docker image, you can use the following approach:
1. Run Detect on the image to generate the container filesystem for the image.
2. Run Detect on a directory within that container filesystem.

Detect performs these actions without running the image/container.

To see a simple example that illustrates this approach, use the following commands to download these sample files:
```
curl -O https://raw.githubusercontent.com/blackducksoftware/blackduck-docker-inspector/master/deployment/docker/runDetectInImageDir/runDetectInImageDir.sh
curl -O https://raw.githubusercontent.com/blackducksoftware/blackduck-docker-inspector/master/deployment/docker/runDetectInImageDir/Dockerfile
```

Please review the script before running it to make sure the side effects (files and directories that it creates) are OK. You'll need to make the script executable before you run it. 
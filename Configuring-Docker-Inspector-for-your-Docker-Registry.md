If you invoke Docker Inspector with an image reference (vs. an image that has been saved to a .tar file), it uses the docker-java library (https://github.com/docker-java/docker-java) to access the Docker registry to pull the image. 

Information on how to configure docker-java (and therefore Docker Inspector) for your Docker registry can be found at: https://github.com/docker-java/docker-java#Configuration.

Docker Inspector does not override any of the configuration settings in the code, so any of the other methods (properties, system properties, system environment) should work.


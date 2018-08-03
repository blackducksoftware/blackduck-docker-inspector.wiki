CircleCI is a CI/CD solution that includes Docker support. To run Hub Docker Inspector from CircleCI, use the `machine` executor, and set `imageinspector.service.start=true`. For example, you could use the following config.yml to invoke Hub Docker Inspector via detect from a CircleCI config.yml file:

```
version: 2
jobs:
  build:
    machine: true
    steps:
      - checkout
      - run:
          name: Run Detect
          command: |
              bash <(curl -s https://blackducksoftware.github.io/hub-detect/hub-detect.sh) --detect.docker.image=alpine:latest --detect.hub.signature.scanner.disabled=true --blackduck.hub.offline.mode=true --detect.docker.passthrough.imageinspector.service.start=true --logging.level.com.blackducksoftware.integration=INFO
```
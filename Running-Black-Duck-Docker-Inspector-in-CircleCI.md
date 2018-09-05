CircleCI is a CI/CD solution that includes Docker support. To run Black Duck Docker Inspector from CircleCI, use the `machine` executor, and set `imageinspector.service.start=true`. For example, you could use the following config.yml to invoke Black Duck Docker Inspector via detect from CircleCI:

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
              bash <(curl -s https://blackducksoftware.github.io/hub-detect/hub-detect.sh) --detect.docker.image=alpine:latest --detect.blackduck.signature.scanner.disabled=true --blackduck.blackduck.offline.mode=true --detect.docker.passthrough.imageinspector.service.start=true --logging.level.com.blackducksoftware.integration=INFO
```
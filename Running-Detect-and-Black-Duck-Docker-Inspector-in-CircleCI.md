CircleCI is a CI/CD solution that includes Docker support. To run Black Duck Docker Inspector (called from Detect) from CircleCI, use the `machine` executor. For example, you could use the following config.yml to invoke Black Duck Docker Inspector via detect from CircleCI:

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
              bash <(curl -s https://blackducksoftware.github.io/hub-detect/hub-detect.sh) --detect.docker.image=alpine:latest --detect.tools.excluded=SIGNATURE_SCAN,POLARIS --blackduck.offline.mode=true
```
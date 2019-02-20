If you want to scan (with iScan) a single directory within an image, here at a very high level is how it could be done:
 
1. Run docker inspector on the target image to get the container file system. You could also do this using detect using `--detect.docker.passthrough.*` properties. Include the following Docker Inspector properties:
```
--upload.bdio=false                        # disable BDIO upload
--output.include.containerfilesystem=true  # tell docker to output the container file system
--output.path=<your output dir>            # tell DI where to put the output
```
2. Locate the container file system in the output dir (*.tar.gz) and untar it
3. cd into the directory (within the untar’d container file system) that you want to scan.
4. Invoke detect there.
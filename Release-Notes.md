## Version 0.1.0
Enhancements / bug fixes:
* New --runon option allows you to instruct the utility to run directly on either CentOS or Alpine. If you are (a) running the utility on a RedHat (RHEL) system, (b) inspecting an image based on an operating system that uses either RPM or APK package manager, and (c) get a "no space left on device" error, try using this option to instruct the utility to run on a platform that supports the target image package manager. For target images that use RPM, specify a value of "centos". For images that use APK, specify a value of "alpine". This option only works if the image is provided as a tarfile. For example:
    ./hub-docker-inspector --runon=centos myRedHatImage.tar

* Fixed: Fails to inspect older versions of CentOS with error message: RpmExecutor    : error: db5 error(-30969) from dbenv->open: BDB0091 DB_VERSION_MISMATCH: Database environment version mismatch.
* Fixed: Will in some cases produce file or link-related error messages unpacking images. These generally do not interfere with the ability to produce the Hub project or bill of materials.

Known issues:
* The passwords provided to hub-docker-inspector are not encrypted in this version. Do not use in a production environment where the provided passwords must be kept secure.
* When you inspect an image again after changing hub project version, the previous version's BOM is cleared.
* Cannot be run from a directory with spaces in the name.

## Version 0.0.4

Known issues:
* The passwords provided to hub-docker-inspector are not encrypted in this version. Do not use in a production environment where the provided passwords must be kept secure.
* When you inspect an image again after changing hub project version, the previous version's BOM is cleared.
* Cannot be run from a directory with spaces in the name.
* Fails to inspect older versions of CentOS with error message: RpmExecutor    : error: db5 error(-30969) from dbenv->open: BDB0091 DB_VERSION_MISMATCH: Database environment version mismatch.
* Will in some cases produce file or link-related error messages unpacking images. These generally do not interfere with the ability to produce the Hub project or bill of materials.
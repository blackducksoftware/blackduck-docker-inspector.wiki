# Version 0.0.4
Known issues:
* The passwords provided to hub-docker-inspector are not encrypted in this version. Do not use in a production environment where passwords must be kept secure.
* When you inspect an image again after changing hub project version, previous version's BOM is cleared.
* Doesn't handle files/directories with spaces in the name.
* Unable to inspect older versions of CentOS.
* Will in some cases produce file or link-related error messages unpacking images. These generally do not interfere with the ability to produce the Hub project or bill of materials.
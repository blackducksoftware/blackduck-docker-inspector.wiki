# Introduction

Docker Inspector 6.0.0 introduces a new “REST client” mode, where Docker Inspector interacts with the containers it uses via HTTP GET operations to REST APIs, rather than via docker exec operations. We suggest you start testing and using the new REST client mode as soon as possible to help ensure a smooth transition. Information on how to use the new REST client mode can be found below. 

In REST client mode:
* Docker Inspector uses 3 ports on the host machine. It uses these ports to communicate with its own container-based services via HTTP GET operations on localhost URLs.
* The ports are configurable. In the case where you want to override the default ports, up to 3 additional properties must be set (via the command line or properties file).

# docker exec mode retirement plan

In Docker Inspector 6.x, Docker Inspector runs in docker exec mode by default (no change from 5.x). REST client mode is available as an option.

In Docker Inspector 7.x, Docker Inspector will run in REST client mode by default, but it will be possible to enable docker exec mode by setting a property. Docker exec mode should only be used as a temporary workaround in case of problems running in REST client mode.

In Docker Inspector 8.x, Docker Inspector will only support REST client mode.  



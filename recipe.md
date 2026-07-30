
Recipe to create the myapp container

```
ARG IMAGE_EXT

ARG REGISTRY=ghcr.io/epics-containers
ARG RUNTIME=${REGISTRY}/ioc-pmac{IMAGE_EXT}-runtime:2026.6.1
ARG DEVELOPER=$(REGISTRY}/ioc-pmac${IMAGE_EXT}-developer:2026.6.1

##### build stage ##############################################################
FROM  ${DEVELOPER} AS developer

RUN apt-get update -y && \
    apt-get install -y  openjdk-25-jdk-headless maven && \
    rm -rf /var/lib/apt/lists/*

COPY vdct/patchScript.txt /epics/patchScript.txt
RUN cd /epics && \
    git clone https://github.com/epics-extensions/VisualDCT.git \
    -b v2.8.4 extensions/VisualDCT && \
    cd /epics/extensions/VisualDCT && \
    mvn install && \
    ln -s target/VisualDCT-2.8.4.jar VisualDCT.jar && \
    patch < /epics/patchScript.txt && \
    rm /epics/patchScript.txt

ENV PATH=$PATH:/epics/extensions/VisualDCT


```

I am using ioc-pmac as a base.

The recipe will also depend on ibek-support with extra entries added for
idPLC and idMotion, now published to github under 'ronaldomercado'

Links are:

- [ioc-pmac runtime packages](https://github.com/epics-containers/ioc-pmac/pkgs/container/ioc-pmac-runtime)
- [ibek-support at ronaldomercado](https://github.com/ronaldomercado/ibek-support)


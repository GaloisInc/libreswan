FROM debian:bookworm-slim

ENV DEBIAN_FRONTEND=noninteractive

# Dependencies per README.md (Debian/Ubuntu list) plus tooling used by the
# build/test infrastructure (git, make, ctags for `make tags`, python for the
# test runners, nss-tools for `certutil`, audit headers for USE_LINUX_AUDIT).
RUN apt-get update && apt-get install -y --no-install-recommends \
        build-essential \
        pkg-config \
        bison \
        flex \
        libnss3-dev \
        libnss3-tools \
        libevent-dev \
        libunbound-dev \
        libpam0g-dev \
        libcap-ng-dev \
        libldns-dev \
        libcurl4-openssl-dev \
        libsystemd-dev \
        libaudit-dev \
        libselinux1-dev \
        libseccomp-dev \
        libkrb5-dev \
        xmlto \
        docbook-xsl \
        git \
        make \
        ca-certificates \
        python3 \
        exuberant-ctags \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /src

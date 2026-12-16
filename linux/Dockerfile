FROM ubuntu:resolute AS base
COPY packages.txt /opt/crates-build-env/

# These build stages allow a package configuration per target architecture. x86-64
# has some target-specific packages, aarch64 just uses the common package list.
FROM base AS arch-amd64
COPY packages-x86_64.txt /opt/crates-build-env/

FROM base AS arch-arm64

# Now, the actual build stage, using the expected package lists.
FROM arch-${TARGETARCH}
RUN apt-get update && \
    cat /opt/crates-build-env/packages*.txt | DEBIAN_FRONTEND=noninteractive xargs apt-get install -y && \
    rm -rf /var/lib/apt/lists/*

CMD ["bash"]

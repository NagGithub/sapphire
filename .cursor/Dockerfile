# Development environment for Eclipse Sapphire.
#
# Sapphire is a 2014-era Eclipse/OSGi project built with Apache Ant + PDE.
# Its documented prerequisites (see README.md) are "JDK 6 and Ant". The build
# additionally needs a Java 8-class runtime to launch the vintage Eclipse/PDE
# tooling and to run Ant (modern JDKs reject the `-source 1.5` compilation used
# by the releng Ant library, and the 2014 Equinox launcher predates the JPMS).
#
# Toolchain layout:
#   * Azul Zulu JDK 6  -> JDK_16_HOME  (compiler bootclasspath the build targets)
#   * Azul Zulu JDK 8  -> JAVA_HOME    (runs Ant + the Eclipse/PDE build engine)

FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      ca-certificates \
      curl \
      git \
      unzip \
      sudo \
      ant \
 && rm -rf /var/lib/apt/lists/*

# Ubuntu 24.04 images ship a default `ubuntu` user (uid 1000); create it only if
# it is missing, then grant passwordless sudo for parity with the default image.
RUN if ! id ubuntu >/dev/null 2>&1; then useradd -m -s /bin/bash ubuntu; fi \
 && echo 'ubuntu ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/ubuntu \
 && chmod 0440 /etc/sudoers.d/ubuntu

# Install the two JDKs the build relies on. Pinned to specific Azul Zulu builds
# for reproducibility. The archive folder names differ from the download file
# names, so stable `jdk6`/`jdk8` symlinks are created for the env vars below.
RUN mkdir -p /opt/java \
 && curl -fsSL -o /tmp/zulu6.tgz "https://cdn.azul.com/zulu/bin/zulu6.22.0.3-ca-jdk6.0.119-linux_x64.tar.gz" \
 && curl -fsSL -o /tmp/zulu8.tgz "https://cdn.azul.com/zulu/bin/zulu8.96.0.205-ca-jdk8.0.504-linux_x64.tar.gz" \
 && tar -xzf /tmp/zulu6.tgz -C /opt/java \
 && tar -xzf /tmp/zulu8.tgz -C /opt/java \
 && rm -f /tmp/zulu6.tgz /tmp/zulu8.tgz \
 && ln -s /opt/java/zulu6.22.0.3-jdk6.0.119-linux_x64 /opt/java/jdk6 \
 && ln -s /opt/java/zulu8.96.0.205-ca-jdk8.0.504-linux_x64 /opt/java/jdk8

ENV JAVA_HOME=/opt/java/jdk8
ENV JDK_16_HOME=/opt/java/jdk6
# The build fetches its Eclipse target platform from eclipse.org and verifies
# SHA-512 sums via a service that is now defunct; tolerate checksum lookup
# failures so cached/available artifacts are still usable.
ENV SAPPHIRE_IGNORE_CHECKSUM_ISSUES=true
ENV PATH=/opt/java/jdk8/bin:$PATH

USER ubuntu

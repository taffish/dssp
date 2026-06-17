FROM ubuntu:24.04 AS builder

ARG DSSP_VERSION=4.6.1
ARG DSSP_TAG=v4.6.1
ARG DSSP_SHA256=5ddb8274f03ac0338adffcd661989f515fffb95d40afca404cf2677024256ae3
ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    apt-get -o Acquire::Retries=5 update; \
    for attempt in 1 2 3 4 5; do \
        if apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
            build-essential \
            ca-certificates \
            cmake \
            curl \
            git \
            libeigen3-dev \
            libpcre2-dev \
            ninja-build \
            pkg-config \
            zlib1g-dev; then \
            break; \
        fi; \
        if [ "$attempt" = 5 ]; then exit 1; fi; \
        apt-get -o Acquire::Retries=5 update; \
        sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

ARG CCD_GZIP_SHA256=7685f724e46c4fe45e0a5506224dc06e7d754db9ab97e124080a00f637f3475a
ARG CCD_CIF_SHA256=ab05819c85e2b8005dfc1c3e1ba9580cca3b0482aea26e85f5cf9cb595e7895f

WORKDIR /tmp/dssp-build

RUN set -eux; \
    curl -fsSL -o dssp.tar.gz "https://github.com/PDB-REDO/dssp/archive/refs/tags/${DSSP_TAG}.tar.gz"; \
    echo "${DSSP_SHA256}  dssp.tar.gz" | sha256sum -c -; \
    mkdir src; \
    tar -xzf dssp.tar.gz -C src --strip-components=1

WORKDIR /tmp/dssp-build/src

RUN set -eux; \
    cmake -S . -B build -G Ninja \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=/opt/dssp \
        -DBUILD_TESTING=OFF \
        -DBUILD_PYTHON_MODULE=OFF \
        -DBUILD_DOCUMENTATION=OFF \
        -DINSTALL_LIBRARY=OFF; \
    cmake --build build; \
    cmake --install build; \
    mkdir -p /opt/dssp/share/doc/dssp /opt/dssp/share/licenses/dssp /opt/dssp/share/testdata; \
    cp README.md changelog doc/mkdssp.md doc/mkdssp.html /opt/dssp/share/doc/dssp/; \
    cp LICENSE /opt/dssp/share/licenses/dssp/LICENSE; \
    cp test/1cbs.cif.gz test/pdb1cbs.ent.gz test/1cbs.dssp test/1cbs-dssp.cif test/minimal-components.cif /opt/dssp/share/testdata/; \
    curl -fsSL -o components.cif.gz "https://files.wwpdb.org/pub/pdb/data/monomers/components.cif.gz"; \
    echo "${CCD_GZIP_SHA256}  components.cif.gz" | sha256sum -c -; \
    gzip -cd components.cif.gz > /opt/dssp/share/libcifpp/components.cif; \
    echo "${CCD_CIF_SHA256}  /opt/dssp/share/libcifpp/components.cif" | sha256sum -c -; \
    rm -f components.cif.gz; \
    { \
        echo "DSSP ${DSSP_VERSION}"; \
        echo "tag=${DSSP_TAG}"; \
        echo "source=https://github.com/PDB-REDO/dssp/archive/refs/tags/${DSSP_TAG}.tar.gz"; \
        echo "sha256=${DSSP_SHA256}"; \
        echo "ccd_components_gzip=https://files.wwpdb.org/pub/pdb/data/monomers/components.cif.gz"; \
        echo "ccd_components_gzip_sha256=${CCD_GZIP_SHA256}"; \
        echo "ccd_components_cif_sha256=${CCD_CIF_SHA256}"; \
        echo "upstream_commit=d8278f9f4f8c49fc353b580b7d0d7bc8b1b4e384"; \
        echo "dependencies=libmcfp v1.4.2 and libcifpp v10.0.2 via upstream CMake CPM"; \
        echo "build=source, CMake, mkdssp CLI only, Python module disabled"; \
    } > /opt/dssp/share/doc/dssp/source.txt

FROM ubuntu:24.04

ARG DSSP_VERSION=4.6.1
ARG DSSP_SHA256=5ddb8274f03ac0338adffcd661989f515fffb95d40afca404cf2677024256ae3
ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    apt-get -o Acquire::Retries=5 update; \
    for attempt in 1 2 3 4 5; do \
        if apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
            ca-certificates \
            gzip \
            libc-bin \
            libgcc-s1 \
            libpcre2-8-0 \
            libstdc++6 \
            zlib1g \
            grep; then \
            break; \
        fi; \
        if [ "$attempt" = 5 ]; then exit 1; fi; \
        apt-get -o Acquire::Retries=5 update; \
        sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

ARG CCD_CIF_SHA256=ab05819c85e2b8005dfc1c3e1ba9580cca3b0482aea26e85f5cf9cb595e7895f

COPY --from=builder /opt/dssp /opt/dssp

RUN set -eux; \
    ln -s /opt/dssp/bin/mkdssp /usr/local/bin/mkdssp; \
    chmod -R a+rX /opt/dssp

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=dssp

RUN set -eux; \
    command -v mkdssp >/dev/null; \
    grep -Fx "DSSP ${DSSP_VERSION}" /opt/dssp/share/doc/dssp/source.txt >/dev/null; \
    grep -F "sha256=${DSSP_SHA256}" /opt/dssp/share/doc/dssp/source.txt >/dev/null; \
    grep -F "ccd_components_cif_sha256=${CCD_CIF_SHA256}" /opt/dssp/share/doc/dssp/source.txt >/dev/null; \
    test -s /opt/dssp/share/libcifpp/mmcif_pdbx.dic; \
    test -s /opt/dssp/share/libcifpp/dssp-extension.dic; \
    test -s /opt/dssp/share/libcifpp/components.cif; \
    test -s /opt/dssp/share/testdata/1cbs.cif.gz; \
    test -s /opt/dssp/share/testdata/pdb1cbs.ent.gz; \
    mkdssp --version 2>&1 | grep -F "mkdssp version ${DSSP_VERSION}" >/dev/null; \
    mkdssp --help 2>&1 | grep -F "Usage: mkdssp" >/dev/null; \
    mkdssp --help 2>&1 | grep -F -- "--output-format" >/dev/null; \
    tmp=/tmp/taf-dssp-build-check; \
    rm -rf "$tmp"; \
    mkdir -p "$tmp"; \
    mkdssp /opt/dssp/share/testdata/1cbs.cif.gz "$tmp/1cbs-annotated.cif" > "$tmp/mmcif.stdout" 2> "$tmp/mmcif.stderr"; \
    test -s "$tmp/1cbs-annotated.cif"; \
    grep -F "_struct_conf.conf_type_id" "$tmp/1cbs-annotated.cif" >/dev/null; \
    grep -F "_software.name" "$tmp/1cbs-annotated.cif" >/dev/null; \
    if grep -F "Configuration error" "$tmp/mmcif.stderr"; then exit 1; fi; \
    mkdssp --output-format=dssp /opt/dssp/share/testdata/pdb1cbs.ent.gz "$tmp/1cbs.dssp" > "$tmp/pdb.stdout" 2> "$tmp/pdb.stderr"; \
    test -s "$tmp/1cbs.dssp"; \
    grep -F "Secondary Structure Definition by the program DSSP" "$tmp/1cbs.dssp" >/dev/null; \
    grep -F "TOTAL NUMBER OF RESIDUES" "$tmp/1cbs.dssp" >/dev/null; \
    if grep -F "Configuration error" "$tmp/pdb.stderr"; then exit 1; fi; \
    rm -rf "$tmp"; \
    ldd "$(command -v mkdssp)" > /tmp/dssp-ldd.txt; \
    if grep -F "not found" /tmp/dssp-ldd.txt; then exit 1; fi; \
    rm -f /tmp/dssp-ldd.txt

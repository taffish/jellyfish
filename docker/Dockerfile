ARG JELLYFISH_VERSION=2.3.1
ARG JELLYFISH_SOURCE_SHA256=ee032b57257948ca0f0610883099267572c91a635eecbd88ae5d8974c2430fcd
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

FROM debian:12-slim AS builder

ARG JELLYFISH_VERSION
ARG JELLYFISH_SOURCE_SHA256
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            build-essential \
            ca-certificates \
            curl \
            libhts-dev \
            pkg-config; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build/jellyfish

RUN set -eux; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://github.com/gmarcais/Jellyfish/releases/download/v${JELLYFISH_VERSION}/jellyfish-${JELLYFISH_VERSION}.tar.gz" \
      -o jellyfish.tar.gz; \
    echo "${JELLYFISH_SOURCE_SHA256}  jellyfish.tar.gz" | sha256sum -c -; \
    tar -xzf jellyfish.tar.gz --strip-components=1; \
    ./configure \
      --prefix=/opt/jellyfish \
      --disable-dependency-tracking \
      --enable-htslib; \
    grep -F "#define HAVE_HTSLIB 1" config.h >/dev/null; \
    make -j"$(nproc)"; \
    make install; \
    mkdir -p /opt/jellyfish/share/doc/jellyfish; \
    cp -a README LICENSE-BSD-3-Clause LICENSE-GPL-3.0 doc /opt/jellyfish/share/doc/jellyfish/; \
    /opt/jellyfish/bin/jellyfish --version | grep -F "jellyfish ${JELLYFISH_VERSION}" >/dev/null; \
    /opt/jellyfish/bin/jellyfish count --help 2>&1 | grep -F "Usage: jellyfish count" >/dev/null

FROM debian:12-slim

ARG JELLYFISH_VERSION
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            gzip \
            libgcc-s1 \
            libhts3 \
            libstdc++6; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/jellyfish /opt/jellyfish

ENV PATH=/opt/jellyfish/bin:${PATH}
ENV MANPATH=/opt/jellyfish/share/man
ENV PKG_CONFIG_PATH=/opt/jellyfish/lib/pkgconfig
ENV JELLYFISH_HOME=/opt/jellyfish

RUN set -eux; \
    printf "/opt/jellyfish/lib\n" > /etc/ld.so.conf.d/jellyfish.conf; \
    ldconfig; \
    command -v jellyfish >/dev/null; \
    command -v bash >/dev/null; \
    command -v gzip >/dev/null; \
    command -v gunzip >/dev/null; \
    jellyfish --version | grep -F "jellyfish ${JELLYFISH_VERSION}" >/dev/null; \
    jellyfish --help 2>&1 | grep -F "Usage: jellyfish" >/dev/null; \
    jellyfish count --help 2>&1 | grep -F "Usage: jellyfish count" >/dev/null; \
    jellyfish dump --help 2>&1 | grep -F "Usage: jellyfish dump" >/dev/null; \
    jellyfish histo --help 2>&1 | grep -F "Usage: jellyfish histo" >/dev/null; \
    jellyfish query --help 2>&1 | grep -F "Usage: jellyfish query" >/dev/null; \
    jellyfish stats --help 2>&1 | grep -F "Usage: jellyfish stats" >/dev/null; \
    jellyfish info --help 2>&1 | grep -F "Usage: jellyfish info" >/dev/null; \
    jellyfish merge --help 2>&1 | grep -F "Usage: jellyfish merge" >/dev/null; \
    jellyfish mem --help 2>&1 | grep -F "Usage: jellyfish mem" >/dev/null; \
    jellyfish bc --help 2>&1 | grep -F "Usage: jellyfish bc" >/dev/null; \
    jellyfish cite --help 2>&1 | grep -F "Usage: jellyfish cite" >/dev/null; \
    ldd "$(command -v jellyfish)" | grep -F "libjellyfish-2.0" >/dev/null; \
    ldd "$(command -v jellyfish)" | grep -F "libhts" >/dev/null

RUN set -eux; \
    mkdir -p /tmp/jellyfish-check; \
    cd /tmp/jellyfish-check; \
    printf ">seq1\nACGTACGTACGT\n>seq2\nACGTACGT\n" > reads.fa; \
    jellyfish count -m 4 -s 100 -t 1 -C -o counts.jf reads.fa; \
    test -s counts.jf; \
    jellyfish dump -c counts.jf > dump.tsv; \
    grep -F "ACGT 5" dump.tsv >/dev/null; \
    jellyfish query counts.jf ACGT > query.txt; \
    grep -F "ACGT 5" query.txt >/dev/null; \
    jellyfish histo counts.jf > histo.tsv; \
    grep -E "^3[[:space:]]+1$" histo.tsv >/dev/null; \
    jellyfish stats counts.jf > stats.txt; \
    grep -F "Distinct:" stats.txt >/dev/null; \
    gzip -c reads.fa > reads.fa.gz; \
    gunzip -c reads.fa.gz | jellyfish count -m 4 -s 100 -t 1 -C -o pipe.jf /dev/fd/0; \
    test -s pipe.jf; \
    jellyfish query pipe.jf ACGT | grep -F "ACGT 5" >/dev/null; \
    printf "@SQ\tSN:chr1\tLN:12\nr1\t0\tchr1\t1\t60\t12M\t*\t0\t0\tACGTACGTACGT\tFFFFFFFFFFFF\n" > reads.sam; \
    jellyfish count -m 4 -s 100 -t 1 -C -o sam.jf reads.sam; \
    test -s sam.jf; \
    jellyfish query sam.jf ACGT | grep -F "ACGT 3" >/dev/null; \
    printf ">seq3\nACGTACGTACGT\n" > reads3.fa; \
    printf ">seq4\nACGTACGT\n" > reads4.fa; \
    jellyfish count -m 4 -s 100 -t 1 -C -o a.jf reads3.fa; \
    jellyfish count -m 4 -s 100 -t 1 -C -o b.jf reads4.fa; \
    jellyfish info a.jf | grep -F "canonical: yes" >/dev/null; \
    jellyfish merge -o merged.jf a.jf b.jf; \
    test -s merged.jf; \
    jellyfish query merged.jf ACGT | grep -F "ACGT 5" >/dev/null; \
    jellyfish cite | grep -F "Bioinformatics" >/dev/null; \
    cd /; \
    rm -rf /tmp/jellyfish-check

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=jellyfish

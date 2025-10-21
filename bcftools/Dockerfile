FROM ubuntu:24.04
WORKDIR /app

# install tools needed for bcftools installation
RUN apt-get update \
    && apt-get install -y --no-install-recommends libcurl4-openssl-dev ca-certificates git make zlib1g-dev libgsl-dev libperl-dev libbz2-dev liblzma-dev gcc autoconf \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* \
    # clone githubs
    && git clone --recurse-submodules https://github.com/samtools/htslib.git \
    && git clone https://github.com/samtools/bcftools.git \
    # install GEM
    && cd bcftools/ \
    && autoheader \
    && autoconf \
    && ./configure --enable-libgsl --enable-perl-filters \
    && make \
    # move scripts to path
    && mv * /usr/local/bin
    
USER root

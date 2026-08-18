FROM ensemblorg/ensembl-vep:latest

WORKDIR /app
USER root

# set variables
ENV PATH="/root/miniconda3/bin:${PATH}"
ARG PATH="/root/miniconda3/bin:${PATH}"

# install dependencies
RUN apt-get update \
    && apt-get install -y --no-install-recommends tar libncurses5-dev automake wget bash libcurl4-openssl-dev ca-certificates git make zlib1g-dev libgsl-dev libperl-dev libbz2-dev liblzma-dev gcc autoconf \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* \
    # install and configure conda
    && wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh \
    && mkdir /root/.conda \
    && bash Miniconda3-latest-Linux-x86_64.sh -b \
    && rm -f Miniconda3-latest-Linux-x86_64.sh \
    && conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main \
    && conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r \
    && conda config --prepend channels bioconda \
    && conda config --prepend channels conda-forge \
    # install conda packages
    && conda install -y -n base -c conda-forge -c bioconda cyvcf2 numpy pandas tqdm pyarrow \
    # git clone bcftools, samtools, and htslib
    && git clone --recurse-submodules https://github.com/samtools/htslib.git \
    && git clone https://github.com/samtools/bcftools.git \
    && git clone https://github.com/samtools/samtools.git \
    # install bcftools
    && cd bcftools/ \
    && autoheader \
    && autoconf \
    && ./configure --enable-libgsl --enable-perl-filters \
    && make \
    # install htslib
    && cd ../htslib/ \
    && autoreconf -i \
    && ./configure \
    && make \
    && make install \
    # install samtools
    && cd ../samtools/ \
    && autoheader \
    && autoconf -Wno-syntax \
    && ./configure \
    && make \
    && make install

USER root

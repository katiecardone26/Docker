FROM continuumio/miniconda3

WORKDIR /app

RUN apt-get update \
    # install packages needed for PLINK, NEAT plots and biofilter installation
    && apt-get install -y --no-install-recommends wget unzip \
    && rm -rf /var/lib/apt/lists/* \
    # install PLINK
    && wget https://s3.amazonaws.com/plink2-assets/alpha7/plink2_linux_x86_64_20260818.zip \
    && unzip plink2_linux_x86_64_20260818.zip \
    && rm -rf plink2_linux_x86_64_20260818.zip \
    # move plink2 executable to $PATH
    && mv plink2 /usr/bin

USER root

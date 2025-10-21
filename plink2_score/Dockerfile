FROM continuumio/miniconda3

WORKDIR /app

RUN apt-get update \
    # install tools needed to install plink
    && apt-get install -y --no-install-recommends wget unzip \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* \
    # install plink2
    && wget https://s3.amazonaws.com/plink2-assets/alpha5/plink2_linux_x86_64_20240105.zip \
    && unzip plink2_linux_x86_64_20240105.zip \
    && rm -rf plink2_linux_x86_64_20240105.zip \
    # move plink2 executable to $PATH
    && mv plink2 /usr/bin \
    # install R and python packages needed for pipeline
    && conda install -y -n base -c conda-forge pandas seaborn scipy matplotlib \
    && conda clean --all --yes

USER root

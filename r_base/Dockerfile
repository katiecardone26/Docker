FROM continuumio/miniconda3
WORKDIR /app

# install common python packages & bash tools
RUN apt-get update \
    && apt-get install -y --no-install-recommends coreutils grep gzip \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* \
    && conda install -y -n base -c conda-forge -c bioconda r-argparse r-base r-essentials r-tidyverse r-mice r-data.table \
    && conda clean --all --yes

USER root

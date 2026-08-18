FROM continuumio/miniconda3
WORKDIR /app

# install common python packages & bash tools
RUN apt-get update \
    && apt-get install -y --no-install-recommends coreutils curl \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* \
    && conda install -y -n base -c conda-forge -c bioconda pandas "pyspark=3.5.*" openjdk=11 python=3.11 \
    && conda clean --all --yes \
    && pip install --no-cache-dir "setuptools<81" \
    && pip install --no-cache-dir hail==0.2.135

ENV JAVA_HOME=/opt/conda/lib/jvm
ENV PATH=$JAVA_HOME/bin:$PATH

RUN curl -L https://raw.githubusercontent.com/broadinstitute/install-gcs-connector/master/install_gcs_connector.py | python3

USER root
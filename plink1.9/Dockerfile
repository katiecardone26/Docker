FROM continuumio/miniconda3 

WORKDIR /app

RUN apt-get update \
    # install tools needed to install plink
    && apt-get install -y --no-install-recommends wget unzip \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* \
    # install plink
    && wget https://s3.amazonaws.com/plink1-assets/plink_linux_x86_64_20231211.zip \
    && unzip plink_linux_x86_64_20231211.zip \
    && rm -rf plink_linux_x86_64_20231211.zip \
    # move plink executable to $PATH
    && mv plink /usr/bin
   
USER root

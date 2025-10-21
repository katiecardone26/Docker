FROM mambaorg/micromamba
WORKDIR /app

USER root

COPY snpinfo_mult_1kg_hm3_map_b37_b38 /app/snpinfo_mult_1kg_hm3_map_b37_b38
COPY snpinfo_mult_ukbb_hm3_map_b37_b38 /app/snpinfo_mult_ukbb_hm3_map_b37_b38

RUN chmod +r /app/snpinfo_mult_1kg_hm3_map_b37_b38
RUN chmod +r /app/snpinfo_mult_ukbb_hm3_map_b37_b38

RUN apt-get update \
    && apt-get install -y --no-install-recommends git wget tar unzip \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

RUN mkdir plink

RUN wget -P plink https://s3.amazonaws.com/plink2-assets/alpha5/plink2_linux_x86_64_20240105.zip

WORKDIR plink

RUN unzip plink2_linux_x86_64_20240105.zip

RUN rm -rf plink2_linux_x86_64_20240105.zip

WORKDIR /app

RUN mv plink/plink2 /usr/bin

USER $MAMBA_USER

RUN git clone --depth 1 -b master https://github.com/getian107/PRScsx.git

RUN micromamba install -y -n base -c conda-forge scipy=1.11.4 h5py pandas seaborn matplotlib pathlib python=3.11 r-base=4.3 r-tidyverse=2.0.0 && \
    micromamba clean --all --yes

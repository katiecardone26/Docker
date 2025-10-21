FROM mambaorg/micromamba
WORKDIR /app

USER root
RUN apt-get update \
    && apt-get install -y --no-install-recommends git wget tar unzip \
    && rm -rf /var/lib/apt/lists/*

RUN wget https://s3.amazonaws.com/plink2-assets/alpha5/plink2_linux_x86_64_20240105.zip && \
    unzip plink2_linux_x86_64_20240105.zip && \
    mv plink2 /usr/bin && \
    rm plink2_linux_x86_64_20240105.zip && \
    rm -rf /var/lib/apt/lists/*

RUN git clone https://github.com/omerwe/polyfun.git
RUN rm -r polyfun/example_data/
RUN rm -r polyfun/gold/

USER $MAMBA_USER

RUN micromamba install -y -n base -c conda-forge python=3.8 pandas numpy bitarray pyarrow tqdm scipy scikit-learn pandas-plink pip packaging && \
    micromamba clean --all --yes

# RUN pip install bgen=1.2.10

USER $ROOT


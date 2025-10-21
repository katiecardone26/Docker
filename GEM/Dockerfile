FROM ubuntu:24.04
WORKDIR /app

# install tools needed for GEM installation
RUN apt-get update \
    && apt-get install -y --no-install-recommends intel-mkl libeigen3-dev libz-dev libboost-all-dev g++ liblapacke-dev libc6-dev gcc ca-certificates git make libgsl-dev liblapack3 liblapack-dev libopenblas-dev \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* \
    && cd /usr/include \
    && ln -sf eigen3/Eigen Eigen \
    && cd /app \
    # clone github
    && git clone https://github.com/large-scale-gxe-methods/GEM \
    # install GEM
    && cd GEM/src/ \
    && make \
    # move scripts to path
    && mv * /usr/bin/
    


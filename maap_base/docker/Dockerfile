FROM debian:12

ARG MINIFORGE_VERSION="26.9.4-2"
RUN apt-get update -y && apt-get install -y vim wget git curl bzip2 && \
    apt-get clean all

RUN groupadd conda-users

RUN wget -O Miniforge3-installer.sh https://github.com/conda-forge/miniforge/releases/download/${MINIFORGE_VERSION}/Miniforge3-${MINIFORGE_VERSION}-Linux-x86_64.sh && \
    bash Miniforge3-installer.sh -b -p /opt/conda && \
    chgrp -R conda-users /opt/conda/ && chmod -R 775 /opt/conda/ && \
    /opt/conda/bin/conda config --system --set channel_priority strict && \
    /opt/conda/bin/conda config --system --add channels conda-forge && \
    /opt/conda/bin/conda config --system --remove channels defaults 2>/dev/null || true && \
    /opt/conda/bin/conda clean -afy && \
    rm Miniforge3-installer.sh && \
    echo "source /opt/conda/etc/profile.d/conda.sh" >> /root/.bashrc

ENV PATH=/opt/conda/bin:$PATH

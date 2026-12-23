FROM ubuntu:22.04
ENV DEBIAN_FRONTEND=noninteractive
ENV HOME=/root
RUN apt-get -o Acquire::Retries=10 update && \
    apt-get -o Acquire::Retries=10 install -y baresip iproute2 iputils-ping tcpdump nano && \
    rm -rf /var/lib/apt/lists/*
COPY setphone /usr/local/bin/setphone
COPY phone /usr/local/bin/phone
RUN chmod +x /usr/local/bin/setphone /usr/local/bin/phone
CMD ["/bin/bash", "-c", "setphone; exec /bin/bash"]

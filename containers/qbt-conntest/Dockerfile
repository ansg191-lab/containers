FROM debian:13.8-slim@sha256:faa19aad47c2bab02ff384beff2e98af8a452d6a089015a639b502e123d48979

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        netcat-openbsd \
        curl \
        jq && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /app

ADD --chmod=0755 check.sh /app/check.sh

ENTRYPOINT ["/app/check.sh"]

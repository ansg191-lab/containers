FROM debian:13.8-slim@sha256:353279db7fe205451ab3aaf24621c31ce51c344b72fc8a1e9e8003dc03833747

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

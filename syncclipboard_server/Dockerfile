FROM jericx/syncclipboard-server@sha256:6deb2b22b3ed81bbd85f531065b55e5ba0e950611c6d3790e861b3bb915e5988
RUN apt-get update \
    && apt-get install -y --no-install-recommends jq \
    && rm -rf /var/lib/apt/lists/*
COPY run.sh /run-syncclipboard.sh
ENTRYPOINT ["/bin/sh", "/run-syncclipboard.sh"]

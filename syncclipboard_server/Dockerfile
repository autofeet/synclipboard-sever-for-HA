FROM jericx/syncclipboard-server@sha256:4e38e570d2d6c3eee55525ad2305b5414bad02b4aa89d546e5b4dbb6f7d91fec
RUN apt-get update \
    && apt-get install -y --no-install-recommends jq \
    && rm -rf /var/lib/apt/lists/*
COPY run.sh /run-syncclipboard.sh
ENTRYPOINT ["/bin/sh", "/run-syncclipboard.sh"]

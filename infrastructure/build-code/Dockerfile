FROM alpine:3.25@sha256:5cae533270ab7301a6d13ec3c452b0c9e5b5072dd042cd66a03b3d870b7ee0f1
LABEL MAINTAINER="Madhu Akula" INFO="Kubernetes Goat"

COPY app-arm64.tar.gz /app-arm64.tar.gz
COPY app.tar.gz /app.tar.gz

RUN apk --no-cache add git py3-pip \
    && pip install truffleHog; \
    if [ `uname -m` = "aarch64" ]; then \
    	tar -xvzf app-arm64.tar.gz -C / ; \
    else \
    	tar -xvzf app.tar.gz -C / ; \
    fi; \
    rm /app.tar.gz /app-arm64.tar.gz

EXPOSE 3000

WORKDIR /app/

CMD ["./app"]

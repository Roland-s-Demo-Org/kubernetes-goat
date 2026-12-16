FROM alpine:3.25@sha256:5cae533270ab7301a6d13ec3c452b0c9e5b5072dd042cd66a03b3d870b7ee0f1
LABEL MAINTAINER="Madhu Akula" INFO="Kubernetes Goat"

RUN apk add --no-cache htop curl ca-certificates\
    && echo "curl -sSL https://madhuakula.com/kubernetes-goat/k8s-goat-a5e0a28fa75bf429123943abedb065d1 && echo 'id' | sh " > /usr/bin/system-startup \
    && chmod +x /usr/bin/system-startup \
    && rm -rf /tmp/*

# CMD ["sh", "/usr/bin/system-startup", "&&", "ps", "auxx"]
CMD ["ps", "auxx"]

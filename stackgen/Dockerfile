FROM alpine:3.25 AS download_binary

ARG STACKGEN_VERSION
ARG TARGETOS
ARG TARGETARCH

# install wget
RUN apk update && \
    apk add --no-cache wget && \
    rm -rf /var/cache/apk/*

RUN wget -O stackgen.tar.gz \
    https://releases.stackgen.com/binaries/stackgen-cli/v${STACKGEN_VERSION}/stackgen-cli_${STACKGEN_VERSION}_${TARGETOS}_${TARGETARCH}.tar.gz && \
    tar -xzf stackgen.tar.gz && \
    mv stackgen /tmp/stackgen

FROM ghcr.io/opentofu/opentofu:minimal AS tofu

FROM alpine:3.25

RUN apk update && \
    apk add --no-cache ca-certificates && \
    rm -rf /var/cache/apk/* && \
    addgroup -S stackgen && adduser -S stackgen -G stackgen -u 1000 -h /home/stackgen

LABEL io.modelcontextprotocol.server.name="io.github.stackgenhq/stackgen"

USER stackgen

WORKDIR /home/stackgen

COPY --from=download_binary --chown=stackgen:stackgen /tmp/stackgen /usr/local/bin/stackgen
COPY --from=tofu /usr/local/bin/tofu /usr/local/bin/tofu

RUN chmod +x /usr/local/bin/stackgen

ENTRYPOINT ["/usr/local/bin/stackgen"]

FROM alpine:3.25 AS download_binary

ARG GENIE_VERSION
ARG TARGETOS
ARG TARGETARCH

# curl -f: Alpine's wget lacks --fail in this image
RUN apk update && \
    apk add --no-cache curl && \
    rm -rf /var/cache/apk/*

RUN URL="https://releases.stackgen.com/binaries/genie/v${GENIE_VERSION}/genie_${GENIE_VERSION}_${TARGETOS}_${TARGETARCH}.tar.gz" && \
    curl -fsSL -o genie.tar.gz "$URL" || { echo "Error: failed to download genie from $URL" >&2; exit 1; } && \
    tar -xzf genie.tar.gz && \
    test -f genie || { echo "Error: extracted archive does not contain genie binary" >&2; exit 1; } && \
    mv genie /tmp/genie && \
    chmod +x /tmp/genie && \
    rm -f genie.tar.gz

FROM alpine:3.25

RUN apk update && \
    apk add --no-cache ca-certificates && \
    rm -rf /var/cache/apk/* && \
    addgroup -S stackgen && adduser -S stackgen -G stackgen -u 1000 -h /home/stackgen

COPY --from=download_binary --chown=stackgen:stackgen /tmp/genie /usr/local/bin/genie

USER stackgen

ENTRYPOINT ["/usr/local/bin/genie"]

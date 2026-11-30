FROM alpine:latest@sha256:f59abe656b692d901e184be3445e084786602108599d2a51d229c0f5a48c71bf

ARG POCKETBASE_VERSION=0.26.5
ARG TARGETARCH

RUN apk add --no-cache \
    ca-certificates \
    unzip \
    wget

# Download and install PocketBase (multi-arch support)
RUN ARCH=${TARGETARCH:-amd64} && \
    if [ "$ARCH" = "arm64" ]; then ARCH="arm64"; fi && \
    wget -q https://github.com/pocketbase/pocketbase/releases/download/v${POCKETBASE_VERSION}/pocketbase_${POCKETBASE_VERSION}_linux_${ARCH}.zip \
    && unzip pocketbase_${POCKETBASE_VERSION}_linux_${ARCH}.zip -d /usr/local/bin/ \
    && rm pocketbase_${POCKETBASE_VERSION}_linux_${ARCH}.zip \
    && chmod +x /usr/local/bin/pocketbase

EXPOSE 8090

CMD ["pocketbase", "serve", "--http=0.0.0.0:8090"]

FROM alpine:3.25.1 AS build

# hacdias/webdav release, tracked by Renovate (see renovate.json)
ARG VERSION=4.3.3
ARG TARGETOS
ARG TARGETARCH
ARG TARGETVARIANT

ADD https://github.com/hacdias/webdav/releases/download/v${VERSION}/${TARGETOS}-${TARGETARCH}${TARGETVARIANT}-webdav.tar.gz /tmp/webdav.tar.gz

WORKDIR /app

RUN tar -xf /tmp/webdav.tar.gz

FROM alpine:3.25.1 AS runtime

COPY --from=build /app/webdav /webdav

# gcompat: the linux-amd64 release binary is dynamically linked against glibc
# (since 4.3.x); arm64 is static, so the shim is harmless there.
# hadolint ignore=DL3018
RUN apk add --no-cache ca-certificates gcompat

EXPOSE 8888

USER 1000

ENV WD_PORT=8888

ENTRYPOINT [ "/webdav" ]

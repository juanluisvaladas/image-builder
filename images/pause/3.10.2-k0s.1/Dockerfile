ARG \
  # https://github.com/kubernetes/kubernetes/blob/e6bea155c582846cfc43bf77ebc342b4cb83c637/build/pause/Makefile#L20
  REVISION=e6bea155c582846cfc43bf77ebc342b4cb83c637 VERSION=3.10.2 \
  PAUSE_LINUX_HASH=14a3fe21ab5f8e62937a2b453e76f3b94b0d3c7c04c3d09bc37195f54c1695ea \
  PAUSE_WIN_HASH=0028c2f78748af07c3b652fb76d15f8d0a47e2dbd902d4eea710bb55657def27 \
  WINCAT_HASH=57fb4755f5f23a51183adcad43d127f115d219d3d10e1689e166b97fcc19e98c \
  ALPINE_IMAGE=docker.io/library/alpine:3.25.1@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e \
  GOLANG_IMAGE=docker.io/library/golang:1.27.5-alpine3.25@sha256:cf40e1b34de12ac6ed54971f02603801f1ae6071e4cf469d34af8b5f7ac5be3b \
  # https://github.com/kubernetes/kubernetes/blob/e6bea155c582846cfc43bf77ebc342b4cb83c637/build/pause/Makefile#L35
  WINDOWS_BASEIMAGE_2019=mcr.microsoft.com/oss/v2/kubernetes/windows-pause-image-base:v0.4.1-ltsc2019@sha256:df8180cf75fd8e9c3072fca2438b8e3bc90c94fac3733e0534afd8668d9119b7 \
  WINDOWS_BASEIMAGE_2022=mcr.microsoft.com/oss/v2/kubernetes/windows-pause-image-base:v0.4.1-ltsc2022@sha256:f5586c0629fdb4f2b4397ac0b4c6bdebf43de07b9ef948725b614e95287b94d9 \
  WINDOWS_BASEIMAGE_2025=mcr.microsoft.com/oss/v2/kubernetes/windows-pause-image-base:v0.4.1-ltsc2025@sha256:694cc7e930dc12ec7b6bf63d99046dda0e62b30fd89a76d915ce28862d0b25bd \
  WINDOWS_VERSION=

# Linux uses emulated builds
FROM $ALPINE_IMAGE AS build-pause-linux
RUN apk add --no-cache gcc musl-dev binutils
ARG REVISION
RUN wget -qO pause.c https://github.com/kubernetes/kubernetes/raw/$REVISION/build/pause/linux/pause.c
ARG PAUSE_LINUX_HASH
RUN --network=none echo "$PAUSE_LINUX_HASH  pause.c" | sha256sum -c -
ARG VERSION
RUN --network=none \
  gcc -Os -static -DVERSION=$VERSION -o /pause pause.c && strip /pause


# Windows uses cross compilation
FROM --platform=$BUILDPLATFORM $GOLANG_IMAGE AS build-windows


FROM build-windows AS build-pause-win
RUN apk add --no-cache mingw-w64-gcc
ARG REVISION
RUN wget -qO pause.c https://github.com/kubernetes/kubernetes/raw/$REVISION/build/pause/windows/pause.c
ARG PAUSE_WIN_HASH
RUN --network=none echo "$PAUSE_WIN_HASH  pause.c" | sha256sum -c -
ARG VERSION TARGETARCH
RUN --network=none \
  set -e \
  && case "$TARGETARCH" in \
    amd64) triple=x86_64-w64-mingw32 ;; \
    *) echo "Unsupported Windows architecture: $TARGETARCH" >&2; exit 1 ;; \
  esac \
  && $triple-gcc -Os -static -s -DVERSION=$VERSION -Wl,--no-insert-timestamp -o /pause.exe pause.c


FROM build-windows AS build-wincat
ARG REVISION
RUN wget -qO wincat.go https://github.com/kubernetes/kubernetes/raw/$REVISION/build/pause/windows/wincat/wincat.go
ARG WINCAT_HASH
RUN --network=none echo "$WINCAT_HASH  wincat.go" | sha256sum -c -
ARG TARGETARCH
ENV CGO_ENABLED=0 GOTOOLCHAIN=local GOTELEMETRY=off GOOS=windows GOARCH=$TARGETARCH
RUN --network=none \
  go build -trimpath -buildvcs=false -ldflags "-s -w" -o /wincat.exe wincat.go


FROM scratch AS final-linux
COPY --from=build-pause-linux /pause /pause
USER 65535:65535
ENTRYPOINT ["/pause"]


FROM $WINDOWS_BASEIMAGE_2019 AS windows-2019
FROM $WINDOWS_BASEIMAGE_2022 AS windows-2022
FROM $WINDOWS_BASEIMAGE_2025 AS windows-2025

# https://github.com/kubernetes/kubernetes/blob/master/build/pause/Dockerfile_windows
FROM windows-${WINDOWS_VERSION:-unspecified} AS final-windows
COPY --from=build-pause-win /pause.exe /pause.exe
COPY --from=build-wincat /wincat.exe /Windows/System32/wincat.exe
ENTRYPOINT ["/pause.exe"]


FROM final-$TARGETOS
ARG VERSION
LABEL org.opencontainers.image.licenses="Apache-2.0" \
      org.opencontainers.image.source="https://github.com/kubernetes/kubernetes" \
      org.opencontainers.image.version="$VERSION"

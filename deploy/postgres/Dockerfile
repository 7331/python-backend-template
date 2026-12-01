FROM golang:1.27-alpine@sha256:70bd7ddea8b6cbe5d6943cde279d6b67feb10cc924fb9100d1d8757c1575b280 AS wal_g_build
ARG WAL_G_VERSION=v3.0.9
ARG WAL_G_COMMIT=3e493188db28335fb93a45bd680c6ff8fc3028c1
RUN apk add --no-cache build-base git libsodium-dev
RUN git clone --quiet --depth 1 --branch "$WAL_G_VERSION" https://github.com/wal-g/wal-g /src/wal-g && \
    test "$(git -C /src/wal-g rev-parse HEAD)" = "$WAL_G_COMMIT"
WORKDIR /src/wal-g/main/pg
RUN --mount=type=cache,target=/root/go/pkg/mod --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=1 GOEXPERIMENT=jsonv2 go build -mod=mod -tags libsodium -trimpath \
      -ldflags "-s -w -X github.com/wal-g/wal-g/cmd/pg.walgVersion=$WAL_G_VERSION" -o /usr/local/bin/wal-g .

FROM postgres:19-alpine@sha256:cac45fb483caee3668946088a1c0532db89d5285c28dbfeac889b4068296e06f
RUN apk add --no-cache libsodium
COPY --from=wal_g_build /usr/local/bin/wal-g /usr/local/bin/wal-g

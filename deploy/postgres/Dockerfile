FROM golang:1.27-alpine@sha256:8a75a689dd0c842764e6df05ff6d8a06fd2c2824f3668352f747bef28e6b39fa AS wal_g_build
ARG WAL_G_VERSION=v3.0.9
ARG WAL_G_COMMIT=3e493188db28335fb93a45bd680c6ff8fc3028c1
RUN apk add --no-cache build-base git libsodium-dev
RUN git clone --quiet --depth 1 --branch "$WAL_G_VERSION" https://github.com/wal-g/wal-g /src/wal-g && \
    test "$(git -C /src/wal-g rev-parse HEAD)" = "$WAL_G_COMMIT"
WORKDIR /src/wal-g/main/pg
RUN --mount=type=cache,target=/root/go/pkg/mod --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=1 GOEXPERIMENT=jsonv2 go build -mod=mod -tags libsodium -trimpath \
      -ldflags "-s -w -X github.com/wal-g/wal-g/cmd/pg.walgVersion=$WAL_G_VERSION" -o /usr/local/bin/wal-g .

FROM postgres:19-alpine@sha256:6b82e2d3451fb17269ec8993e3aaad8e02f8d729c8c207a0a3cb83a3e938b6b8
RUN apk add --no-cache libsodium
COPY --from=wal_g_build /usr/local/bin/wal-g /usr/local/bin/wal-g

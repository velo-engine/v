## Builds a V image from the current checkout.
## Build:  docker build -f docker/Dockerfile -t vlang .
## Run:    docker run --rm -it -v "$PWD":/src -w /src vlang v run hello.v
FROM debian:bookworm-slim AS builder

RUN apt-get update \
  && apt-get install -y --no-install-recommends \
    build-essential ca-certificates git \
  && rm -rf /var/lib/apt/lists/*

WORKDIR /opt/vlang
COPY . .

RUN make \
  && ./v -version \
  && rm -rf /tmp/v

FROM debian:bookworm-slim

LABEL org.opencontainers.image.title="vlang" \
      org.opencontainers.image.description="The V programming language compiler" \
      org.opencontainers.image.licenses="MIT"

## V compiles to C, so the runtime image needs a C toolchain too.
RUN apt-get update \
  && apt-get install -y --no-install-recommends \
    build-essential ca-certificates git libssl-dev libsqlite3-dev \
  && rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/vlang /opt/vlang
RUN ln -s /opt/vlang/v /usr/local/bin/v \
  && git config --global --add safe.directory '*' \
  && v -version

ENV VTMP=/tmp/v \
    VMODULES=/tmp/vmodules

WORKDIR /src
CMD ["v"]

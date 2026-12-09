# ClusterFuzzLite build image (#231): the six cargo-fuzz targets in wasm-module/fuzz
FROM gcr.io/oss-fuzz-base/base-builder-rust@sha256:7fc5f87fad79a719bbc25b759cfb0db7a36b0c0425918cd084c8c854c528e07f
COPY . $SRC/rust-fetch
COPY .clusterfuzzlite/build.sh $SRC/
WORKDIR $SRC/rust-fetch

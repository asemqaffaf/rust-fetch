# ClusterFuzzLite build image (#231): the six cargo-fuzz targets in wasm-module/fuzz
FROM gcr.io/oss-fuzz-base/base-builder-rust@sha256:f17ba485c16f614eb1d19f8ca89bf8904b5ce6416f9a367617cd65e5107bf749
COPY . $SRC/rust-fetch
COPY .clusterfuzzlite/build.sh $SRC/
WORKDIR $SRC/rust-fetch

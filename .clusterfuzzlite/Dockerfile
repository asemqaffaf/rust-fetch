# ClusterFuzzLite build image (#231): the six cargo-fuzz targets in wasm-module/fuzz
FROM gcr.io/oss-fuzz-base/base-builder-rust@sha256:b68760c2629ebc6ebc1ac3338770e003dc915a596b71e63d446bd0effe9a90f5
COPY . $SRC/rust-fetch
COPY .clusterfuzzlite/build.sh $SRC/
WORKDIR $SRC/rust-fetch

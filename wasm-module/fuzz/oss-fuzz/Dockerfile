# Copy to projects/rust-fetch/ in google/oss-fuzz (see README.md in this directory)
FROM gcr.io/oss-fuzz-base/base-builder-rust@sha256:503035e2840f0e084684762b6b1ba4e5bde4a9999f2246ce9d4772f670812ea2
RUN git clone --depth 1 https://github.com/asemqaffaf/rust-fetch rust-fetch
WORKDIR rust-fetch
COPY build.sh $SRC/

# Copy to projects/rust-fetch/ in google/oss-fuzz (see README.md in this directory)
FROM gcr.io/oss-fuzz-base/base-builder-rust@sha256:f17ba485c16f614eb1d19f8ca89bf8904b5ce6416f9a367617cd65e5107bf749
RUN git clone --depth 1 https://github.com/asemqaffaf/rust-fetch rust-fetch
WORKDIR rust-fetch
COPY build.sh $SRC/

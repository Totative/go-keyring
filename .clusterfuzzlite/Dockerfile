FROM gcr.io/oss-fuzz-base/base-builder-go:v1@sha256:2e679910dce07919463c94ce778f52bdf06e5e8dd4123e88d3d0fe8b348c5941
COPY . $SRC/go-keyring
WORKDIR $SRC/go-keyring
COPY ./.clusterfuzzlite/build.sh $SRC/

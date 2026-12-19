FROM gcr.io/oss-fuzz-base/base-builder-go:v1@sha256:9c33a602280f6028d53cfd2a923c68ac6bd5e7c17e50336c2e3ae0a9739b1dc2
COPY . $SRC/go-keyring
WORKDIR $SRC/go-keyring
COPY ./.clusterfuzzlite/build.sh $SRC/

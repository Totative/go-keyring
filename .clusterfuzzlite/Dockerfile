FROM gcr.io/oss-fuzz-base/base-builder-go:v1@sha256:bfce035044bd29dc550fd2a35dce722f6db806404e317bb395799f2ec67a04ed
COPY . $SRC/go-keyring
WORKDIR $SRC/go-keyring
COPY ./.clusterfuzzlite/build.sh $SRC/

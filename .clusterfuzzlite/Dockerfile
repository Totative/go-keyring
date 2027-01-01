FROM gcr.io/oss-fuzz-base/base-builder-go:v1@sha256:6ff90cb6a48d67fd9cd0129ddf9b2e38270c22795c2d33f67fc0a703b948dc11
COPY . $SRC/go-keyring
WORKDIR $SRC/go-keyring
COPY ./.clusterfuzzlite/build.sh $SRC/

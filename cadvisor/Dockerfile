# cAdvisor built from source with a Go toolchain that has the October 2026
# crypto/x509 fix (go1.26.10+/go1.27.3+). Upstream release images are still
# built with Go 1.25, which did not get that fix. See issue #217.
# The build mirrors upstream's deploy/Dockerfile for the same tag.
ARG UPSTREAM_VERSION_CADVISOR

##########################
# Build
##########################
FROM golang:1.27-alpine3.24 AS build
ARG UPSTREAM_VERSION_CADVISOR

RUN apk --no-cache add bash build-base device-mapper findutils git \
      libc6-compat linux-headers ndctl-dev pkgconfig thin-provisioning-tools wget zfs

ARG LIBPFM_VERSION=4.11.0
ARG LIBPFM_SHA256=5da5f8872bde14b3634c9688d980f68bda28b510268723cc12973eedbab9fecc
RUN wget -O libpfm.tar.gz https://sourceforge.net/projects/perfmon2/files/libpfm4/libpfm-${LIBPFM_VERSION}.tar.gz && \
    echo "${LIBPFM_SHA256}  libpfm.tar.gz" | sha256sum -c && \
    tar -xzf libpfm.tar.gz && rm libpfm.tar.gz && \
    # As upstream: override DBG to drop -Werror, which newer musl headers trip.
    DBG="-g -Wall" make -e -C libpfm-${LIBPFM_VERSION} && \
    make install -C libpfm-${LIBPFM_VERSION}

WORKDIR /go/src/github.com/google/cadvisor
RUN git clone --depth 1 --branch ${UPSTREAM_VERSION_CADVISOR} \
      https://github.com/google/cadvisor.git .

# Same tags as upstream; libipmctl stays disabled upstream (cadvisor#3482).
RUN VERSION=${UPSTREAM_VERSION_CADVISOR} GO_FLAGS="-tags=libpfm,netgo" ./build/build.sh

##########################
# Final stage
##########################
FROM alpine:3.24

RUN apk --no-cache add ca-certificates libc6-compat device-mapper findutils ndctl thin-provisioning-tools zfs && \
    echo 'hosts: files mdns4_minimal [NOTFOUND=return] dns mdns4' >> /etc/nsswitch.conf

COPY --from=build /usr/local/lib/libpfm.so* /usr/local/lib/
COPY --from=build /go/src/github.com/google/cadvisor/_output/cadvisor /usr/bin/cadvisor
COPY --from=build /go/src/github.com/google/cadvisor/deploy/entrypoint.sh /usr/bin/entrypoint.sh
COPY --from=build /go/src/github.com/google/cadvisor/deploy/healthcheck.sh /usr/bin/healthcheck.sh
RUN chmod +x /usr/bin/entrypoint.sh /usr/bin/healthcheck.sh

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s \
  CMD /usr/bin/healthcheck.sh

ENTRYPOINT ["/usr/bin/entrypoint.sh"]

# syntax=docker/dockerfile:1

ARG ALPINE_VERSION=3.25
ARG LLVM=23

ARG CC=xx-clang
ARG CCWARN="-Wno-deprecated-non-prototype -Wno-shorten-64-to-32 -Wno-format"
ARG CFLAGS="-O3 -pipe -march=armv7-a -mtune=cortex-a15 -mfpu=neon-vfpv4 -mfloat-abi=hard -mthumb -fomit-frame-pointer -flto -ffunction-sections -fdata-sections ${CCWARN}"
ARG LDFLAGS="-fuse-ld=lld -flto -rtlib=compiler-rt -unwindlib=libunwind -Wl,--lto-O3,-O2,--gc-sections,--icf=safe,--strip-all,--as-needed,--sort-common -Wl,-z,relro -Wl,-z,now"
ARG RUSTFLAGS="-C target-cpu=cortex-a15 \
    -C linker=clang -C linker-plugin-lto -C link-arg=-fuse-ld=lld \
    -C link-arg=--target=armv7-alpine-linux-musleabihf \
    -C link-arg=-rtlib=compiler-rt -C link-arg=-unwindlib=libunwind \
    -C link-arg=-Wl,--gc-sections,--icf=safe,--strip-all,--as-needed"

FROM --platform=$BUILDPLATFORM tonistiigi/xx AS xx
FROM --platform=$BUILDPLATFORM alpine:$ALPINE_VERSION AS builder
COPY --link --from=xx / /

ARG BUILDPLATFORM TARGETPLATFORM TARGETOS TARGETARCH TARGETVARIANT LLVM
#    linux/amd64   linux/arm/v7   linux      arm         v7
ENV BUILDPLATFORM=$BUILDPLATFORM
ENV TARGETPLATFORM=$TARGETPLATFORM
ENV TARGETOS=$TARGETOS
ENV TARGETARCH=$TARGETARCH
ENV TARGETVARIANT=$TARGETVARIANT

ARG SYSROOT=armv7-alpine-linux-musleabihf
ARG BUILDHOST=x86_64-alpine-linux-musl

WORKDIR /src

RUN --mount=type=cache,target=/var/cache/apk,sharing=locked <<EOF
set -ex
    apk upgrade --update-cache
    apk add \
        autoconf autoconf-archive automake clang libtool make patch pkgconf tree \
        git lld llvm llvm-libunwind-dev rust cargo
EOF
RUN --mount=type=cache,target=/var/cache/apk,sharing=locked <<EOF
set -ex
    xx-apk add --no-scripts \
        musl-dev zlib-dev compiler-rt llvm-libunwind-dev \
        jemalloc-dev libcap-dev libevent-dev libgcrypt-dev libseccomp-dev openssl-dev xz-dev zstd-dev sqlite-dev
EOF

ARG CC CFLAGS LDFLAGS RUSTFLAGS
ENV CC=$CC CFLAGS=$CFLAGS LDFLAGS=$LDFLAGS RUSTFLAGS=$RUSTFLAGS

RUN <<EOF
set -ex
    xx-clang --setup-target-triple
    xx-cargo --print-target-triple
    xx-info env

    cd /usr/lib/llvm${LLVM}/lib/clang/${LLVM}/lib/$SYSROOT
    ln -s /$SYSROOT/usr/lib/llvm${LLVM}/lib/clang/${LLVM}/lib/$SYSROOT/libclang_rt.builtins-armhf.a libclang_rt.builtins.a
EOF

ADD --keep-git-dir=true "https://gitlab.torproject.org/tpo/core/tor.git?tag=tor-0.4.9.18" tor
RUN <<EOF
set -ex
cd tor
    [[ ! -f configure ]] && ./autogen.sh

    ./configure \
        --host=$SYSROOT --build=$BUILDHOST \
        --prefix=/usr \
        --disable-all-bugs-are-fatal \
        --disable-android \
        --disable-asciidoc \
        --disable-coverage \
        --disable-gcc-hardening \
        --disable-html-manual \
        --disable-libfuzzer \
        --disable-linker-hardening \
        --disable-manpage \
        --disable-module-relay \
        --disable-restart-debugging \
        --disable-systemd \
        --disable-unittests \
        --enable-gpl \
        --disable-libscrypt \
        --enable-lzma \
        --enable-module-pow \
        --enable-pic \
        --enable-seccomp \
        --enable-year2038 \
        --enable-zstd \
        --with-tor-group=tor \
        --with-tor-user=tor \
        --with-malloc=jemalloc

    make -j$(nproc)
    xx-verify src/app/tor
    DESTDIR=/opt make install
    tree /opt/usr
EOF

ADD --keep-git-dir=true "https://gitlab.torproject.org/tpo/core/arti.git?tag=arti-v2.8.0" arti
ENV CARGO_PROFILE_RELEASE_DEBUG=false
ENV CARGO_PROFILE_RELEASE_STRIP=symbols

RUN --mount=type=cache,target=/root/.cargo <<EOF
set -ex
cd arti
    cargo fetch --target $SYSROOT
    xx-cargo build --timings --package arti --release \
        --jobs $(nproc) --locked --target $SYSROOT \
        --features default-runtime,onion-service-service,counter-galois-onion,accel-openssl,accel-sha1-asm
    xx-verify target/$SYSROOT/release/arti
    install -Dm755 target/$SYSROOT/release/arti /opt/usr/bin/arti
EOF

FROM alpine:$ALPINE_VERSION
COPY --from=builder /opt/usr /usr
# COPY --from=builder /src/arti/target/cargo-timings/cargo-timing.html /

RUN --mount=type=cache,target=/var/cache/apk,sharing=locked <<EOF
    apk upgrade --update-cache
    apk add \
        jemalloc \
        libcap \
        libevent \
        libseccomp \
        libssl3 \
        llvm-libunwind \
        netcat-openbsd \
        sqlite-libs \
        su-exec \
        xz-libs \
        zlib \
        zstd-libs

    # apk add ncdu libtree
    apk --purge del apk-tools && rm -rf /etc/apk /usr/share/apk
EOF

COPY --link entrypoint.sh healthcheck.sh /

RUN <<EOF
    rm -rf \
        /etc/modprobe.d \
        /etc/network \
        /home \
        /media \
        /mnt \
        /opt \
        /srv \
        /usr/bin/jeprof \
        /usr/include \
        /usr/local \
        /usr/share/udhcpc \
        /var/spool

    adduser -D -S -h /var/lib/tor tor
    tor  --version
    arti --version
EOF

USER tor
VOLUME /tor-data
ENTRYPOINT ["/entrypoint.sh"]
HEALTHCHECK --interval=24h CMD /healthcheck.sh
STOPSIGNAL SIGINT

LABEL org.opencontainers.image.source="https://github.com/skydrome/docker/tree/master/tor"
LABEL org.opencontainers.image.description="Tor/Arti arm32v7"

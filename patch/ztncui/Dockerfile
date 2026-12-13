FROM busybox:1.37.0-musl@sha256:f6a95d611e0a8780fabdb2aec43e31275b2720dfefa3e41b16835bfc42454478 AS tools
FROM xubiaolin/zerotier-planet-test:1.16.2@sha256:32e2d15671648b40839f5f2ef2d158c97ee096a135c3c2fe906d2bae0acbc675

RUN --mount=type=bind,from=tools,source=/bin/busybox,target=/tmp/busybox \
    --mount=type=bind,source=planet.patch,target=/tmp/planet.patch \
    cd /opt/ztncui/src && /tmp/busybox patch -p1 -i /tmp/planet.patch

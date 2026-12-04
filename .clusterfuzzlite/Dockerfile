# CI-only SDK builder. Root is required by the upstream compiler toolchain;
# it is not a deployment image and must never be published as Watchdog runtime.
FROM mikefarah/yq:4.54.1@sha256:4b3d9475d65571d28cbb19544d3820ec2945e4c8b2f18279394282b8dc3a592e AS yq
FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:496810e9b6b45ac80906a2af3dba161307fb28ad068d4026fd00a827882a4a32

COPY --from=yq /usr/bin/yq /usr/local/bin/yq
COPY service-watchdog.sh VERSION /src/watchdog/
COPY lib/watchdog /src/watchdog/lib/watchdog/
COPY .clusterfuzzlite /src/watchdog/.clusterfuzzlite/
COPY .clusterfuzzlite/build.sh /src/build.sh
WORKDIR /src/watchdog

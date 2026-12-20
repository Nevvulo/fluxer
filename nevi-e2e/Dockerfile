# syntax=docker/dockerfile:1.7
# SPDX-License-Identifier: AGPL-3.0-or-later
#
# Fluxer image for the Nevi bot's end-to-end tests.
#
# It is an upstream release image with this fork's API on top. Only the API
# carries fork patches, so it is the only part rebuilt: the gateway, Rust
# services, fluxerd and the web app come from the release unchanged.
#
# FLUXER_BASE must be the upstream release this branch is synced to. The API
# bundle is built from this tree but runs on the release's node_modules, so the
# release and this branch need the same pnpm-lock.yaml. Bump it on every sync.
#
#   docker build -f nevi-e2e/Dockerfile -t fluxer-e2e:local .

ARG FLUXER_BASE=ghcr.io/fluxerapp/fluxer:2026.1220.24258

FROM node:26.15.1-trixie-slim AS api
RUN npm install -g --no-audit --no-fund pnpm@11.27.0
WORKDIR /src
COPY . .
RUN --mount=type=cache,target=/root/.cache/pnpm-store \
    pnpm install --frozen-lockfile --filter 'fluxer_api...' --store-dir /root/.cache/pnpm-store \
        --config.confirm-modules-purge=false \
    && pnpm --filter fluxer_api run build

FROM ${FLUXER_BASE}
USER root
RUN rm -rf /opt/fluxer/current/api/dist
COPY --from=api /src/fluxer_api/dist /opt/fluxer/current/api/dist
USER 65532:65532

# Features the Nevi e2e runner checks before it uses an image
LABEL nevi.e2e.reactions_limit="5000"
LABEL nevi.e2e.test_mode_worker="1"
LABEL org.opencontainers.image.source="https://github.com/Nevvulo/fluxer"
LABEL org.opencontainers.image.description="Fluxer for Nevi e2e tests: upstream release with the fork's API"

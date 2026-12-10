# Self-signed companion (local development only, profile "self-signed").
#
# Scripts (entrypoint.sh, start.sh, functions.sh, cert.tmpl) are copied unchanged from
# https://github.com/sebastienheyd/docker-self-signed-proxy-companion @ f4c18c0e (2026-11-13).
# The upstream image is still built `FROM nginxproxy/docker-gen:0.9.0` (docker 20.10 / runc 1.1,
# 5 CRITICAL), so we build the same scripts on a current docker-gen and alpine.
# Same CA (certs/nginx-proxy-ca.crt is only created when missing), same cert names, same
# SELF_SIGNED_HOST variable: nothing changes for the projects.
# Go back to the upstream image once it moves to a current docker-gen.
ARG DOCKER_GEN_VERSION=0.18.0
ARG ALPINE_VERSION=3.25

FROM nginxproxy/docker-gen:${DOCKER_GEN_VERSION} AS docker-gen

FROM alpine:${ALPINE_VERSION}

RUN apk upgrade --no-cache \
    && apk add --no-cache bash curl jq openssl

WORKDIR /app
COPY entrypoint.sh start.sh functions.sh cert.tmpl /app/
COPY --from=docker-gen /usr/local/bin/docker-gen /usr/local/bin/

ENV DOCKER_HOST=unix:///var/run/docker.sock
ENV NGINX_PROXY_CONTAINER=proxy
ENV EXPIRATION=3650

ENTRYPOINT [ "/bin/bash", "/app/entrypoint.sh" ]
CMD [ "/bin/bash", "/app/start.sh" ]

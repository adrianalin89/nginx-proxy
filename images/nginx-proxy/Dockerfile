# syntax=docker/dockerfile:1
# nginx-proxy with a patched nginx: the official nginx-proxy image (same template and
# entrypoint) moved onto a newer official nginx image, with current docker-gen / forego.
#
# Why: nginx security releases (1.30.7: CVE-2026-123007 / CVE-2026-123633, 1.30.9:
# CVE-2026-137663, CVE-2026-141128, ...) and the docker-gen / forego of 1.7 are built with an
# old Go (stdlib 1.24, x/crypto 0.35, docker client 27.5: open P2 CVEs in Sentinel).
# Go back to `image: nginxproxy/nginx-proxy:<version>` in docker-compose.yml once we move
# to a current nginx-proxy release (template changes, test first).
#
# Build args: NGINX_PROXY_VERSION (template/entrypoint, default 1.7 as before),
#             NGINX_VERSION (official nginx image tag, Debian),
#             DOCKER_GEN_VERSION / FOREGO_VERSION (binaries only; docker-gen 0.15-0.18 only
#             added template functions, the 1.7 template renders the same).
# Same as upstream: /app (entrypoint, Procfile, nginx.tmpl, dhparam), nginx.conf with the
# toplevel.conf.d include.
ARG NGINX_PROXY_VERSION=1.7
ARG NGINX_VERSION=1.30.9
ARG DOCKER_GEN_VERSION=0.18.0
ARG FOREGO_VERSION=0.18.9

FROM docker.io/nginxproxy/nginx-proxy:${NGINX_PROXY_VERSION} AS upstream
FROM docker.io/nginxproxy/docker-gen:${DOCKER_GEN_VERSION}-debian AS docker-gen
FROM docker.io/nginxproxy/forego:${FOREGO_VERSION}-debian AS forego

FROM docker.io/library/nginx:${NGINX_VERSION}

ARG NGINX_PROXY_VERSION
# acme-companion reads DOCKER_GEN_VERSION (the value itself does not matter, "unknown" as upstream)
ENV NGINX_PROXY_VERSION=${NGINX_PROXY_VERSION} \
    DOCKER_GEN_VERSION=unknown \
    DOCKER_HOST=unix:///tmp/docker.sock

# Debian security updates newer than the nginx image (bin/upgrade rebuilds without cache)
RUN apt-get update && apt-get -y upgrade && rm -rf /var/lib/apt/lists/*

# nginx.conf of nginx-proxy (toplevel.conf.d include, worker_connections 10240,
# worker_rlimit_nofile 20480) + the directories it expects
COPY --from=upstream /etc/nginx/nginx.conf /etc/nginx/network_internal.conf /etc/nginx/
RUN mkdir -p /etc/nginx/toplevel.conf.d /etc/nginx/dhparam /etc/nginx/certs /usr/share/nginx/html/errors

COPY --from=docker-gen /usr/local/bin/docker-gen /usr/local/bin/
COPY --from=forego /usr/local/bin/forego /usr/local/bin/
COPY --from=upstream /app/ /app/
WORKDIR /app/

ENTRYPOINT ["/app/docker-entrypoint.sh"]
CMD ["forego", "start", "-r"]

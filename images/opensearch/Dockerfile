# Version comes from docker-compose.yml (OPENSEARCH_VERSION, override in .env)
ARG OPENSEARCH_VERSION=3.10.1
FROM opensearchproject/opensearch:${OPENSEARCH_VERSION}

# OS security updates (Amazon Linux 2023): the upstream image of a version is not rebuilt,
# its openssl / glibc / krb5 / curl / python stay old. bin/upgrade rebuilds with the latest ones.
USER root
RUN dnf -y upgrade --releasever=latest && dnf clean all && rm -rf /var/cache/dnf
USER opensearch

RUN /usr/share/opensearch/bin/opensearch-plugin install --batch \
  analysis-icu \
  analysis-phonetic

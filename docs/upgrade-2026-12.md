# Upgrade 2026-12: nginx-proxy stack on the other servers (Sumitomo)

Runbook for an agent that brings a server's nginx-proxy stack to the versions of this repository
(commits `39ab41b`, `79a3d1f`, `882adae` and later). Done on **roweb-staging** on 2026-12-10
(`/var/www/utils/nginxProxy`), still **to do on the Sumitomo servers** (`sumitomotool-stg`, then
`sumitomotool-patch`, production `sumitomotool-prod` only with Alin's explicit OK for that
action). Server access: skill `servers` (`~/docker/nginx-proxy` on the Sumitomo servers).

## What changes

| Service | Before (typical) | After | Why |
|---|---|---|---|
| proxy (`images/nginx-proxy`) | nginx 1.30.7, docker-gen / forego of nginx-proxy 1.7 | nginx 1.30.9, docker-gen 0.18.0, forego 0.18.9, Debian upgrade at build | nginx CVE-2026-137663, CVE-2026-141128 (TLSv1.3 keepalive segfault), ...; old Go in the binaries |
| RabbitMQ | 4.1 | **4.4** (4.4.1; never 4.4.0) | 4.1 / 4.2 out of community support; GHSA-9h6g-46wc-m2f5 (High, memory exhaustion) fixed only from 4.3.7 |
| OpenSearch (`images/opensearch`) | 3.9.0 | 3.10.1 + `dnf upgrade` at build | OS packages and Java libraries CVEs |
| Mailpit | v1.31.x | v1.34.1 | CVEs |
| acme-companion | `latest` pulled once | `latest` pulled again by `bin/upgrade`, `/etc/acme.sh` in volume `acme` | P1 brotli / openssh CVEs (KEV) were in a stale image; ACME accounts were lost on every recreate |
| self-signed companion (local only) | upstream image (docker-gen 0.9.0, 5 CRITICAL) | built locally from `images/self-signed-companion` | not used on servers (profile `acme`) |
| phpMyAdmin | `latest` | unchanged (waits for an upstream twig fix) | |

New `bin/upgrade`: pulls the pinned tags, rebuilds the local images without cache, recreates what
changed (`bin/start`). New `conf/cloudflare-realip.conf.sample` (real IP behind Cloudflare).

## 1. Look before touching (read only)

```bash
cd ~/docker/nginx-proxy        # or: docker inspect proxy-nginx-proxy --format '{{index .Config.Labels "com.docker.compose.project.working_dir"}}'
git log --oneline -3; git status --short; git remote -v     # is it this repo? how far behind?
grep -v PASSWORD .env                                        # version overrides (*_VERSION) win over the defaults
docker ps --format '{{.Names}}\t{{.Image}}\t{{.Status}}'
docker exec rabbitmq rabbitmq-diagnostics -q server_version
docker exec opensearch curl -s localhost:9200 | grep number
ls conf/                                                     # realip.conf, sentinel-blocklist.conf, ... are machine specific
```

Stop and report to Alin if:
- the directory is not a clone of this repo, or has local commits / modified tracked files
  (`git status`); the stack on the Sumitomo servers is m2docker-era and may be an older layout;
- `.env` pins versions (`RABBITMQ_VERSION=...`, `OPENSEARCH_VERSION=...`): decide with Alin
  whether to drop the pin;
- the server has no internet access to Docker Hub / GitHub (client network): the images must be
  built elsewhere and loaded (`docker save | docker load`).

### Magento compatibility (per project using the broker)

- Magento version: `bin/magento --version` in each project. Adobe lists RabbitMQ 4.3 for the
  latest patches (2.4.9, 2.4.8-p5, 2.4.7-p10, 2.4.6-p15, 2.4.5-p17) and 4.1 for older patches; 4.4
  is AMQP-compatible with 4.3 and was tested on Mage-OS (omac, mageb2b, probatio). On an older
  Adobe Commerce patch level, report before upgrading.
- RabbitMQ 4.3+ refuses non-durable, non-exclusive queues and the `x-queue-mode` argument. Check the
  live queues of every vhost (must print 0 lines):
  ```bash
  for v in $(docker exec rabbitmq rabbitmqctl -q list_vhosts | tail -n +2); do
    docker exec rabbitmq rabbitmqctl -q list_queues -p "$v" name durable exclusive arguments | tail -n +2 \
      | awk -v v="$v" '$2!="true" || /x-queue-mode/ {print v": "$0}'; done
  ```
  and the code: `grep -rl --include=queue_topology.xml -E 'durable="false"|x-queue-mode' app vendor`
  (only `dev/tests/...` hits are fine).
- Any other broker on the server (ex. `uni-rmq` of UNI) is not part of this stack: don't touch it.

## 2. Backups (into an untracked folder of the stack)

```bash
B=backup-$(date +%Y%m%d)-upgrade; mkdir -p $B
docker exec rabbitmq rabbitmqctl enable_feature_flag all
docker exec rabbitmq rabbitmqctl -q export_definitions - > $B/rabbitmq-defs.json
cp -a .env conf $B/
docker run --rm -v $PWD/certs:/c:ro alpine tar czf - -C /c . > $B/certs.tgz
P=$(docker inspect rabbitmq --format '{{index .Config.Labels "com.docker.compose.project"}}')   # volume prefix
docker run --rm -v ${P}_opensearchdata:/d:ro alpine tar czf - -C /d . > $B/opensearchdata.tgz
docker stop rabbitmq && docker run --rm -v ${P}_rabbitmqdata:/d:ro alpine tar czf - -C /d . > $B/rabbitmqdata.tgz
```

## 3. Code

`git pull` (or, if the server can't reach GitHub, a `git bundle` copied with `scp.sh` and
`git fetch /tmp/np.bundle master && git merge --ff-only FETCH_HEAD`). Fast-forward only.

### Keep the ACME accounts (acme profile only)

Before the first recreate with the new compose file, copy the current acme.sh state into the
new volume, otherwise every `LETSENCRYPT_EMAIL` registers again and Let's Encrypt rate-limits the
IP (10 registrations / 3 h; certificates stay valid, renewals are retried every hour):

```bash
docker volume create ${P}_acme
docker exec proxy-acme-companion tar cf - -C /etc/acme.sh . | docker run --rm -i -v ${P}_acme:/d alpine tar xf - -C /d
```

## 4. RabbitMQ 4.1 → 4.2 → 4.4 (one supported step at a time)

```bash
RABBITMQ_VERSION=4.2 bin/docker-compose up -d rabbitmq
until docker exec rabbitmq rabbitmq-diagnostics -q check_running; do sleep 3; done
docker exec rabbitmq rabbitmqctl enable_feature_flag all      # khepri_db etc., required by 4.3 / 4.4
docker exec rabbitmq rabbitmqctl -q list_feature_flags name state | grep -v enabled   # only the header
```

The step to 4.4 is done by `bin/upgrade` below (default version). 4.4 writes a new classic-queue
format: no downgrade, restore `rabbitmqdata.tgz` instead.

## 5. Everything else

```bash
bin/upgrade                       # pull + build --pull --no-cache + bin/start; the proxy is recreated (seconds of downtime)
docker exec rabbitmq rabbitmqctl enable_feature_flag all
bin/cleanup --force               # old images
```

## 6. Verify

```bash
docker ps --format '{{.Names}}\t{{.Image}}\t{{.Status}}'        # all up / healthy
docker exec proxy-nginx-proxy nginx -v; docker exec proxy-nginx-proxy nginx -t
docker exec rabbitmq rabbitmq-diagnostics -q server_version      # 4.4.1
docker exec rabbitmq rabbitmqctl -q list_connections user vhost  # the projects reconnected
docker exec opensearch curl -s localhost:9200/_cluster/health    # yellow is normal on one node (replica 1)
docker logs --since 15m proxy-acme-companion 2>&1 | grep -E 'rateLimited|no ACME account'   # nothing new
for h in <every site domain>; do curl -s -o /dev/null -w "$h %{http_code}\n" https://$h/; done   # 200 / 401, no 502
```

Per Magento project: `bin/magento indexer:reindex catalogsearch_fulltext`, a storefront search,
and `timeout 15 bin/magento queue:consumers:start product_action_attribute.update` (exit 124 =
ran until the timeout, good; an exception = broker problem).

## Rollback

- RabbitMQ: stop it, restore `rabbitmqdata.tgz` into the volume, `RABBITMQ_VERSION=4.1 bin/docker-compose up -d rabbitmq`.
- OpenSearch: `OPENSEARCH_VERSION=3.9.0 bin/docker-compose up -d --build opensearch` (data of 3.10
  is not readable by 3.9: restore `opensearchdata.tgz`, or reindex the projects).
- Proxy: `git checkout <previous commit> -- images/nginx-proxy docker-compose.yml` and `bin/start`.

## Report

Write what was done (versions before / after, problems) in the Sumitomo Jira ticket Alin gives
and in this file under "Done".

## Done

- 2026-12-10 roweb-staging: RabbitMQ 4.1.4 → 4.2.9 → 4.4.1, OpenSearch 3.10.1, nginx 1.30.9,
  Mailpit 1.34.1, acme-companion re-pulled, `/etc/acme.sh` moved into volume `nginxproxy_acme`
  (the first recreate had already re-registered the accounts: 8 of 18 rate-limited until the next
  hourly retry). All sites answer, 3 Magento vhosts reconnected.

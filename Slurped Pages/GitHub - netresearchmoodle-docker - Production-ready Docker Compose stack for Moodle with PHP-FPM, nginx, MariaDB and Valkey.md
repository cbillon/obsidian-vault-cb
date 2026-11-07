---
link: https://github.com/netresearch/moodle-docker
site: GitHub
excerpt: Production-ready Docker Compose stack for Moodle with PHP-FPM, nginx,
  MariaDB and Valkey - netresearch/moodle-docker
twitter: https://twitter.com/@github
slurped: 2026-10-25T10:34
title: "GitHub - netresearch/moodle-docker: Production-ready Docker Compose
  stack for Moodle with PHP-FPM, nginx, MariaDB and Valkey"
---

[![Docker Build](https://github.com/netresearch/moodle-docker/actions/workflows/docker-build.yml/badge.svg)](https://github.com/netresearch/moodle-docker/actions/workflows/docker-build.yml) [![License: MIT](https://camo.githubusercontent.com/fdf2982b9f5d7489dcf44570e714e3a15fce6253e0cc6b5aa61a075aac2ff71b/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f4c6963656e73652d4d49542d79656c6c6f772e737667)](https://opensource.org/licenses/MIT) [![Moodle](https://camo.githubusercontent.com/1b015bb2f12dba1bfa74a36991787ab0968bc7dc89cf91a8b8ee26fe1f3348ea/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f4d6f6f646c652d352e332d6f72616e67652e737667)](https://moodle.org/) [![PHP](https://camo.githubusercontent.com/8954266cf3bb41de3961bc203636a79d9ab4299cf0d15590042cf148ae556fc6/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f5048502d382e342d626c75652e737667)](https://www.php.net/) [![nginx](https://camo.githubusercontent.com/c0c6742861d023cf7075a392ef5609d4bb04d247b70a970b94fa083e57315c0e/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f6e67696e782d312e33312d677265656e2e737667)](https://nginx.org/) [![MariaDB](https://camo.githubusercontent.com/f423c31b800b77b4e0d55af628d1700b085a2060ea99113915457396add4e377/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f4d6172696144422d31322e3325323068617264656e65642d626c75652e737667)](https://mariadb.org/) [![Valkey](https://camo.githubusercontent.com/61690e21f459e366b6bbf236c6889096548c1bce507dae4f03caf65770132185/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f56616c6b65792d392d7265642e737667)](https://valkey.io/)

Production-ready Docker Compose stack for Moodle 5.3 LMS with PHP 8.4 (PHP-FPM), nginx 1.31, MariaDB 12.3 (Docker Hardened Image), and Valkey 9.

## Key Features

[](https://github.com/netresearch/moodle-docker#key-features)

- **Sources in the Image**: Moodle is fetched at build time and pinned to an upstream commit, not downloaded at container startup
- **Environment-Driven Config**: `config.php` is generated from environment variables
- **Modern Web Stack**: PHP-FPM + nginx architecture (no mod_php)
- **HTTP/2 and HTTP/3 (QUIC)**: Modern protocol support out of the box
- **Brotli Compression**: Better compression than gzip for modern browsers
- **Scheduled Cron**: Ofelia runs Moodle cron in the application container on a one-minute schedule
- **Redis Sessions**: Valkey-backed session storage for scalability

## Architecture

[](https://github.com/netresearch/moodle-docker#architecture)

```
                              ┌─────────────────────────────────────────────────┐
                              │           Moodle 5.3 Docker Stack               │
                              ├─────────────────────────────────────────────────┤
                              │                                                 │
        HTTP/HTTPS/QUIC       │  ┌────────────────────────────────────────┐    │
      ───────────────────────►│  │           nginx 1.31                   │    │
        (80/443)              │  │   HTTP/2 + HTTP/3 + Brotli             │    │
                              │  │   Static files, SSL termination        │    │
                              │  └──────────────────┬─────────────────────┘    │
                              │                     │                           │
                              │                     │ FastCGI (port 9000)       │
                              │                     ▼                           │
                              │  ┌──────────────────────────────────────────┐  │
                              │  │              PHP 8.4 FPM                 │  │
                              │  │   Moodle App (baked into the image)     │  │
                              │  │   OPcache + JIT + Redis extension       │  │
                              │  └──────┬───────────────────────┬──────────┘  │
                              │         │                       │              │
                              │  ┌──────┴──────┐         ┌──────┴──────┐      │
                              │  │ MariaDB 12.3│         │  Valkey 9   │      │
                              │  │  Database   │         │  Sessions   │      │
                              │  │             │         │  + Cache    │      │
                              │  └─────────────┘         └─────────────┘      │
                              │                                                 │
                              │  ┌─────────────┐         ┌─────────────┐      │
                              │  │  Moodle App │◄────────│   Ofelia    │      │
                              │  │  (cron job) │  exec   │  Scheduler  │      │
                              │  └─────────────┘         └─────────────┘      │
                              │                                                 │
                              │  ┌─────────────┐  (optional, dev profile)     │
                              │  │   Mailpit   │  Mail catcher for testing    │
                              │  └─────────────┘                               │
                              └─────────────────────────────────────────────────┘
```

## Components

[](https://github.com/netresearch/moodle-docker#components)

| Component   | Version             | Description                                               |
| ----------- | ------------------- | --------------------------------------------------------- |
| **nginx**   | 1.31                | Web server with HTTP/2, HTTP/3 (QUIC), Brotli compression |
| **PHP-FPM** | 8.4                 | PHP runtime with OPcache JIT, Redis, igbinary, APCu       |
| **MariaDB** | 12.3 (hardened)     | Docker Hardened Image, runs non-root (uid 65532)          |
| **Valkey**  | 9                   | Redis-compatible server for sessions and cache            |
| **Ofelia**  | 1.0.0 (netresearch) | Docker-native cron scheduler for Moodle tasks             |
| **Mailpit** | v1.31.1             | Development mail catcher (optional, `dev` profile)        |

## Prerequisites

[](https://github.com/netresearch/moodle-docker#prerequisites)

- Docker Engine 24.0+
- Access to `dhi.io` for the hardened MariaDB image (`docker login dhi.io`)
- 4GB+ RAM (8GB+ recommended for production)
- 20GB+ disk space

## Quick Start

[](https://github.com/netresearch/moodle-docker#quick-start)

### 1. Clone this Repository

[](https://github.com/netresearch/moodle-docker#1-clone-this-repository)

git clone https://github.com/netresearch/moodle-docker.git
cd moodle-docker

### 2. Configure Environment

[](https://github.com/netresearch/moodle-docker#2-configure-environment)

# Creates .env with three random passwords and a self-signed TLS certificate
make setup

# Review and customize
nano .env

nginx listens on 443 and will not start without `docker/nginx/ssl/cert.pem` and `key.pem`, which is what `make setup` creates (`make certs` on its own does the same). Replace them with real certificates for production, or put the stack behind Traefik, which terminates TLS itself.

To do it by hand instead, copy `.env.example` to `.env` and replace the three `CHANGE_ME_...` placeholders. Generate the values from the alphanumeric alphabet — a `base64` password can contain `/`, which breaks the `sed` that inserts it:

LC_ALL=C tr -dc 'A-Za-z0-9' < /dev/urandom | head -c 32

### 3. Start the Stack

[](https://github.com/netresearch/moodle-docker#3-start-the-stack)

# Start all services
make start          # or: docker compose up -d

# Watch the logs (first start copies the sources into the code volume)
docker compose logs -f moodle

### 4. Create the Moodle Database

[](https://github.com/netresearch/moodle-docker#4-create-the-moodle-database)

The stack brings up an empty database. Create the site once, then sign in as `admin`:

make install ADMIN_PASS='<password>' ADMIN_EMAIL='<address>'

### 5. Access Moodle

[](https://github.com/netresearch/moodle-docker#5-access-moodle)

- **Web UI**: [http://localhost](http://localhost/) (or [https://localhost](https://localhost/) with a self-signed certificate warning)

## Environment Variables

[](https://github.com/netresearch/moodle-docker#environment-variables)

All configuration is done via environment variables in `.env`:

### Moodle Settings

[](https://github.com/netresearch/moodle-docker#moodle-settings)

|Variable|Default|Description|
|---|---|---|
|`MOODLE_VERSION`|`5.3.0`|Moodle version baked into the image; changing it needs a rebuild|
|`MOODLE_URL`|`http://localhost`|Full URL to your Moodle site (no trailing slash)|
|`SSL_PROXY`|`false`|Set to `true` behind an SSL-terminating proxy; sets `$CFG->sslproxy`|
|`REVERSE_PROXY`|`false`|Sets `$CFG->reverseproxy` for advanced load balancing or port forwarding; leave off for a plain TLS terminator|
|`ROUTER_CONFIGURED`|`true`|Sets `$CFG->routerconfigured`; needs a web server that rewrites unknown paths to `r.php`, which the bundled nginx does|
|`MOODLE_AUTO_UPGRADE`|`true`|Run `admin/cli/upgrade.php` on container start so a new image also upgrades the database|
|`MOODLE_DEBUG`|`false`|Enable Moodle debug mode for development|

### Database Settings

[](https://github.com/netresearch/moodle-docker#database-settings)

|Variable|Default|Description|
|---|---|---|
|`DB_TYPE`|`mariadb`|Database type (`mariadb` or `pgsql`). The stack ships MariaDB only; an external PostgreSQL must be 17 or later for Moodle 5.3|
|`DB_HOST`|`database`|Database hostname|
|`DB_NAME`|`moodle`|Database name|
|`DB_USER`|`moodle`|Database user|
|`DB_PASSWORD`|_required_|Database password|
|`DB_ROOT_PASSWORD`|_required_|Database root password|
|`DB_PREFIX`|`mdl_`|Table prefix|

### Cache Settings

[](https://github.com/netresearch/moodle-docker#cache-settings)

|Variable|Default|Description|
|---|---|---|
|`VALKEY_HOST`|`valkey`|Valkey server hostname|
|`VALKEY_PORT`|`6379`|Valkey server port|
|`VALKEY_PASSWORD`|_required_|Valkey authentication password|

### Email Settings

[](https://github.com/netresearch/moodle-docker#email-settings)

|Variable|Default|Description|
|---|---|---|
|`SMTP_HOST`|`mailpit`|SMTP server hostname|
|`SMTP_PORT`|`1025`|SMTP server port|
|`SMTP_NOREPLY`|`noreply@example.com`|No-reply email address|

### Port Configuration

[](https://github.com/netresearch/moodle-docker#port-configuration)

|Variable|Default|Description|
|---|---|---|
|`HTTP_PORT`|`80`|HTTP port to expose|
|`HTTPS_PORT`|`443`|HTTPS port to expose (TCP + UDP for HTTP/3)|

## Upgrading Moodle

[](https://github.com/netresearch/moodle-docker#upgrading-moodle)

To upgrade to a new Moodle version:

### 1. Check Available Versions

[](https://github.com/netresearch/moodle-docker#1-check-available-versions)

Visit [https://download.moodle.org/releases/latest/](https://download.moodle.org/releases/latest/) to see available versions. The image is built from the matching Git tag at [https://github.com/moodle/moodle/tags](https://github.com/moodle/moodle/tags).

### 2. Update Version and Commit Pin

[](https://github.com/netresearch/moodle-docker#2-update-version-and-commit-pin)

The build pins the upstream commit, so a version bump needs both values. Resolve the tag and cross-check it against Moodle's own release metadata:

Replace `<version>` below with the release you are moving to, for example `5.3.1` once it is published:

# Commit the tag points at
git ls-remote https://github.com/moodle/moodle.git "refs/tags/v<version>^{}"

# Cross-check against Moodle's own release metadata: githash must match the
# first characters of the commit above. `version` and `branch` describe the
# release you are coming FROM - the API answers with what is newer than that.
# The metadata names a first release without ".0" ("5.4", not "5.4.0"), and
# norelease_index_info carries the weekly build, not the release.
curl -s "https://download.moodle.org/api/1.3/updates.php?version=2026100500&branch=5.3&format=json" \
  | jq -r '.updates.core[].release_index_info | select(.version == "<version>") | .githash'

# Edit .env and change MOODLE_VERSION
nano .env
# Change: MOODLE_VERSION=<version>

Then update `ARG MOODLE_COMMIT` in `docker/moodle/Dockerfile` to the resolved commit. A mismatch fails the build rather than producing an image whose contents nobody verified.

### 3. Rebuild and Restart the Stack

[](https://github.com/netresearch/moodle-docker#3-rebuild-and-restart-the-stack)

The sources ship inside the image, so the new version needs a rebuild — changing `MOODLE_VERSION` alone makes the container refuse to start rather than serve a version that is not there.

# Enable maintenance mode first
docker compose exec moodle php /var/www/html/admin/cli/maintenance.php --enable

# Backup database (recommended)
docker compose exec database mysqldump -uroot -p"$DB_ROOT_PASSWORD" moodle | gzip > backup-$(date +%Y%m%d).sql.gz

# Rebuild the image with the new version, then restart
docker compose build moodle
docker compose up -d moodle

# Watch the upgrade - the entrypoint runs the database upgrade itself
docker compose logs -f moodle

# Disable maintenance mode
docker compose exec moodle php /var/www/html/admin/cli/maintenance.php --disable

The entrypoint:

- refuses to start when `MOODLE_VERSION` and the version in the image disagree
- replaces the code in the code volume with the sources from the image, so files the new version deleted do not stay behind
- carries over add-on plugins from the previous code; anything else you changed in the code volume outside a plugin directory is not kept. This needs previous code from Moodle 5.1 or later, and no directory mounted below `/var/www/html`; otherwise the container stops with an error before it changes anything
- regenerates `config.php`
- runs `admin/cli/upgrade.php` unless `MOODLE_AUTO_UPGRADE=false`

## Development

[](https://github.com/netresearch/moodle-docker#development)

### Using Mailpit (Mail Catcher)

[](https://github.com/netresearch/moodle-docker#using-mailpit-mail-catcher)

For development, you can enable the Mailpit mail catcher to intercept all outgoing emails:

# Start with the dev profile
docker compose --profile dev up -d

# Access Mailpit web UI at http://localhost/mailpit/

All emails sent by Moodle will appear in Mailpit instead of being delivered.

### Building Images Locally

[](https://github.com/netresearch/moodle-docker#building-images-locally)

If you want to customize the Docker images:

# Build all images
docker compose build

# Build a specific image
docker compose build moodle
docker compose build nginx

# Force rebuild without cache
docker compose build --no-cache

### Accessing Containers

[](https://github.com/netresearch/moodle-docker#accessing-containers)

# Shell into Moodle container
docker compose exec moodle sh

# Shell into nginx container
docker compose exec nginx sh

# Run Moodle CLI commands
docker compose exec moodle php /var/www/html/admin/cli/cron.php
docker compose exec moodle php /var/www/html/admin/cli/purge_caches.php

# Access database
docker compose exec database mariadb -uroot -p

## Traefik Integration

[](https://github.com/netresearch/moodle-docker#traefik-integration)

For production deployments with Traefik reverse proxy:

# Configure in .env
MOODLE_URL=https://moodle.example.com
SSL_PROXY=true

# Start with Traefik overlay
docker compose -f compose.yml -f compose.traefik.yml up -d

See `compose.traefik.yml` for Traefik labels configuration.

`SSL_PROXY` and `REVERSE_PROXY` are different switches and a TLS terminator needs only the first. `$CFG->reverseproxy` makes Moodle compare every request against `wwwroot` and abort with `reverseproxyabused` when they differ, which is what Traefik in front of the same host produces. Turn `REVERSE_PROXY=true` on only for the advanced load balancing and port forwarding cases Moodle's `config-dist.php` describes.

The Traefik overlay drops the published host ports (`ports: !reset []`), so nginx is then reachable through Traefik alone. That matters because nginx trusts `X-Forwarded-Proto` to decide the scheme it reports to PHP: behind Traefik the header is set by Traefik on every request, while the base stack publishes port 80 and anyone reaching it directly can declare any scheme. Do not publish those ports on a host that also sits behind a proxy.

## Upgrades

[](https://github.com/netresearch/moodle-docker#upgrades)

The Moodle sources are baked into the image, so an upgrade is a new image: change `MOODLE_VERSION`, rebuild, and start the stack again. The entrypoint then copies the new sources into the code volume and runs `admin/cli/upgrade.php` itself, so the site comes back upgraded instead of serving the "Upgrade Moodle database now" page until someone clicks through the admin UI.

That call is idempotent — it exits without doing anything when the database already matches the code — so it runs on every start and only acts when the code moved ahead. A failed upgrade aborts the entrypoint rather than serving a half-upgraded site; with the stack's `restart: unless-stopped` that shows up as a restart loop with the reason in `docker compose logs moodle`. Set `MOODLE_AUTO_UPGRADE=false` to take the step into your own hands.

An empty database is left alone: `upgrade.php` cannot install a site. Create it once with `docker compose exec moodle php /var/www/html/admin/cli/install_database.php --agree-license --adminpass=... --adminemail=...`.

## Moodle Router

[](https://github.com/netresearch/moodle-docker#moodle-router)

Moodle serves routed paths such as `/api/rest/v2/openapi.json` through `r.php`. The bundled nginx sends anything that is not a real file there (`try_files $uri $uri/ /r.php$is_args$args`), and `ROUTER_CONFIGURED=true` tells Moodle it may emit those paths without the `/r.php` prefix. Site administration -> Server -> Environment then reports the router as configured.

The rewrite and the flag are one setting in two places and only work together. With the flag off, the router sets its own base path to `/r.php` and an unprefixed request no longer matches, so the rewrite alone answers 404. With the flag on but no rewrite, Moodle emits links that never reach the router. Set `ROUTER_CONFIGURED=false` only when you front the Moodle image with your own web server and have not added the rewrite.

## File Structure

[](https://github.com/netresearch/moodle-docker#file-structure)

```
moodle-docker/
├── docker/
│   ├── moodle/
│   │   ├── Dockerfile          # PHP 8.4 FPM image
│   │   └── entrypoint.sh       # Moodle download & config generation
│   ├── nginx/
│   │   ├── Dockerfile          # nginx with Brotli modules
│   │   ├── nginx.conf          # nginx configuration
│   │   └── ssl/                # SSL certificates (mount your own for prod)
│   └── mariadb/
│       └── custom.cnf          # MariaDB optimization settings
├── compose.yml                 # Main Docker Compose configuration
├── compose.traefik.yml         # Traefik overlay for production
├── .env.example                # Environment template
├── Makefile                    # Convenience commands
└── README.md                   # This file
```

## Volumes

[](https://github.com/netresearch/moodle-docker#volumes)

|Volume|Purpose|
|---|---|
|`moodle_code`|Moodle PHP source code (copied from the image on first start)|
|`moodledata`|User files, cache, temp files|
|`db_data`|MariaDB database files|
|`valkey_data`|Valkey persistence (AOF)|

## Networks

[](https://github.com/netresearch/moodle-docker#networks)

|Network|Purpose|
|---|---|
|`frontend`|External access (nginx)|
|`backend`|Internal services (isolated, no external access)|

## Troubleshooting

[](https://github.com/netresearch/moodle-docker#troubleshooting)

### Moodle Sources Missing or Version Mismatch

[](https://github.com/netresearch/moodle-docker#moodle-sources-missing-or-version-mismatch)

The sources are baked into the image, so a failed fetch shows up as a build failure, not as a container that never becomes healthy.

On a version mismatch the container exits during startup, so these use a one-off container rather than `exec`, which would need a running one.

# Check container logs
docker compose logs moodle

# Which version does the image carry?
docker compose run --rm --no-deps --entrypoint cat moodle /opt/moodle-dist/.moodle-version

# Which version is installed in the code volume?
docker compose run --rm --no-deps --entrypoint cat moodle /var/www/html/.moodle-version

# On a mismatch, set MOODLE_VERSION in .env, then rebuild and restart.
# Compose passes that value as the build argument, so do not pass it again
# here - a divergence between the two is what caused the mismatch.
docker compose build moodle
docker compose up -d moodle

### PHP-FPM Health Check Fails

[](https://github.com/netresearch/moodle-docker#php-fpm-health-check-fails)

# Check PHP-FPM status
docker compose exec moodle php-fpm-healthcheck

# Check PHP-FPM logs
docker compose logs moodle

# Verify PHP-FPM is running
docker compose exec moodle ps aux | grep php-fpm

### Database Connection Issues

[](https://github.com/netresearch/moodle-docker#database-connection-issues)

# Test database connectivity
docker compose exec moodle php -r "new PDO('mysql:host=database;dbname=moodle', 'moodle', getenv('DB_PASSWORD'));"

# Check database logs
docker compose logs database

### Permission Errors

[](https://github.com/netresearch/moodle-docker#permission-errors)

# Fix moodledata permissions
docker compose exec moodle chown -R www-data:www-data /var/moodledata
docker compose exec moodle chmod -R 0775 /var/moodledata

### Cron Not Running

[](https://github.com/netresearch/moodle-docker#cron-not-running)

# Check Ofelia logs - it is the scheduler and runs cron inside the moodle container
docker compose logs ofelia

# Run cron manually
docker compose exec -u www-data moodle php /var/www/html/admin/cli/cron.php

## Security Notes

[](https://github.com/netresearch/moodle-docker#security-notes)

1. **Change all default passwords** in `.env` before deployment
2. Never commit `.env` to version control
3. Use strong passwords (24+ characters recommended)
4. For production, mount real SSL certificates instead of self-signed
5. Set `SSL_PROXY=true` when behind Traefik or other SSL-terminating proxy, and keep `REVERSE_PROXY=false` unless you really run the advanced setup it is meant for
6. The backend network is isolated (`internal: true`) - only nginx has external access
7. Keep images updated: `docker compose pull && docker compose up -d`

## Performance Tuning

[](https://github.com/netresearch/moodle-docker#performance-tuning)

### PHP-FPM

[](https://github.com/netresearch/moodle-docker#php-fpm)

Adjust in `docker/moodle/Dockerfile`:

; Increase for high-traffic sites
pm.max_children = 100
pm.start_servers = 10
pm.min_spare_servers = 10
pm.max_spare_servers = 50

### MariaDB

[](https://github.com/netresearch/moodle-docker#mariadb)

Adjust in `docker/mariadb/custom.cnf`:

; Set to 50-70% of available RAM
innodb_buffer_pool_size = 2G

; Increase for SSD storage
innodb_io_capacity = 2000

### Valkey

[](https://github.com/netresearch/moodle-docker#valkey)

Adjust memory via compose.yml or command line:

# In compose.yml, change:
--maxmemory 1gb

### nginx

[](https://github.com/netresearch/moodle-docker#nginx)

Adjust in `docker/nginx/nginx.conf`:

# Increase for high concurrency
worker_connections 4096;

## Support & Documentation

[](https://github.com/netresearch/moodle-docker#support--documentation)

- **Moodle Documentation**: [https://docs.moodle.org/502/en/](https://docs.moodle.org/502/en/)
- **Moodle Forums**: [https://moodle.org/forums/](https://moodle.org/forums/)
- **Docker Documentation**: [https://docs.docker.com/](https://docs.docker.com/)
- **Valkey Documentation**: [https://valkey.io/docs/](https://valkey.io/docs/)

## License

[](https://github.com/netresearch/moodle-docker#license)

This Docker stack configuration is provided under the MIT License. Moodle is licensed under GPL v3.
# Laravel API Template
The skeleton for API application with Laravel

# Setup

## Prerequisites

- [Docker](https://docs.docker.com/desktop/)
- [Docker Compose](https://docs.docker.com/compose/)

## PHP security updates

Docker and all CI workflows use PHP 8.5.13, the latest PHP 8.5 security
release as of November 19, 2026. CI reads `.php-version`; the Docker build
checks that its runtime matches that file. When updating PHP, update
`.php-version` and the FrankenPHP image tag in
`.docker/php/Dockerfile` together. Rebuild with `docker compose build --pull`
and run the project quality checks before merging. Use
`docker compose build --pull --no-cache` to refresh Alpine security packages
even when the upstream image tag has not changed.

CI also audits locked Composer dependencies, including development packages.
Docker uses version tags rather than SHA digests and applies available Alpine
security updates during each uncached build.

PostgreSQL uses 19.0 in both Compose and CI.
Both build `.docker/postgres/Dockerfile` to apply available Alpine security
patches. Dependabot monitors both Dockerfiles for version updates.
Connections use `scram-sha-256` authentication, because PostgreSQL 19
warns on every MD5 login.

### Upgrading a local PostgreSQL 17 volume

The PostgreSQL 18+ images store data in `/var/lib/postgresql/<major>/docker`.
The Compose volume is mounted at `/var/lib/postgresql`. A PostgreSQL 19
container refuses to start on an existing 17 volume. To use 19 locally,
either recreate the volume (this deletes local data):

```bash
docker compose down -v && docker compose up --build
```

or dump the data first. Run `pg_dumpall` on the 17 stack, recreate the volume,
then restore the dump into the 19 container.

### Container audit limits (December 16, 2026)

Trivy reports no Alpine package vulnerabilities after these updates.
It still flags three advisories in FrankenPHP's embedded `go-jose/v3`
(CVE-2026-116585, CVE-2026-116586, CVE-2026-116587), with no fixed v3
version reported. It also flags two advisories in its embedded
`golang.org/x/net` v0.63.0 (CVE-2026-97044, CVE-2026-97047), fixed in
v0.64.0. FrankenPHP 1.14.1, the latest release, has not picked up that fix.
A `govulncheck` binary scan of FrankenPHP 1.14.1 reports these six
vulnerabilities as reachable (GO-2026-6810 to GO-2026-6813, GO-2026-7051,
GO-2026-7052). These remain upstream follow-ups, and the container scan
is not completely clean.

Trivy also flags Go module/compiler advisories in PostgreSQL's `gosu` helper.
The identical upstream gosu 1.20 binary reports zero affected symbols with
`govulncheck`. Its [upstream security policy](https://github.com/tianon/gosu/blob/master/SECURITY.md)
explains why unused vulnerable Go interfaces do not warrant rebuilding gosu.

## Running the application

To run the application, follow the steps below:

1. Copy the `compose.override.yml.example` file to `compose.override.yml`. Modify the file as needed.
2. Build and start up the containers in the stack using this command
    ```bash
    docker-compose up --build
    ```
3. Run the Laravel migrations
    ```bash
    docker-compose exec app php artisan migrate
    ```

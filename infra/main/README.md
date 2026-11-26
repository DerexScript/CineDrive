# CineDrive production deployment

These files define the CineDrive fork's main-to-production flow. The VPS has a
running CineDrive deployment; this directory is its versioned infrastructure
copy. Keep VPS-specific secrets and the real server IP out of this checkout.

## What runs on a push to main

- Pull requests run the full CI suite, including the browser matrix, and the
  container security scan. CI can also be started manually. These checks do not
  publish production images or connect to the VPS.
- Each push to `main` runs the separate `Deploy production` workflow. Its first
  job reads the production environment variable `DEPLOY_ENABLED`.
- When the value is exactly `true`, the workflow builds and publishes the
  server and web images as immutable production-SHA40 tags, then sends that
  commit SHA through the restricted SSH command. The VPS deploy script updates
  the Compose services and checks the local app and Nginx HTTPS origin; it
  restores the previous images if a later deployment fails.
- With `DEPLOY_ENABLED=false`, only the small switch job runs; no image build,
  publish, or VPS connection occurs.
- Deployment does not wait for CI, CodeQL, the browser matrix, or container
  scanning. CodeQL and Container Security remain on pull requests and their
  scheduled scans, independent of pushes to `main`.
- The inherited Release workflow is separate and does not participate in the
  `main` deployment. Its tag-based publishing flow is not configured for this
  VPS and should not be used for this deployment.

GitHub Actions has been enabled for this fork. Workflow files cannot change
that repository setting.

## Domain, Cloudflare DNS and HTTPS

The versioned Nginx file and deploy script use `cine.example.com` as a public
placeholder. Replace it with the real hostname only in the VPS copies; do not
put the real domain or VPS address in this repository. Nginx will listen on
ports 80 and 443 while the Compose web service stays bound to
`127.0.0.1:18082`.

The HTTP vhost includes `/etc/nginx/snippets/cloudflare-realip.conf`. That
snippet is already installed on the VPS and is intentionally not part of this
repository. It must trust Cloudflare's published address ranges and use
`CF-Connecting-IP` as configured on the server. The include restores the
visitor IP in Nginx; it does not change Cloudflare's policy for serving video
through its proxy. Cloudflare's current Free, Pro, and Business plans restrict
delivering video bits through its CDN without an eligible paid service. This
applies whether media comes from Google Drive or the VPS disk. Review
[Cloudflare's video delivery policy](https://developers.cloudflare.com/fundamentals/reference/policies-compliances/delivering-videos-with-cloudflare/)
for the plan and traffic path you intend to use.

Create a proxied DNS record for the application hostname and make sure it
resolves through Cloudflare to the VPS. Ensure any AAAA record resolves to
working VPS IPv6 with matching Nginx listeners and firewall rules; otherwise
remove it. Open inbound TCP 80 and 443 in the VPS/provider firewall, keeping
the SSH rule. Port 80 is needed for HTTP-01 validation and certificate
renewals. After the domain works on HTTPS, remove the old public 52794 firewall
rule if it is no longer needed.

### Install the HTTP vhost and issue the certificate

For an initial setup or recovery, back up the active Nginx site first. Copy the
local HTTP template to `/etc/nginx/sites-available/cine.example.com`, replacing
the example hostname in both the destination path and file with the real
application hostname. Keep the Cloudflare include in the server block.

Enable the site if it is not already enabled, validate it, then reload Nginx:

    if [ ! -e /etc/nginx/sites-enabled/cine.example.com ]; then ln -s /etc/nginx/sites-available/cine.example.com /etc/nginx/sites-enabled/cine.example.com; fi
    nginx -t && systemctl reload nginx

Install Debian's Nginx Certbot plugin and let it obtain the certificate and
install the HTTPS configuration. Replace the example hostname in this command
with the real application hostname:

    apt update
    apt install certbot python3-certbot-nginx
    certbot --nginx --redirect -d cine.example.com

Certbot prompts for an email and agreement. The Nginx plugin obtains the
certificate and modifies the active Nginx configuration to serve HTTPS and
redirect HTTP. No separate ACME bootstrap site or `certbot certonly` step is
needed. Back up the Nginx config first; Certbot edits it in place. Once issued,
set Cloudflare's SSL/TLS encryption mode to **Full (strict)**. Keep port 80
available for HTTP-01 renewals. Confirm the renewal timer and test it:

    systemctl enable --now certbot.timer
    systemctl list-timers certbot.timer
    certbot renew --dry-run

Certbot's changes live in the VPS copy. Do not overwrite that copy with the
HTTP-only repository template afterward unless you intend to run Certbot and
restore HTTPS configuration again.

### Update the deploy script and production environment

The deploy script also contains the `cine.example.com` placeholder. Replace it
with the real application hostname in the VPS copy at
`/usr/local/sbin/deploy-cinedrive-production`, then preserve its ownership and
mode (`root:root`, `0750`). Its origin HTTPS health check validates the
certificate and SNI locally, so it must use the real hostname and a valid
certificate. The versioned copy remains generic.

### Update the production environment

In the existing VPS `.env`, change only the public URL, cookie, and CORS values.
Keep the database and existing secrets unchanged. The application currently
requires the Google OAuth environment variables to be present at startup even
when you do not use the Drive integration, so leave their existing values as
they are; no Google Console callback change is needed for this migration:

    SESSION_COOKIE_SECURE=true
    APP_URL=https://cine.example.com
    API_URL=https://cine.example.com/api
    PUBLIC_URL=https://cine.example.com
    CORS_ORIGIN=https://cine.example.com

Recreate only the server service to load the changed environment:

    cd /opt/apps/cinedrive-production
    docker compose --env-file .env -f compose.yaml up -d --no-deps --force-recreate server

Then verify `/health`, `/api/ready`, login, and playback of media stored on the
VPS through `https://cine.example.com` after configuring its local media folder
(replace the example hostname with the real one).
No database migration is needed. Keep the existing `app.db` and
`TOKEN_ENCRYPTION_KEY`; the hostname change may require signing in to CineDrive
again in the browser.

### Make a VPS media folder visible to CineDrive

The production Compose file bind-mounts the host directory in
`CINEDRIVE_MEDIA_PATH` at `/media` in the `server` container. Set that variable
in the VPS-only `.env` to the absolute media path on that server; keep the real
path out of this public example. The configured directory must already exist:
Compose will not create it if it is missing.

In CineDrive, use `/media` as the local library path to scan its contents
recursively, or use a subdirectory such as `/media/Movies` or `/media/Series`
for separate libraries. The container needs read and traverse access. This
mount is writable so CineDrive can save generated `.lrc` lyric sidecars next
to local music files. The `node` user also needs write permission for that
feature. Since the server can write anywhere under a writable mount, use a
dedicated media directory. To protect originals, set `read_only: true` on this
mount; local `.lrc` sidecar saving will then be unavailable.

After setting the variable in the VPS `.env` and copying the updated Compose
file, validate and recreate the server service. Do not change or recreate the
existing `app_data` volume; it continues to hold the SQLite database.

## Confirm the VPS before setup

On 2026-11-10, the VPS was confirmed as Debian 13 (Trixie), architecture
`amd64`, with Docker Compose v5.3.1. The image workflow's `linux/amd64`
platform matches. Docker is already running. Nginx 1.26.3-3+deb13u10 was
installed from `trixie-security` on 2026-11-10. It initially served the app on
legacy port 52794; the later domain setup moved public access to ports 80 and
443. The
`deploy` account exists (uid 1003); its `.ssh` directory and `authorized_keys`
have modes 700 and 600. The dedicated Ed25519 key is in `authorized_keys` with
the forced deployment-gate command. The deploy scripts and sudoers entry are
installed and syntax-checked; the restricted SSH key was tested from Windows
and returned `cinedrive production SSH authentication OK`.
Ports 18080 and 18081 are occupied, so the app's loopback web port is 18082.
Recheck before changing the server:

On 2026-11-10, both shell scripts passed `bash -n`, the sudoers file passed
`visudo -cf`, and the production Compose file passed `docker compose config
--quiet` on the VPS. At that time Nginx served the app on legacy port 52794 and
`nginx -t` succeeded with the IP-based virtual host. The default site is
disabled. Since then, the domain vhost passed `nginx -t`, the Certbot timer was
scheduled, and `certbot renew --dry-run` succeeded for the application
hostname.

The local SQLite backup `cinedrive-20261110T193532Z.db` passed the backup
integrity check. It was transferred to `/root/app.db.backup` and imported into
the new `cinedrive_app_data` volume. The source and imported database hashes
matched; the database is owned by `node:node` with mode 0640. The app data
volume is live; retain the backups and do not recreate or reseed the volume.

The Compose file treats `cinedrive_app_data` as external because it was created
and seeded before the first deployment; Compose will use it without managing
its lifecycle.

You reported copying the updated `infra/main/compose.yaml` to the VPS. When
recovering or replacing that file, validate it there and confirm the existing
database volume remains external:

    cd /opt/apps/cinedrive-production
    docker compose --env-file .env -f compose.yaml config --quiet
    docker volume inspect cinedrive_app_data

    uname -m
    dpkg --print-architecture
    sudo ss -lntp
    sudo docker --version
    sudo docker compose version
    sudo nginx -v

The architecture check returned `amd64`, so no image-platform change is
needed. Public web access now uses ports 80 and 443; 52794 was the legacy port.
The SSH port is separate from all web ports.

## Install Nginx and Docker

Debian's Trixie package repository currently provides the maintained Nginx
package. Install from Debian's repository so apt receives security updates:

    sudo apt update
    sudo apt install --no-install-recommends nginx
    nginx -v
    sudo systemctl disable --now nginx

Keep Nginx stopped until the CineDrive site configuration is installed. This
avoids leaving Debian's default site active on port 80 during setup.

Docker Compose v5.3.1 is already installed on this VPS, so skip the Docker
installation below. These commands are only for a fresh/restored server where
Docker Engine or Compose is absent. They use Docker's signed Debian apt
repository:

    sudo apt update
    sudo apt install ca-certificates curl
    sudo install -m 0755 -d /etc/apt/keyrings
    sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
    sudo chmod a+r /etc/apt/keyrings/docker.asc

Create /etc/apt/sources.list.d/docker.sources using the detected Debian
architecture, then install the current stable packages:

    ARCH="$(dpkg --print-architecture)"
    printf 'Types: deb\nURIs: https://download.docker.com/linux/debian\nSuites: trixie\nComponents: stable\nArchitectures: %s\nSigned-By: /etc/apt/keyrings/docker.asc\n' "$ARCH" | sudo tee /etc/apt/sources.list.d/docker.sources >/dev/null
    sudo apt update
    sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
    sudo systemctl enable --now docker
    sudo docker run --rm hello-world
    sudo docker compose version

Do not add the deploy account to the docker group; that group grants root-level
control. Debian's Nginx package is maintained in the Debian security repository.

## Copy the proposed files to the VPS

For initial setup or recovery, transfer each local file through the
file-transfer client into its destination on the VPS. Use an administrator
session with access to the system directories. If a destination directory is
missing, create it in that client. Do not upload the local README. Keep
`<SERVER_IP>` only in SSH configuration; the website uses the public hostname.

| Local file | VPS destination |
| --- | --- |
| `infra/main/cinedrive-production-deploy` | `/etc/sudoers.d/cinedrive-production-deploy` |
| `infra/main/scripts/deploy-cinedrive-production` | `/usr/local/sbin/deploy-cinedrive-production` |
| `infra/main/scripts/cinedrive-production-deploy-gate` | `/usr/local/sbin/cinedrive-production-deploy-gate` |
| `infra/main/nginx/cinedrive` | `/etc/nginx/sites-available/cine.example.com` |
| `infra/main/compose.yaml` | `/opt/apps/cinedrive-production/compose.yaml` |
| `infra/main/.env.example` | Use only as a template when no production `.env` exists |

Do not overwrite an existing `.env`. If it already exists, stop and preserve
its values. The local `.env.example` is only a template; its placeholders must
be replaced on the VPS. After the files and destination directory are present,
run these ownership and permission corrections as root:

    chown root:root /etc/sudoers.d/cinedrive-production-deploy /usr/local/sbin/deploy-cinedrive-production /usr/local/sbin/cinedrive-production-deploy-gate /etc/nginx/sites-available/cine.example.com /opt/apps/cinedrive-production /opt/apps/cinedrive-production/compose.yaml /opt/apps/cinedrive-production/.env
    chmod 0440 /etc/sudoers.d/cinedrive-production-deploy
    chmod 0750 /usr/local/sbin/deploy-cinedrive-production
    chmod 0755 /usr/local/sbin/cinedrive-production-deploy-gate
    chmod 0644 /etc/nginx/sites-available/cine.example.com /opt/apps/cinedrive-production/compose.yaml
    chmod 0700 /opt/apps/cinedrive-production
    chmod 0600 /opt/apps/cinedrive-production/.env

The SSH port is separate from web ports 80 and 443. The local deployment key
has already been generated and its public key added to `deploy`'s
`authorized_keys`; do not copy the private key to the VPS.

The VPS `.env`, deploy script, and active Nginx vhost have been updated for
HTTPS. Keep the real hostname and secrets on the VPS; the versioned examples
use `cine.example.com`. Preserve the existing `.env` and app database. The
root-only GHCR login succeeded; its Docker auth config is stored under
`/opt/apps/cinedrive-production/docker-auth`. Keep `<SERVER_IP>` only in SSH
configuration.

## Prepare the application directory and database

The `deploy` account, its SSH directory, and its restricted public key are
already prepared on this VPS. Do not repeat account/key setup or replace
`authorized_keys`. The forced-command gate must be present before testing this
key.

On the VPS, verify the host-key fingerprint locally and format the matching
known_hosts line for GitHub. Use the SSH port confirmed on this server:

    sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
    read -r -p "Verified SSH port: " SSH_PORT
    sudo awk -v host='<SERVER_IP>' -v port="$SSH_PORT" '{ if (port == 22) print host, $1, $2; else print "[" host "]:" port, $1, $2 }' /etc/ssh/ssh_host_ed25519_key.pub

Compare the fingerprint through a trusted channel before saving that line as
VPS_SSH_KNOWN_HOSTS. The SSH port must be reachable from GitHub-hosted runners;
it is separate from web ports 80 and 443.

The Compose file and `.env` are copied directly to their final paths per the
previous section. If `.env` already exists, preserve it. Fill its required
values on the VPS; do not commit or send it. Keep the same `SESSION_SECRET` and
`TOKEN_ENCRYPTION_KEY` as the existing deployment. The Google OAuth variables
are still required by the current application environment schema even if the
Drive integration is unused, so retain their current values without changing
Google Console settings. `TOKEN_ENCRYPTION_KEY` must remain stable for any
encrypted tokens already stored in `app.db`.

Back up the local SQLite database with the project's `pnpm db:backup` command
before transferring it through SFTP. On this VPS, the backup was copied to
`/root/app.db.backup`; verify its ownership and mode are `root:root` and 0600.
For a first-time import into an empty named volume, use this guarded copy. It
stops if the volume already contains files and verifies the import byte for
byte. The helper container is removed on exit; the named volume remains:

    docker volume create cinedrive_app_data
    docker run --rm --user 0:0 \
      --mount type=volume,source=cinedrive_app_data,target=/data,volume-nocopy \
      --mount type=bind,source=/root/app.db.backup,target=/tmp/app.db.backup,readonly \
      node:22-alpine@sha256:c610fcdfb1d5b4740dd70c284ed3cb16bb857e0f7166196e36a5501df7a3aa32 \
      sh -eu -c '
        test -z "$(ls -A /data)"
        cp /tmp/app.db.backup /data/app.db
        chown node:node /data /data/app.db
        chmod 0755 /data
        chmod 0640 /data/app.db
        cmp -s /tmp/app.db.backup /data/app.db
        stat -c "%U:%G %a %s %n" /data /data/app.db
        sha256sum /tmp/app.db.backup /data/app.db
      '

The database import is already complete on this VPS; do not rerun the command
there. The server image applies pending Prisma migrations at startup. Rolling
back an image does not reverse a database migration, so keep the local and VPS
backups and create a fresh backup before deploying any schema migration.

## GHCR and Nginx status

The GHCR login is complete; do not repeat it during normal deployments. For a
fresh or restored VPS, use a separate read-only token with `packages:read`, not
the GitHub Actions token:

    sudo install -d -m 700 -o root -g root /opt/apps/cinedrive-production/docker-auth
    read -r -s -p "GHCR read token: " GHCR_TOKEN
    printf '%s' "$GHCR_TOKEN" | sudo docker --config /opt/apps/cinedrive-production/docker-auth login ghcr.io --username <github-user> --password-stdin
    unset GHCR_TOKEN
    sudo chown root:root /opt/apps/cinedrive-production/docker-auth/config.json
    sudo chmod 600 /opt/apps/cinedrive-production/docker-auth/config.json

Nginx is enabled and serves the application through HTTP/HTTPS on ports 80 and
443. You confirmed `nginx -t` succeeds and Certbot's renewal dry-run passes.
The active vhost is Certbot-managed; do not overwrite it with the repository's
HTTP-only template after certificate setup. The deploy script checks the local
app endpoint and the local HTTPS origin, without routing through Cloudflare.
The Compose web port remains bound only to `127.0.0.1:18082`; the server itself
has no host-published port.

## Install the restricted deploy command

The deploy scripts and sudoers file are copied to their final paths per the
file-transfer table. Validate them after the permission corrections:
    sudo bash -n /usr/local/sbin/deploy-cinedrive-production
    sudo bash -n /usr/local/sbin/cinedrive-production-deploy-gate
    sudo visudo -cf /etc/sudoers.d/cinedrive-production-deploy

The deploy account can invoke only the exact deploy script, and the SSH key
accepts only ping or deploy followed by a 40-character lowercase commit SHA.
Verify the VPS host-key fingerprint through a trusted channel before saving
the matching known_hosts entry in GitHub.

## GitHub environment setup

GitHub Actions is enabled and the `production` environment is configured. Its
`DEPLOY_ENABLED` variable must be exactly `true` to deploy or `false` to skip
image publication and VPS access. The environment also contains these secrets:

- VPS_SSH_DEPLOY_KEY: the dedicated private key; never commit it.
- VPS_SSH_KNOWN_HOSTS: the host key checked against the VPS fingerprint.
- VPS_SSH_HOST: <SERVER_IP>.
- VPS_SSH_PORT: the SSH port, confirmed on the VPS; it is separate from web ports 80 and 443.
- VPS_SSH_USER: deploy.

The workflow reads `DEPLOY_ENABLED` in a lightweight production environment
gate; an unset or invalid value fails closed. With `false`, pushes to `main`
only read the switch and do not build images or contact the VPS. With `true`, the
next push builds and publishes both images, then deploys that exact commit. The
environment may keep its branch/tag setting at `No restriction`: workflow
conditions limit the gate, image publishing, and deployment to pushes to `main`.

The workflow uses GITHUB_TOKEN only to publish packages to this repository's
GHCR namespace. GHCR images should remain private; the VPS uses its own
read-only token. Do not add secrets to repository-level workflow permissions.

## Rollback and verification

The deploy script pulls both new images and confirms the previous tagged images
are available before changing IMAGE_TAG. It then starts both services, waits
for Compose health checks, checks `/health` and `/api/ready` on the local web
upstream, and probes the local Nginx HTTPS virtual host. If startup or HTTP
checks fail, it restores the previous tag and containers. It
never deletes volumes or runs docker system prune. The bootstrap deploy has no
previous image to restore.

After a deployment, verify from the VPS:

    cd /opt/apps/cinedrive-production
    sudo docker compose --env-file .env -f compose.yaml ps
    sudo docker compose --env-file .env -f compose.yaml logs --tail=100 server web
    curl --fail http://127.0.0.1:18082/health
    curl --fail http://127.0.0.1:18082/api/ready
    curl --fail --resolve cine.example.com:443:127.0.0.1 https://cine.example.com/health
    curl --fail --resolve cine.example.com:443:127.0.0.1 https://cine.example.com/api/ready
    curl --fail https://cine.example.com/health

If deploying a new migration, keep a separate database backup before pushing
main. Rollback preserves data and restores the previous application images; it
cannot undo a migration that already changed the SQLite schema.

## Official installation references

- Docker Engine for Debian, including Trixie: https://docs.docker.com/engine/install/debian/
- Debian Trixie Nginx package: https://packages.debian.org/trixie/nginx
- Debian Trixie Certbot package: https://packages.debian.org/trixie/certbot
- Debian Trixie Certbot Nginx plugin: https://packages.debian.org/trixie/python3-certbot-nginx
- Certbot Nginx plugin documentation: https://eff-certbot.readthedocs.io/en/stable/using.html#nginx
- Let's Encrypt HTTP-01 challenge requirements: https://letsencrypt.org/docs/challenge-types/
- Cloudflare policy for delivering video through its CDN: https://developers.cloudflare.com/fundamentals/reference/policies-compliances/delivering-videos-with-cloudflare/
- GitHub Actions workflows in forks: https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows

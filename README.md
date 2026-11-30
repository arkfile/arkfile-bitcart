# arkfile-bitcart

`arkfile-bitcart` is a standalone, security- and privacy-hardened deployment repository for hosting a mainnet-only Bitcart payment server (`pay.example.com` or any operator-supplied domain) on a small AlmaLinux 10 VPS (targeting 1 vCPU / 2 GB RAM) to process Bitcoin (BTC) and Monero (XMR) invoice top-ups for Arkfile deployments. Prod-only, test-only, and both are valid on the same Bitcart stack, using separate non-superuser Bitcart merchant accounts (`prod` for `files.example.com`, `test` for `test.example.com`). A tenant is provisioned only when that tenant's watch-only keys are set, and at least one tenant's watch-only keys are required. A test-only first deploy validates the stack against a test Arkfile host before any `PROD_*` wallet keys are placed on the VPS. Filling `PROD_*` later and running `scripts/update.sh` creates only the missing prod tenant and preserves the existing tenant's PostgreSQL data, wallets, store, and `invoice_management` token.

## Architecture and Security Model

This repository enforces strict two-host separation between Arkfile and Bitcart. The Bitcart VPS never holds Arkfile application code, Arkfile user accounts, or username-to-invoice mappings. Arkfile sends Bitcart only a random invoice ID (as `order_id`), the USD amount, the store ID, and its webhook callback URL.

All application containers run strictly in rootless Podman under a dedicated unprivileged `bitcart` Linux account managed by native systemd user Quadlets under `/home/bitcart/.config/containers/systemd/`. Docker is never used, no container socket is ever mounted, `SELinux=enforcing` is preserved across all bind mounts (`:Z`), and `overlay` storage is verified before startup (`vfs` is rejected).

Container traffic is segmented across three rootless Podman networks so edge proxies have zero reachability to databases or coin RPC daemons and internal data services have zero outbound internet egress:

- `bitcart-edge`: `gateway`, `checkout`, `admin` (on-demand), `backend`.
- `bitcart-data` (`Internal=true`): `database`, `redis`, `backend`, `worker`.
- `bitcart-coins`: `bitcoin`, `monero` (when `xmr` is enabled), `backend`, `worker`.

PostgreSQL enforces password authentication with a generated 32-byte secret, and both watch-only coin RPC daemons replace Bitcart's default `electrum` / `electrumz` credentials with generated 32-byte secrets (`BTC_LOGIN`/`BTC_PASSWORD` and `XMR_LOGIN`/`XMR_PASSWORD`). Upstream Bitcart (`api/settings.py`) reads `REDIS_HOST`, `REDIS_PORT`, and `REDIS_DB` without a separate `REDIS_PASSWORD` setting. Protected mode is off so `backend` and `worker` can connect over the bridge; isolation comes from the `Internal=true` `bitcart-data` network and no published host ports. Redis persistence is disabled. Bitcart's host agent and SSH hooks are disabled (`BITCART_AGENT_TRANSPORT=none`, `BITCART_ENABLE_SSH=false`), and `firewalld` blocks outbound host and container egress to cloud metadata (`169.254.169.254/32`).

### Zero Visitor IP Logging and Strict Public API Surface

Both Caddy hops -- host `caddy.service` on ports `80`/`443` and the internal rootless `gateway` container on `127.0.0.1:28080` -- discard access logs (`log { output discard }`) and strip `X-Forwarded-For`, `X-Real-IP`, and `Forwarded` before proxying. Host Caddy uses stock automatic Let's Encrypt (HTTP-01 / TLS-ALPN-01, TLS 1.3 enforced, no custom `xcaddy` build or DNS API tokens) and sets `Strict-Transport-Security`, `Referrer-Policy: no-referrer`, `X-Content-Type-Options: nosniff`, and `X-Frame-Options: DENY`. `bitcart-checkout` mounts `nginx/checkout-privacy.conf` (`access_log off;`) read-only so checkout URLs and browser `User-Agent` strings are never written to journald, and Bitcart's `log_retention_days` policy is capped (default `21`).

Public `https://pay.example.com` proxies exclusively to `127.0.0.1:28080`, which enforces strict positive method-and-path matching for checkout static assets (`/i/*`, `/checkout/*`, `/embed/*`, `/modal/*`, `/refunds/*`) and the exact `public_api_paths` required by Arkfile and Bitcart Checkout (`POST /api/invoices`, `GET /api/invoices/count`, `GET /api/invoices/{id}`, `GET /api/stores/{id}`, `GET /api/stores/{id}/rates`, `GET /api/ws/invoices/{id}`, `GET /api/manage/policies`, `GET /api/cryptos*`, and `GET /api/tor/services`). Every other path and method returns `404` publicly, including `/`, `/admin*`, `POST /api/invoices/batch` (preventing a leaked `invoice_management` token from calling `mark_complete`), `GET /api/invoices/export`, unauthenticated `PATCH /api/invoices/{id}/customer` and `/details`, `/api/token*`, `/api/users*`, `/api/wallets*`, `/api/backups*`, `/api/plugins*`, and mutating `/api/manage*` routes. Full API and optional admin UI access lives strictly on `127.0.0.1:29080` over SSH port forwarding.

### Relationship to Upstream `bitcart-docker`

Upstream `bitcart-docker` (`setup.sh` and `bitcart/caddy:2`) is built for general-purpose Bitcart deployments that expose the merchant admin panel, storefront POS, and optional host-agent management publicly under Docker. `arkfile-bitcart` intentionally serves a narrower appliance role: AlmaLinux 10 with `SELinux=enforcing`, unprivileged rootless Podman Quadlets with no container socket or host agent, zero visitor IP logging across both proxy hops, and a locked-down `:28080` `public_api_paths` surface tailored strictly to Arkfile invoice creation and Bitcart Checkout. Because Quadlet units and `public_api_paths` are maintained explicitly rather than generated by `setup.sh`, all container images in `images.env` are pre-pinned to immutable `tag@sha256:<digest>` references so routine `scripts/deploy.sh` and `scripts/update.sh` runs never pull unreviewed upstream `:stable` changes unexpectedly.

### External Node Privacy and Integrity Trade-Offs

This VPS never runs local blockchain full nodes (`bitcoind`, `electrs`, `fulcrum`, or `monerod`). Bitcart's lightweight watch-only daemons connect strictly to operator-configured external servers (`BTC_SERVER` and `XMR_SERVER`, mainnet only). Operators should understand two honest trade-offs when using third-party public nodes instead of self-hosted nodes:

- **Bitcoin (`BTC_SERVER`):** A third-party Electrum server observes the set of derived Bitcoin addresses (scripthashes) queried by your watch-only wallet and can link those addresses together as belonging to the same server. Before starting `bitcoin`, `scripts/deploy.sh` and `scripts/update.sh` always seed `{"auto_connect": false}` into Electrum's `/data/config` so wallet subscriptions never silently fail over to random public peers. Leaving `BTC_ONESERVER=false` (the default for public Electrum servers) lets Electrum cross-check SPV block headers across peers without leaking wallet scripthashes to other servers. If you run your own private Electrum server (such as Fulcrum or electrs), point `BTC_SERVER` at it and set `BTC_ONESERVER=true` so both privacy and header trust stay entirely under your control.
- **Monero (`XMR_SERVER`):** Because `bitcart-xmr` scans blocks locally with your private view key inside the container, a remote Monero daemon cannot see your private view key, your wallet addresses, or which outputs belong to you. However, because the VPS does not perform local RandomX proof-of-work verification, you trust the remote daemon(s) listed in `XMR_SERVER` (comma-separated list supported) to report honest block heights and transaction inclusion. Running your own remote `monerod` and setting `XMR_SERVER` to it removes that trust assumption.

## Prerequisites

1. **VPS:** Provision a fresh AlmaLinux 10 x86_64 VPS with at least 1 vCPU, 2 GB RAM, and 20 GB disk on any standard VPS provider, with `SELinux=enforcing` active. `scripts/host-setup.sh` creates a 2 GiB `/swapfile` (`vm.swappiness=20`) automatically if swap is not already configured.
2. **DNS:** Create a public `A` record (and optional `AAAA` record) pointing `pay.example.com` to your VPS IP address and wait for propagation before running `scripts/deploy.sh` so host Caddy can obtain a Let's Encrypt TLS 1.3 certificate.
3. **Watch-Only Mainnet Wallet Keys:** Prepare watch-only keys offline on your own hardware or software wallet. Never put private spending keys (`xprv`, `yprv`, `zprv`, `tprv`, `uprv`, `vprv`) or seed phrases on this VPS. Prod-only, test-only, and both are valid, and at least one tenant's watch-only keys are required. A test-only first deploy is how you validate this stack against a test Arkfile host (`test.example.com`) before filling any `PROD_*` keys.
   - **Bitcoin:** Export a mainnet BIP84 watch-only account extended public key (`zpub...`). When both tenants are enabled, use a separate BIP84 account `zpub` for each tenant (for example `m/84'/0'/0'` and `m/84'/0'/1'`) so invoice addresses and BIP84 gap limits stay independent.
   - **Monero:** Export the mainnet primary address (starts with `4`, 95 characters), private view key (64 hexadecimal characters), and a recent integer block restore height. When both tenants are enabled, use a separate Monero wallet or account for each tenant. When `xmr` is enabled, a requested tenant must include the address, the view key, and an integer restore height if a height is set. A partial tenant config is rejected.

## Initial Deployment

Clone this repository onto the AlmaLinux 10 VPS, copy `bitcart.conf.example` to `/etc/arkfile-bitcart/bitcart.conf` with mode `0600`, and populate your domain and watch-only wallet keys:

```bash
sudo install -d -m 0700 /etc/arkfile-bitcart
sudo install -m 0600 bitcart.conf.example /etc/arkfile-bitcart/bitcart.conf
sudoedit /etc/arkfile-bitcart/bitcart.conf
```

Keep `BTC_TX_SPEED >= 1` and `XMR_TX_SPEED >= 5` in `/etc/arkfile-bitcart/bitcart.conf` because Arkfile enforces at least 1 confirmation for BTC and at least 5 confirmations for XMR at invoice creation time. Optionally set `PROD_STORE_NAME` (for example `files.example.com`) and `TEST_STORE_NAME` (for example `test.example.com`) to control the store title shown on Bitcart payment, confirming, and receipt pages; leaving them empty defaults to `arkfile-prod` and `arkfile-test`, and setting them alone does not enable a tenant. Fill `TEST_BTC_XPUB` (and `TEST_XMR_*` when `xmr` is enabled) and leave every `PROD_*` wallet field empty to validate against a test Arkfile host (`test.example.com`) before any production keys are on this VPS. `ENABLE_TEST_TENANT=true` also requests the test tenant. A prod-only deployment instead fills `PROD_*`, leaves every `TEST_*` field empty, and sets `ENABLE_TEST_TENANT=false`. Setting keys for both tenants enables both. At least one tenant's watch-only keys are required, and a partial tenant config is rejected.

Run the deployment orchestrator. On a test-only first deploy, do not pass `--check-prod-invoice`. `scripts/verify.sh` creates one live invoice against the test store when test is enabled, and it creates a live prod invoice only when prod is enabled and `--check-prod-invoice` is passed. A prod-only deployment still refuses that live prod invoice unless the flag is passed. Passing `--check-prod-invoice` while prod is not enabled fails with an error.

```bash
sudo bash scripts/deploy.sh
```

After the test tenant works, add production by filling the `PROD_*` watch-only keys in `/etc/arkfile-bitcart/bitcart.conf` and running `sudo bash scripts/update.sh`. That creates only the missing prod tenant and preserves the test tenant's PostgreSQL data, wallets, store, and `invoice_management` token. The same update path adds a missing test tenant later if you started prod-only.

`scripts/deploy.sh` performs host setup, verifies rootless `overlay` storage, generates internal secrets under `/home/bitcart/secrets/` (`0600`), installs Quadlet units and Caddy configs, seeds Electrum's `/data/config`, starts the stack, provisions `superadmin@pay.internal` plus each tenant whose watch-only keys are set (`prod@pay.internal` and/or `test@pay.internal`), writes ready-to-copy Arkfile snippets under `/root/arkfile-bitcart-credentials/` (`0600`), and runs `scripts/verify.sh`. Tenant admin passwords are generated for both tenants in `/home/bitcart/secrets/accounts.env` even when only one tenant is created, so a later enable reuses the same password.

## Connecting Arkfile Deployments

Read the generated mode-`0600` credential snippets on the Bitcart VPS:

```bash
sudo cat /root/arkfile-bitcart-credentials/test-secrets.env
sudo cat /root/arkfile-bitcart-credentials/prod-secrets.env
```

Copy the snippet for each enabled tenant as-is into the existing `/opt/arkfile/etc/secrets.env` on that tenant's Arkfile host: `test-secrets.env` on the test Arkfile host (`test.example.com`) and `prod-secrets.env` on the production Arkfile host (`files.example.com`). On a test-only deploy only the test snippet exists. Do not replace the rest of `secrets.env`. The snippet already uses the names Arkfile reads (`ARKFILE_PAYMENTS_ENABLED`, `ARKFILE_MIN_TOP_UP_USD`, `ARKFILE_MAX_TOP_UP_USD`, `ARKFILE_BITCART_API_URL`, `ARKFILE_BITCART_CHECKOUT_URL`, `ARKFILE_BITCART_STORE_ID`, and `ARKFILE_BITCART_API_TOKEN`). The default top-up limits are `0.50` and `1000.00`; edit those two lines in the snippet before applying it if you want different limits. Apply the configuration on each Arkfile host using your standard deployment script (`prod-update.sh`, `test-update.sh`, or `local-deploy.sh`), then run `arkfile-admin payments check` on each Arkfile host to confirm end-to-end API connectivity and store configuration.

Note that `bitcart-worker` logging a caught `RendererUnavailableError` immediately after `Sending IPN ... success` is expected because the optional chat/email template renderer sidecar is intentionally omitted to save RAM on a 2 GB VPS.

## Accessing the Admin UI Over SSH

`bitcart-admin` is installed as an optional on-demand unit and stays stopped by default to save RAM and eliminate idle Node/Nuxt attack surface. When you need the Bitcart Admin UI (for example to inspect an invoice or enable TOTP 2FA on `superadmin@pay.internal`), start the unit on the VPS, forward port `29080` over SSH, and stop the unit again when finished:

```bash
# On the Bitcart VPS:
sudo systemctl --user -M bitcart@ start bitcart-admin
sudo cat /home/bitcart/secrets/accounts.env

# On your local workstation:
ssh -L 29080:127.0.0.1:29080 root@<vps-ip>
```

Open `http://127.0.0.1:29080` in your local browser while the SSH tunnel is active. When done, stop `bitcart-admin` on the VPS:

```bash
sudo systemctl --user -M bitcart@ stop bitcart-admin
```

If you enable TOTP 2FA on `superadmin@pay.internal`, routine `scripts/update.sh` runs continue to work cleanly because `scripts/provision.sh` uses a fast-path check with existing tenant tokens and skips `superadmin` login whenever stores, settings, and tokens are already valid.

## Pinning Image Digests and Updating

`images.env` ships with every image pinned in `repo:tag@sha256:<digest>` form so Podman pulls strictly by immutable `@sha256` digest during `scripts/deploy.sh` and `scripts/update.sh`. When intentionally upgrading to a newer Bitcart release, review upstream Bitcart release notes first (checking for any new checkout API endpoints that belong in `caddy/Caddyfile.gateway` or narrower invoice-creation token scopes that can replace `invoice_management` in `scripts/provision.sh`), refresh the `@sha256` digests in `images.env` from their configured tags, and validate on your `test` tenant before production:

```bash
sudo bash scripts/pin-digests.sh
```

To apply updated `images.env` digests or `/etc/arkfile-bitcart/bitcart.conf` changes non-destructively while preserving PostgreSQL volumes, watch-only wallet state, internal credentials, and existing valid Arkfile API tokens:

```bash
sudo bash scripts/update.sh
```

By default, `scripts/update.sh` runs `scripts/verify.sh` without creating live invoices against the `prod` store so repeated updates never burn through Bitcoin's 20-address BIP84 gap limit. When test is enabled, verification creates one live test-store invoice. A live prod invoice is created only when prod is enabled and you pass `--check-prod-invoice`. Existing valid Arkfile API tokens are preserved unless `--rotate-tokens` is explicitly passed. To add the other tenant after a test-only or prod-only deploy, fill that tenant's watch-only keys and run `scripts/update.sh` again. The run creates only the missing tenant and leaves the existing tenant's PostgreSQL data, wallets, store, and `invoice_management` token in place.

## Backups and Restore

`scripts/backup.sh` performs a live, non-disruptive `pg_dump` through the rootless `database` container and bundles the SQL dump together with `/home/bitcart/secrets/` and `/etc/arkfile-bitcart/bitcart.conf` into a mode-`0600` timestamped archive under `BACKUP_DIR` (default `/var/backups/arkfile-bitcart`), pruning archives older than `BACKUP_RETENTION_DAYS` (default `14`):

```bash
sudo bash scripts/backup.sh
```

If you set `BACKUP_AGE_RECIPIENT` (requiring `age`) or `BACKUP_GPG_RECIPIENT` (requiring `gpg`) in `/etc/arkfile-bitcart/bitcart.conf`, `scripts/backup.sh` encrypts the archive automatically before saving it. Schedule `scripts/backup.sh` via root cron or a systemd timer and pull the resulting files off-VPS over SSH using `rsync` or `scp` (for example `rsync -av root@<vps-ip>:/var/backups/arkfile-bitcart/ ./backups/`).

To restore on a fresh AlmaLinux 10 VPS:

1. Decrypt (if encrypted) and unpack the backup archive into a mode-`0700` temporary directory.
2. Restore `/etc/arkfile-bitcart/bitcart.conf` (`chmod 0600`) and run `sudo bash scripts/host-setup.sh`.
3. Copy the backed-up `secrets/*` files into `/home/bitcart/secrets/` (`chown -R bitcart:bitcart /home/bitcart/secrets && chmod 0600 /home/bitcart/secrets/*`).
4. Run `sudo bash scripts/deploy.sh` to install Quadlets, start `bitcart-database.service`, and verify storage.
5. Stop `bitcart-backend.service` and `bitcart-worker.service` (`sudo systemctl --user -M bitcart@ stop bitcart-backend bitcart-worker`), load the SQL dump into the rootless database container (`sudo runuser -u bitcart -- env XDG_RUNTIME_DIR=/run/user/$(id -u bitcart) podman exec -i database psql -U postgres -d bitcart < bitcart-postgres.sql`), restart the stack (`sudo bash scripts/update.sh`), and confirm all checks in `scripts/verify.sh` pass.

# swiish CLI

Public binary releases for the `swiish` CLI — expose local services over strictly isolated, org-scoped Zero-Trust Network Access portals with automatic HTTPS, custom domains, and OIDC/Auth Pole authentication.

## Install

### macOS & Linux

```sh
curl -fsSL https://swii.sh/install.sh | sh
```

Or install a specific version or custom directory:

```sh
curl -fsSL https://swii.sh/install.sh | SWIISH_VERSION=v0.1.0 SWIISH_INSTALL_DIR="$HOME/.local/bin" sh
```

### Windows / Manual Download

Download the archive for your OS and architecture from [GitHub Releases](https://github.com/swii-sh/swiish-cli/releases) and verify its SHA-256 against `checksums.txt`:

- `swiish_<version>_darwin_arm64.tar.gz` (Apple Silicon)
- `swiish_<version>_darwin_amd64.tar.gz` (Intel macOS)
- `swiish_<version>_linux_amd64.tar.gz`
- `swiish_<version>_linux_arm64.tar.gz`
- `swiish_<version>_windows_amd64.zip`
- `swiish_<version>_windows_arm64.zip`

## Quick Start

```sh
# 1. Authenticate in your browser for an organization via https://console.swii.sh/cli/auth
swiish login --org acme

# 2. Manage multiple organizations locally (~/.config/swiish/credentials.json)
swiish org list
swiish org use acme
swiish status

# 3. Expose a local service on https://my-app.acme.swii.sh
swiish share :3000 --scheme http --name my-app

# 4. Or expose on a verified org custom domain: https://my-app.acme.com (no org slug)
swiish share :3000 --scheme http --name my-app --domain acme.com --tls

# 5. List active portals and access a protected SSH or TCP portal with automatic browser SSO
swiish portals
swiish access ssh ubuntu@prod-box
swiish access tcp postgres --listen 127.0.0.1:5432
```

### Commands

- `swiish login [--org <slug>]` — sign in via browser and store an org-bound `swt1.` token and settings locally.
- `swiish org list` — list locally signed-in organizations (active org marked).
- `swiish org use <slug>` — switch the default active organization.
- `swiish org remove <slug>` — remove a stored organization profile.
- `swiish portals [list] [--scheme <scheme>] [--json]` — list active portals available in your organization or realm.
- `swiish share <local-addr> --scheme <scheme> --name <name> [--org <slug>] [--domain <domain>]` — expose a local service on `<name>.<org>.swii.sh` or `<name>.<domain>`.
- `swiish access <scheme> <portal> [flags]` — connect to a protected `ssh`, `tcp`, `tls`, `http`, or `proxy` portal (opens browser SSO automatically when required; supports interactive SSH with short-lived CA certs, `--listen <addr>`, and `--stdio` for `ProxyCommand`).
- `swiish status` / `swiish logout (--org <slug> | --all)` — inspect or clear cached credentials (override paths with `SWIISH_CREDENTIALS_FILE` / `SWIISH_PORTAL_TOKENS_FILE`).
- `swiish serve [--config <path>]` — run the gateway or overlay edge server.

See [https://swii.sh/docs/](https://swii.sh/docs/) for SDKs, encrypted DNS TXT multitenancy, custom-domain TLS modes (`managed_acme`, `custom_acme`, `byoc`, `ssm`, `passthrough`), `swiish.yaml` edge nodes, and Auth Pole / OIDC configuration.

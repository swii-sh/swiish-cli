# swiish CLI

Public binary releases for the [swii.sh](https://swii.sh) (`swiish`) CLI — expose local services over strictly isolated, org-scoped Zero-Trust Network Access portals with automatic HTTPS, custom domains, and OIDC/Auth Pole authentication. See [docs](https://swii.sh/docs/), [SDKs](https://swii.sh/sdk/), and [comparisons](https://swii.sh/compare/).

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
# 1. Authenticate in your browser for an organization & namespace via https://console.swii.sh/cli/auth
swiish login --org acme

# 2. Manage contexts (user, org, namespace) locally (~/.config/swiish/credentials.json)
swiish context list
swiish context use acme --namespace prod
swiish status

# 3. Expose local services effortlessly (auto-login, auto-certs, OIDC / Auth Pole)
swiish share http :3000 my-app                          # https://my-app.acme.swii.sh
swiish share http :3000 my-app --domain acme.com        # https://my-app.acme.com (auto ACME)
swiish share tls :8443 vault                            # end-to-end SNI TLS passthrough
swiish share ssh prod-box --authpole                    # defaults to 127.0.0.1:22, auto SSH CA
swiish share tcp :5432 postgres --authpole              # private TCP service with browser SSO

# 4. Discover and access resources in your current context (user, org, namespace)
swiish access                   # interactive fuzzy picker in TTY
swiish access list              # list active resources (or `swiish ls` / `swiish portals`)
swiish access prod-box          # auto-detects scheme, opens browser OIDC SSO, downloads SSH cert
swiish access tcp postgres      # auto-binds a local port (or pass -L :5432)
```

### Commands

- `swiish login [--org <slug>] [--namespace <ns>]` — sign in via browser and store an org-bound `swt1.` token locally.
- `swiish context [list|use|namespace|remove]` (aliases: `ctx`, `org`) — view and switch active organization and namespace.
- `swiish status [--json]` (alias: `whoami`) — inspect active user, org, namespace, token expiry, and cached SSO/SSH certs.
- `swiish logout (--org <slug> | --all)` — remove cached credentials, portal SSO tokens, and downloaded SSH certificates.
- `swiish share <http|ssh|tcp|tls|proxy> [local-addr] [name] [flags]` — expose a local service with automatic login, OIDC / Auth Pole PKCE provisioning, ACME TLS or SNI TLS passthrough, and automatic SSH CA / tunnel certificate downloads (`--transport quic|ssh`).
- `swiish access [list|<portal>|<scheme> <portal>|cert] [flags]` — list, interactively pick, or connect to resources in your current context with automatic browser OIDC SSO and short-lived SSH certificate download/caching (`--listen`/`-L`, `--stdio`, `--ssh-config`).
- `swiish ls` / `swiish portals` — shorthand aliases for `swiish access list`.
- `swiish completion <bash|zsh|fish|powershell>` — generate shell completion scripts.
- `swiish serve [--config <path>]` — run the gateway or overlay edge server.

See [https://swii.sh/docs/](https://swii.sh/docs/) for SDKs, encrypted DNS TXT multitenancy, custom-domain TLS modes (`managed_acme`, `custom_acme`, `byoc`, `ssm`, `passthrough`), `swiish.yaml` edge nodes, and Auth Pole / OIDC configuration.

# swiish CLI

Public binary releases for the `swiish` CLI — expose local services over Zero-Trust Network Access portals with automatic HTTPS, custom domains, and OIDC/Auth Pole authentication.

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
# 1. Authenticate in your browser via https://console.swii.sh/cli/auth
swiish login

# 2. Check cached session
swiish status

# 3. Expose a local service on https://my-app.swii.sh
swiish share :3000 --name my-app

# 4. Or expose on your own domain with automatic ACME TLS
swiish share :3000 --name my-app --tls --sni app.example.com
```

See [https://swii.sh/docs/](https://swii.sh/docs/) for SDKs, `swiish.yaml` edge nodes, and Auth Pole / OIDC configuration.

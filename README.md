<p align="center">
  <img src="https://raw.githubusercontent.com/appibara-ltd/appitool/main/banner.png" alt="appitool" width="100%" />
</p>

# setup-appitool

Install [appitool](https://github.com/appibara-ltd/appitool) in GitHub Actions: a pinned release, verified by SHA256 checksum and GitHub build provenance attestation, optionally cached between runs, and added to `PATH` (with the `aptl` alias).

## Usage

```yaml
permissions:
  contents: read
  attestations: read

jobs:
  release:
    runs-on: macos-26
    steps:
      - uses: actions/checkout@v7

      - uses: appibara-ltd/setup-appitool@v1
        with:
          version: 0.12.5

      - run: appitool flow ios ...
```

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `version` | `latest` | appitool version, such as `0.12.5` or `v0.12.5`. `latest` resolves the newest release. Pin a version for reproducible builds. |
| `token` | `${{ github.token }}` | GitHub token for the GitHub API (avoids rate limits) and attestation verification. |
| `cache` | `false` | Cache the binary with `actions/cache`, keyed by version, OS and architecture. Off by default: a cache hit skips the checksum and attestation checks, so the binary is only as trustworthy as the repository's cache. |
| `verify-attestation` | `true` | Verify the build provenance with `gh attestation verify --signer-workflow appibara-ltd/appitool/.github/workflows/release.yml`. Skipped with a notice when `gh` or the token is unavailable. |

## Outputs

| Output | Description |
| --- | --- |
| `version` | Installed version, without the `v` prefix. |
| `path` | Directory that contains `appitool` and `aptl`. |
| `cache-hit` | Whether the binary was restored from the cache. |

## Supported runners

| Runner | Asset |
| --- | --- |
| macOS Apple Silicon (`arm64`), macOS 26+ | `appitool-darwin-arm64.tar.gz` |
| Linux `x86_64` | `appitool-linux-x86_64.tar.gz` |
| Linux `arm64` | `appitool-linux-arm64.tar.gz` |

Intel macOS and Windows runners are not supported.

## Container jobs

The Linux binary is static (musl), so it also runs in minimal images such as Alpine. The action itself needs `bash`, `curl` and `tar` in the container, plus `gh` for attestation verification (skipped with a notice without it):

```yaml
jobs:
  release:
    runs-on: ubuntu-latest
    container: alpine:latest
    steps:
      - run: apk add --no-cache bash curl tar github-cli
      - uses: appibara-ltd/setup-appitool@v1
```

## Permissions

Attestation verification reads attestations through the GitHub API. If your workflow sets `permissions`, include `attestations: read`.

## License

MIT

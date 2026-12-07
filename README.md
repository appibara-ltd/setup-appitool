<p align="center">
  <img src="https://raw.githubusercontent.com/appibara-ltd/appitool/main/banner.png" alt="appitool" width="100%" />
</p>

# setup-appitool

Install [appitool](https://github.com/appibara-ltd/appitool) in GitHub Actions: a pinned release, verified by SHA256 checksum and GitHub build provenance attestation, optionally cached between runs, and added to `PATH` (with the `aptl` alias).

## Usage

```yaml
jobs:
  release:
    runs-on: macos-26
    steps:
      - uses: actions/checkout@v7

      - uses: appibara-ltd/setup-appitool@v1
        with:
          version: 0.12.6

      - run: appitool flow ios ...
```

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `version` | `latest` | appitool version, such as `0.12.6` or `v0.12.6`. `latest` resolves the newest release. Pin a version for reproducible builds. |
| `token` | `${{ github.token }}` | GitHub token for the GitHub API (avoids rate limits) and attestation verification. |
| `cache` | `false` | Cache the binary with `actions/cache`, keyed by version, OS and architecture. Off by default: a cache hit skips the checksum and attestation checks, so the binary is only as trustworthy as the repository's cache. |
| `verify-attestation` | `true` | Verify the build provenance with `gh attestation verify --signer-workflow appibara-ltd/appitool/.github/workflows/release.yml`. Skipped with a notice when `gh` or the token is unavailable. |
| `cache-spm` | `false` | Cache Swift Package Manager checkouts (`~/.appitool/ios/*/SourcePackages`, appitool 0.12.6+). See [Caching Swift packages](#caching-swift-packages). |
| `spm-resolved-files` | `**/xcshareddata/swiftpm/Package.resolved` | Glob of the `Package.resolved` files whose hash keys the SPM cache. |

## Outputs

| Output | Description |
| --- | --- |
| `version` | Installed version, without the `v` prefix. |
| `path` | Directory that contains `appitool` and `aptl`. |
| `cache-hit` | Whether the binary was restored from the cache. |
| `spm-cache-hit` | Whether the Swift package checkouts were restored from an exact cache key match. |

## Supported runners

| Runner | Asset |
| --- | --- |
| macOS Apple Silicon (`arm64`), macOS 26+ | `appitool-darwin-arm64.tar.gz` |
| Linux `x86_64` | `appitool-linux-x86_64.tar.gz` |
| Linux `arm64` | `appitool-linux-arm64.tar.gz` |

Intel macOS and Windows runners are not supported.

## Caching Swift packages

Resolving and cloning Swift packages is often the slowest part of a fresh iOS build. Since 0.12.6, appitool keeps package checkouts in `~/.appitool/ios/<BundleId>/SourcePackages`, outside DerivedData, so they can be cached on their own:

```yaml
- uses: appibara-ltd/setup-appitool@v1
  with:
    cache-spm: true

- run: appitool flow ios -d appstore
```

- The cache is restored when the action runs and saved by `actions/cache` when the job ends, after the build has resolved the packages.
- The key is the hash of every `Package.resolved` matched by `spm-resolved-files`; when it changes, the newest older cache is restored and Xcode resolves only what changed.
- Only package sources are cached, pinned by `Package.resolved`. Build products (DerivedData) are never cached, because a restored build output would end up in a signed release without being checked.
- With no matching `Package.resolved`, the step is skipped with a warning.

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

## License

MIT

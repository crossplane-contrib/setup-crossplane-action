# Setup Crossplane

Installs the [Crossplane CLI](https://docs.crossplane.io/latest/cli/) and adds it
to the `PATH`. The CLI is downloaded straight from the official release bucket
as a compressed bundle, checked against SHA-256 digests, and optionally cached
for later runs.

## Usage

```yaml
- uses: crossplane-contrib/setup-crossplane-action@<commit-sha> # v0.2.0
  with:
    version: v2.5.0
```

Pin the action to a full commit SHA rather than a branch or tag. Dependabot and
Renovate can keep the SHA up to date for you.

### Pinning the binary's checksum

By default the binary is verified against the `.sha256` files published with
it. That catches corrupted or truncated downloads, but not a compromised
release bucket, since the checksums come from the same place. For stronger
guarantees, pin the digest yourself:

```yaml
- uses: crossplane-contrib/setup-crossplane-action@<commit-sha> # v0.2.0
  with:
    version: v2.5.0
    # From https://cli.crossplane.io/stable/v2.5.0/bin/linux_amd64/crossplane.sha256
    checksum: 065dd6b40c9ea5fc71e49900d5c924cc0bec7f58375922ddbde6b402f292347e
```

The checksum is the digest of the binary, not of the compressed bundle, so the
same value works whether `compressed` is `true` or `false`. It is per platform,
so for jobs that run on several runners, set it per matrix entry:

```yaml
strategy:
  matrix:
    include:
      - runner: ubuntu-latest
        checksum: 065dd6b40c9ea5fc71e49900d5c924cc0bec7f58375922ddbde6b402f292347e # linux_amd64
      - runner: macos-latest
        checksum: 6e0e00370fce82299b931fabee8559eed8a79446172ceb2c24c6d1d76f76fb8c # darwin_arm64
runs-on: ${{ matrix.runner }}
steps:
  - uses: crossplane-contrib/setup-crossplane-action@<commit-sha> # v0.2.0
    with:
      version: v2.5.0
      checksum: ${{ matrix.checksum }}
```

## Inputs

| Name | Default | Description |
|---|---|---|
| `version` | See [`action.yaml`](action.yaml) | Exact CLI version to install, e.g. `v2.5.0`. `current` and `latest` are rejected. The default is a recent release that Renovate keeps up to date; set this explicitly for reproducible builds. |
| `channel` | `stable` | Release channel, e.g. `stable` or `master`. |
| `checksum` | `""` | SHA-256 of the binary (not the bundle) for this runner's platform. When empty, the upstream `.sha256` files are used. Required for releases before v1.18.0, which publish no `.sha256`. |
| `compressed` | `true` | Download the `.tar.gz` bundle, about a third of the size of the binary, instead of the raw binary. Releases before v1.18.0 have no bundle and always use the raw binary. |
| `cache` | `true` | Cache the binary with `actions/cache`. |
| `cache-prefix` | `crossplane` | Prefix for the cache key. |

## Outputs

| Name | Description |
|---|---|
| `version` | Version reported by the installed binary. |
| `path` | Absolute path to the installed `crossplane` binary. |
| `cache-hit` | Whether the binary was restored from the cache. |
| `downloaded` | Whether the binary was downloaded during this run. |

## Supported runners

Linux (x64, ARM64, ARM), macOS (x64, ARM64) and Windows (x64). On Windows the
action uses Git Bash, which is preinstalled on GitHub-hosted runners.

## How it works

1. Works out the download URL from the version and the runner's OS and
   architecture. Versions before v2.3.0 come from `releases.crossplane.io`
   (published as `crank`); later versions come from `cli.crossplane.io`.
2. Restores the binary from the cache if possible. Otherwise it downloads the
   compressed bundle over HTTPS into a staging directory under `$RUNNER_TEMP`,
   checks the bundle against its published `.sha256`, and unpacks the binary.
   With `compressed: false`, or for releases before v1.18.0, it downloads the
   raw binary instead.
3. Verifies the SHA-256 of the binary against the `checksum` input or, if that
   is empty, against the `.sha256` shipped in the bundle (or published next to
   the raw binary). This also happens on cache hits, against the published
   `.sha256`. A binary that fails verification is deleted and the step fails.
4. Runs `crossplane version --client` and checks it reports the requested version.
5. Prepends the install directory to the `PATH`, so it takes precedence over any
   other `crossplane` on the runner.

Nothing is written to the workspace.

## Upgrading from earlier revisions

- The binary now lives under `$RUNNER_TEMP` instead of `$GITHUB_WORKSPACE/bin`.
  Use the `path` output if you need its location.
- `version: current` is no longer accepted. Specify an exact version.
- The install script from `crossplane/crossplane` is no longer used.

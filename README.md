# updater-mix

[![Latest Release](https://img.shields.io/github/v/release/SemRels/updater-mix?label=version&color=blue)](https://github.com/SemRels/updater-mix/releases/latest)
[![CI](https://github.com/SemRels/updater-mix/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/updater-mix/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/updater-mix)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/updater-mix/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/updater-mix)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/updater-mix)](https://api.reuse.software/info/github.com/SemRels/updater-mix)


Updates a literal Elixir Mix project version before tagging. The file must
contain exactly one literal `@version "1.2.3"` or `version: "1.2.3"`
declaration; ambiguous and dynamic declarations fail without writing. Review the
selected file to ensure that the declaration is the project version.

This plugin is distributed as the standalone Go binary
`semrel-plugin-updater-mix`. Semrel executes the binary as a subprocess,
provides plugin configuration through `SEMREL_PLUGIN_*` environment variables,
provides release context through `SEMREL_*` environment variables, reads
standard output, and treats exit code `0` as success and any non-zero exit code
as failure. Install the binary in `~/.semrel/plugins/` or anywhere on your
`$PATH`.

## Installation

```sh
semrel plugin install @semrel/updater-mix
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/updater-mix/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/updater-mix:latest
```

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/updater-mix:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/updater-mix/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## Configuration

```yaml
plugins:
  - uses: "@semrel/updater-mix"
    phase: pre-tag
    args:
      file: mix.exs
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. semrel
passes each entry to the plugin as the environment variable shown in the table,
so you can also set that variable directly (for example in your CI environment)
instead of using `args`.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `file` | `SEMREL_PLUGIN_FILE` | Optional | Path to the Mix file to update. | mix.exs |

## `SEMREL_*` release context used

| Variable | Description |
| --- | --- |
| `SEMREL_VERSION` | Release version to write. A leading `v` is removed. |
| `SEMREL_NEXT_VERSION` | Fallback when `SEMREL_VERSION` is empty. |
| `SEMREL_DRY_RUN` | When `true`, prints the proposed file content to standard output without writing. |

The file is replaced atomically through a temporary file in the same directory.
A dry run does not modify the file.

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/updaters/updater-mix/

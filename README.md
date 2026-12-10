# setup-sftcrd

A GitHub Action to install and start [`sftcrd`](https://github.com/plaflamme/sftcrd) on Ubuntu runners so subsequent workflow steps can interact with a virtual smart card (PIV, OpenPGP, and FIDO2) through PC/SC and UHID (`/dev/hidraw*`).

## Supported Platforms

- Ubuntu / Debian (`amd64` and `arm64`)

## Usage

### Default (Factory Defaults)

```yaml
steps:
  - uses: plaflamme/setup-sftcrd@v1
```

### Inline TOML Configuration

```yaml
steps:
  - uses: plaflamme/setup-sftcrd@v1
    with:
      config: |
        serial = 12345

        [piv.slots.9a]
        key = "p256"
```

### Configuration File

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: plaflamme/setup-sftcrd@v1
    with:
      config-file: .github/sftcrd.toml
```

### Pinning a Version

```yaml
steps:
  - uses: plaflamme/setup-sftcrd@v1
    with:
      version: 0.2.0
```

## Inputs

| Input | Description | Required | Default |
| :--- | :--- | :--- | :--- |
| `version` | `sftcrd` release version to install (e.g. `0.2.0` or `latest`) | No | `latest` |
| `config` | Inline `sftcrd` TOML configuration | No | `""` |
| `config-file` | Path to a `sftcrd` TOML configuration file | No | `""` |

> [!NOTE]
> `config` and `config-file` are mutually exclusive. Refer to the [`sftcrd` configuration reference](https://plaflamme.github.io/sftcrd/config.html) for available settings.

## Outputs

| Output | Description |
| :--- | :--- |
| `version` | Installed `sftcrd` version |
| `socket` | Path to the `sftcrd` PC/SC Unix domain socket (`/run/sftcrd/sftcrd.sock`) |

## What It Does

1. Validates the host is Debian/Ubuntu (`amd64` or `arm64`), `gh` is available, and inputs are valid.
2. Resolves the target `sftcrd` release via `gh` and downloads its `.deb` package and `SHA256SUMS`.
3. Verifies the SHA-256 checksum and installs the `.deb` package (along with `pcscd`).
4. Uses the polkit rule packaged by `sftcrd` (or configures `/etc/polkit-1/rules.d/50-pcscd.rules` on older `sftcrd` releases) so non-root workflow steps can access PC/SC.
5. Loads the `uhid` kernel module if needed and configures `/etc/udev/rules.d/50-sftcrd-uhid.rules` so non-root workflow steps can access the virtual `/dev/hidraw*` FIDO2 device.
6. Writes `/etc/sftcrd/config.toml` if `config` or `config-file` was provided.
7. Configures `/etc/default/sftcrd` and starts the packaged `sftcrd.socket` / `sftcrd.service` units (or launches `sftcrd pcscd --uhid` directly on older releases) on `/run/sftcrd/sftcrd.sock`, then restarts `pcscd`.

## Releasing

Publish a release via the GitHub UI or `gh release create v1.0.0 --generate-notes`; the [release workflow](.github/workflows/release.yml) automatically updates the floating `v1` tag.

## License

Licensed under the [Apache License, Version 2.0](LICENSE).

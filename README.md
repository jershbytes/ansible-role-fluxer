# ansible-role-fluxer

[![Molecule](https://github.com/jershbytes/ansible-role_fuxer/actions/workflows/molecule.yml/badge.svg?branch=main)](https://github.com/jershbytes/ansible-role_fuxer/actions/workflows/molecule.yml)
[![pre-commit](https://github.com/jershbytes/ansible-role-fluxer/actions/workflows/pre-commit.yml/badge.svg)](https://github.com/jershbytes/ansible-role-fluxer/actions/workflows/pre-commit.yml)

Ansible role that installs and configures the [Fluxer](https://docs.fluxer.com/operator/linux-manual/) chat application on Debian 12+ or Ubuntu 22.04+, following the "Linux by hand" installation under systemd.

## What this role does

- Downloads the requested Fluxer release for the host architecture (`amd64` or `arm64`), verifies it against `checksums.txt`, and optionally verifies the checksum signature with cosign.
- Installs `zstd` and `postgresql-common`, disables creation of the distribution PostgreSQL cluster, installs the release's `share/runtime-packages`, stops and disables the `postgresql` service, and marks the installed PostgreSQL package as manually installed.
- Creates the `fluxer` system group and user, `/opt/fluxer/releases`, `/etc/fluxer` (including `caddy.d`, `caddy.d/sites`, and `certs`), and `/var/lib/fluxer`.
- Installs the release under `/opt/fluxer/releases/<version>`, points `/opt/fluxer/current` at it, and writes `/etc/fluxer/fluxer.env`.
- Installs `fluxerd.service` from the release, reloads systemd, and enables and starts `fluxerd`.
- Optionally prints the setup token.

Releases are cached under `/var/cache/fluxer`. Old releases are kept in `/opt/fluxer/releases` so you can roll back by moving the symlink.

## Requirements

- Ansible 2.15 or later.
- Debian 12+ or Ubuntu 22.04+ with systemd, managed as root (`become: true`).
- Facts gathered for the host (`gather_facts: true`, the default).
- `cosign` on the target host only when `fluxer_verify_cosign` is `true`.
- No external collections are required; the role uses only `ansible.builtin` modules.

## Testing

Molecule tests the role end to end in systemd-enabled Docker containers for Debian 12 and Ubuntu 24.04. The containers run privileged with `/sys/fs/cgroup` mounted and `/lib/systemd/systemd` as PID 1, so the Docker daemon must be usable by the current user and the containers must be able to reach GitHub and the distribution package repositories.

The scenario uses the `geerlingguy/docker-debian12-ansible:latest` and `geerlingguy/docker-ubuntu2404-ansible:latest` images and configures the test instance with `FLUXER_PUBLIC_SCHEME=http` and `FLUXER_PUBLIC_PORT=80` so startup does not wait on ACME certificates.

Prerequisites:

- Docker
- Molecule with the Docker driver (`molecule`, `molecule-plugins[docker]`)
- `ansible-lint` and `yamllint`

Run the full scenario (create, prepare, converge, idempotence, verify, destroy):

```sh
molecule test
```

You can also run Molecule through the project mise environment with `just molecule <command>`, for example `just molecule test`.

Useful individual steps:

```sh
molecule converge    # create and configure the instances
molecule verify      # run the verify.yml assertions
molecule idempotence # re-run converge and assert no changes
molecule destroy     # remove the containers
```

Lint the role and scenario:

```sh
ansible-lint .
yamllint .
```

Molecule 26 removed the `molecule lint` subcommand; on older Molecule releases `molecule lint` runs the same checks.

GitHub Actions runs the Molecule scenario for both platforms on pushes and pull requests (`.github/workflows/molecule.yml`), using Python 3.14 with pinned `ansible-core==2.22.1`, `molecule==26.12.0`, and `molecule-plugins[docker]==26.11.0`.

## Variables

| Variable | Default | Description |
| --- | --- | --- |
| `fluxer_version` | See `defaults/main.yml` | Fluxer release version to install. |
| `fluxer_domain` | `""` | Required. Public hostname (or IP address) for the instance; written as `FLUXER_DOMAIN`. |
| `fluxer_settings` | `{}` | Extra `KEY: value` settings written to `/etc/fluxer/fluxer.env`. Keys must be valid environment variable names and values must be single-line. Do not include `FLUXER_DOMAIN`. |
| `fluxer_verify_cosign` | `false` | When `true`, verify `checksums.txt` with `cosign verify-blob` before checksum verification. Fails if `cosign` is not installed. |
| `fluxer_show_setup_token` | `false` | When `true`, run `fluxerd setup-token` as the `fluxer` user and print the token. |
| `fluxer_user` | `fluxer` | System user that runs Fluxer. |
| `fluxer_group` | `fluxer` | System group for Fluxer. |
| `fluxer_home` | `/var/lib/fluxer` | Fluxer data directory. |
| `fluxer_shell` | `/usr/sbin/nologin` | Login shell for the `fluxer` user. |
| `fluxer_install_root` | `/opt/fluxer` | Installation root. |
| `fluxer_releases_dir` | `/opt/fluxer/releases` | Directory holding installed releases. |
| `fluxer_current_link` | `/opt/fluxer/current` | Symlink to the active release. |
| `fluxer_config_dir` | `/etc/fluxer` | Configuration directory. |
| `fluxer_env_file` | `/etc/fluxer/fluxer.env` | Environment file. |
| `fluxer_unit_file` | `/etc/systemd/system/fluxerd.service` | Installed systemd unit. |
| `fluxer_cache_dir` | `/var/cache/fluxer` | Download cache root. |
| `fluxer_release_base_url` | `https://github.com/fluxerapp/fluxer/releases/download/fluxer-release%40<version>` | Base URL for release downloads. |
| `fluxer_cosign_certificate_identity` | Fluxer release workflow identity | Expected cosign certificate identity. |
| `fluxer_cosign_certificate_oidc_issuer` | `https://token.actions.githubusercontent.com` | Expected cosign OIDC issuer. |

## Example playbook

```yaml
---
- name: Deploy Fluxer
  hosts: fluxer
  become: true
  vars:
    fluxer_domain: chat.example.com
    fluxer_settings:
      FLUXER_EMAIL_FROM_EMAIL: "noreply@example.com"
  roles:
    - fluxer
```

## Setup token

On the first install, the service takes a few minutes to become ready. To print the setup token during the run, set `fluxer_show_setup_token: true`; the role waits for startup before running `setup-token`. The token is a secret and is printed in the Ansible output.

You can also print it later on the host:

```sh
runuser -u fluxer -- /opt/fluxer/current/bin/fluxerd setup-token
```

Open `https://<fluxer_domain>` and enter the token to create the first admin account.

## Changing settings

Set `fluxer_domain` and add any extra settings under `fluxer_settings`, then re-run the role. The role rewrites `/etc/fluxer/fluxer.env` and reloads `fluxerd` if it was already active before the run.

To change settings by hand on the host, edit `/etc/fluxer/fluxer.env` and run:

```sh
systemctl reload fluxerd
```

## Upgrading

Bump `fluxer_version` and re-run the role. The new release is downloaded, verified, extracted, and installed next to the old one, its runtime packages are installed, `/opt/fluxer/current` and the unit are updated, systemd is reloaded, and `fluxerd` is restarted if it was active before the run. Old releases are kept in `/opt/fluxer/releases`.

To roll back, point `/opt/fluxer/current` at the older release and restart `fluxerd` (`systemctl restart fluxerd`). See the Fluxer upgrade documentation for restoring a backup if the older release refuses to run on newer data.

## cosign verification

The default `fluxer_verify_cosign: false` checks the release archive against `checksums.txt` with `sha256sum` only. Set `fluxer_verify_cosign: true` to also verify that `checksums.txt` comes from Fluxer's release workflow using `cosign verify-blob` with the bundled Sigstore signature. `cosign` must be installed on the target host; the role fails with a clear message if it is missing.

## PostgreSQL upgrades

This role does not automate PostgreSQL major-version upgrades. When a newer PostgreSQL major version is installed, Fluxer keeps using the version its database was created with. To upgrade manually, follow the Fluxer documentation:

```sh
systemctl stop fluxerd
runuser -u fluxer -- /opt/fluxer/current/bin/fluxerd backup
runuser -u fluxer -- /opt/fluxer/current/bin/fluxerd postgres-upgrade
apt-mark manual postgresql-$(ls /usr/lib/postgresql | sort -n | tail -n 1)
systemctl start fluxerd
```

After a successful upgrade, old data files can be removed with `fluxerd postgres-upgrade --cleanup`.

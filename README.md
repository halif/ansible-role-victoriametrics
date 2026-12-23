# ansible-role-victoriametrics

[![CI](https://github.com/halif/ansible-role-victoriametrics/actions/workflows/ci.yml/badge.svg)](https://github.com/halif/ansible-role-victoriametrics/actions/workflows/ci.yml)
[![Molecule](https://img.shields.io/badge/tests-Molecule-1f6feb?logo=ansible&logoColor=white)](#testing)
[![Ansible](https://img.shields.io/badge/Ansible-%3E%3D2.14-EE0000?logo=ansible&logoColor=white)](#requirements)
[![Architecture](https://img.shields.io/badge/architecture-amd64%20%7C%20arm64-blue)](#requirements)
[![VictoriaMetrics](https://img.shields.io/badge/default%20version-1.158.0-43a047?logo=victoriametrics&logoColor=white)](#)

An Ansible role for installing and configuring [VictoriaMetrics](https://victoriametrics.com/) **Single-Node** as a systemd service. The role installs the official Linux release binary, creates a dedicated unprivileged service account, configures persistent storage, and manages the service through systemd.

This role deploys **VictoriaMetrics Single-Node only**. It does not install or configure VictoriaMetrics Cluster components (`vminsert`, `vmselect`, or `vmstorage`).

> **Release cadence:** VictoriaMetrics ships new releases frequently. The role pins a default `victoriametrics_version`; check the [official releases page](https://github.com/VictoriaMetrics/VictoriaMetrics/releases) periodically or override the version explicitly in your playbook.

## Features

- Installs the official VictoriaMetrics Linux release archive.
- Automatically maps `x86_64` to `amd64` and `aarch64` to `arm64`.
- Supports optional archive checksum verification through Ansible `get_url`.
- Uses an installed-version marker to detect the selected release and architecture and supports binary upgrades and rollbacks.
- Runs VictoriaMetrics as the unprivileged `victoriametrics` system user.
- Configures persistent storage, retention, HTTP listen address, and port.
- Uses the SUSE-specific systemd environment-file location (`/etc/sysconfig/victoriametrics`) on SUSE-family systems; other supported distributions use `/etc/default/victoriametrics`.
- Manages the systemd unit, restart behaviour, and security settings.
- Supports optional native HTTPS using externally provisioned TLS certificates.
- Supports optional HTTP Basic Authentication with the password stored in a protected file.
- Validates that Basic Authentication is not accidentally exposed over unencrypted, non-loopback HTTP.
- Supports optional memory, storage, query, and deduplication tuning flags.
- Supports additional validated VictoriaMetrics command-line flags.
- Supports configurable systemd resource limits, including an optional cgroup memory limit.
- Includes Molecule coverage for installation, idempotence, configuration changes, version rollback, TLS, Basic Authentication, file permissions, and runtime properties.

## Requirements

- Ansible 2.14 or newer.
- A systemd-based Linux target host.
- `root` or sudo privileges on the target host (`become: true`).
- Outbound HTTPS access from the target host to download the official release archive from GitHub.
- Supported CPU architecture: `x86_64` (`amd64`) or `aarch64` (`arm64`).

## Supported platforms

The following platforms are exercised by the GitHub Actions CI workflow:

| Platform | Release / codename | Architecture | CI coverage |
|---|---|---|---|
| Ubuntu | 22.04 | x86_64 | Molecule |
| Ubuntu | 24.04 | x86_64 | Molecule |
| Debian | 12 (bookworm) | x86_64 | Molecule |
| Debian | 13 (trixie) | x86_64 | Molecule |
| Rocky Linux | 8 | x86_64 | Molecule |
| Rocky Linux | 9 | x86_64 | Molecule |
| openSUSE Leap | 16.x | x86_64 | Molecule (Docker) |
| Debian | 12 (bookworm) | aarch64 | Native ARM64 Molecule |
| SUSE Linux Enterprise Server | 15 SP7 (SLE BCI image) | x86_64 | Dedicated Molecule scenario (Docker) |

The role metadata declares the supported platform families. Rocky Linux is used as the CI representative for Enterprise Linux 8 and 9. Other compatible Enterprise Linux distributions may work, but are not tested as separate CI jobs.

**SLES test scope:** the SLES 15 SP7 job runs the role in a SUSE Base Container Image (BCI) based on SLES 15 SP7. This is a container integration test, not a test on a registered SLES virtual machine and not a SUSE certification. Environments that depend on subscription-only repositories, a registered SLES host, or full VM/kernel behaviour should be validated separately on the target SLES installation.

## Installation

After the role has been imported into Ansible Galaxy, install it with:

```bash
ansible-galaxy role install halif.victoriametrics
```

Alternatively, add it to `requirements.yml`:

```yaml
---
roles:
  - name: halif.victoriametrics
```

Then install the dependencies:

```bash
ansible-galaxy install -r requirements.yml
```

## Basic usage

The following playbook installs VictoriaMetrics using the role defaults:

```yaml
---
- name: Install VictoriaMetrics Single-Node
  hosts: monitoring_servers
  become: true
  roles:
    - role: halif.victoriametrics
```

Example inventory:

```ini
[monitoring_servers]
vm01.example.com
```

By default, VictoriaMetrics listens on port `8428`. An empty `victoriametrics_http_address` means that it listens on all available interfaces. Restrict network access with host firewall rules, security groups, or a trusted reverse proxy.

Check the health endpoint after installation:

```bash
curl --fail http://127.0.0.1:8428/health
```

Prometheus or vmagent can send samples using the VictoriaMetrics Prometheus-compatible write endpoint:

```yaml
remote_write:
  - url: "http://vm01.example.com:8428/api/v1/write"
```

## Role variables

See [`defaults/main.yml`](defaults/main.yml) for the complete and authoritative list of defaults.

### Installation and storage

| Variable | Default | Description |
|---|---|---|
| `victoriametrics_version` | `1.158.0` | VictoriaMetrics release version, without the leading `v`. |
| `victoriametrics_architecture` | Auto-detected | Release architecture (`amd64` or `arm64`). |
| `victoriametrics_checksum` | `""` | Optional archive checksum in Ansible `get_url` format, for example `sha256:<digest>`. |
| `victoriametrics_download_dir` | `/var/cache/victoriametrics` | Directory used to store downloaded release archives. |
| `victoriametrics_install_dir` | `/opt/victoriametrics` | Installation directory. |
| `victoriametrics_storage_dir` | `/var/lib/victoriametrics` | Persistent time-series storage directory. |
| `victoriametrics_config_dir` | `/etc/victoriametrics` | Directory used for protected configuration files, including the Basic Auth password file. |
| `victoriametrics_system_username` | `victoriametrics` | Dedicated service user. |
| `victoriametrics_system_groupname` | `victoriametrics` | Dedicated service group. |

The role records the installed version and architecture in `.victoriametrics-version`. The marker is used to determine whether the binary must be installed or replaced. A previously downloaded archive can be reused when switching back to a version that is still cached.

The binary and installation directory are owned by `root`. The service account receives write access to the configured storage directory.

### Core runtime settings

| Variable | Default | Description |
|---|---|---|
| `victoriametrics_http_address` | `""` | HTTP bind address. Empty means all interfaces. |
| `victoriametrics_http_port` | `"8428"` | HTTP listen port. |
| `victoriametrics_health_check_host` | Derived | Host used by the post-start health check. |
| `victoriametrics_health_check_scheme` | Derived | `http` or `https`, depending on TLS configuration. |
| `victoriametrics_retention_period` | `12` | Data retention period. A bare number is interpreted as months. |
| `victoriametrics_selfscrape_interval` | `10s` | Interval for VictoriaMetrics self-scraping. |
| `victoriametrics_memory_allowed_percent` | `5` | Value passed to `-memory.allowedPercent`; retained for backwards compatibility. |

Choose the retention period and memory settings according to the expected ingestion rate, query workload, storage capacity, and available RAM.

### Optional resource tuning

The following settings are empty by default, so their corresponding flags are omitted unless configured:

| Variable | Default | VictoriaMetrics flag |
|---|---|---|
| `victoriametrics_memory_allowed_bytes` | `""` | `-memory.allowedBytes` |
| `victoriametrics_storage_min_free_disk_space_bytes` | `""` | `-storage.minFreeDiskSpaceBytes` |
| `victoriametrics_search_max_memory_per_query` | `""` | `-search.maxMemoryPerQuery` |
| `victoriametrics_dedup_min_scrape_interval` | `""` | `-dedup.minScrapeInterval` |

Example:

```yaml
victoriametrics_memory_allowed_bytes: "4GiB"
victoriametrics_storage_min_free_disk_space_bytes: "10GiB"
victoriametrics_search_max_memory_per_query: "1GiB"
victoriametrics_dedup_min_scrape_interval: "15s"
```

When `victoriametrics_memory_allowed_bytes` is set, it takes precedence over `victoriametrics_memory_allowed_percent`.

**Important:** `-memory.allowedBytes` limits memory used by VictoriaMetrics internal caches. It is not a hard limit on total process memory. Use `victoriametrics_systemd_memory_max` for an optional systemd cgroup limit, and size it carefully for the workload.

### Additional command-line flags

Additional flags can be passed as a list of individual command-line tokens:

```yaml
victoriametrics_extra_flags:
  - "-http.header.frameOptions=DENY"
  - "-http.pathPrefix=/metrics"
```

Each list item must be a single token and must not contain whitespace or quoting. Flags already managed by the role are rejected to avoid duplicate or conflicting settings. Check the VictoriaMetrics documentation before adding an extra flag.

## HTTP security

Native HTTPS and HTTP Basic Authentication are optional. Both are disabled by default to preserve the behaviour of existing deployments.

### Native HTTPS

The role uses externally provisioned certificates. It does not issue, renew, or rotate certificates.

Provision the certificate and private key with your PKI, ACME client, or certificate-management tooling, then configure:

```yaml
victoriametrics_tls_enabled: true
victoriametrics_tls_cert_file: "/etc/ssl/victoriametrics/fullchain.pem"
victoriametrics_tls_key_file: "/etc/ssl/victoriametrics/privkey.pem"
victoriametrics_tls_validate_certs: true
```

The certificate and private key must exist and be readable by the `victoriametrics` service user. The role checks their presence and access before starting the service.

The health check validates the certificate by default. Set `victoriametrics_health_check_host` to a hostname or IP address included in the certificate's Subject Alternative Name (SAN). Keep `victoriametrics_tls_validate_certs: true` in production; disabling validation should be limited to isolated testing environments.

### HTTP Basic Authentication

Basic Authentication is disabled by default. To enable it, store the password in Ansible Vault and reference the vaulted variable:

```yaml
victoriametrics_http_auth_enabled: true
victoriametrics_http_auth_username: "metrics-writer"
victoriametrics_http_auth_password: "{{ vault_victoriametrics_http_password }}"
```

The role writes the password to `victoriametrics_http_auth_password_file`, which defaults to:

```text
/etc/victoriametrics/http-auth-password
```

The file is owned by `root:victoriametrics` with mode `0640`. The password is not placed in the systemd environment file or process command line. Ansible task output and diffs for the secret are suppressed.

Basic Authentication over plain HTTP is unsafe on untrusted networks because credentials are not encrypted in transit. By default, the role requires native TLS or a loopback listener (`127.0.0.1`, `localhost`, or `[::1]`). If TLS is terminated by a trusted reverse proxy, set `victoriametrics_http_auth_allow_insecure: true` explicitly and bind VictoriaMetrics to a trusted/private interface that is not directly reachable by untrusted clients.

The `/health` endpoint is intentionally available for health checks. Use a protected API endpoint when verifying Basic Authentication.

### Example: TLS and Basic Authentication

A secure deployment can be configured as follows:

```yaml
---
- name: Deploy secured VictoriaMetrics
  hosts: monitoring_servers
  become: true
  vars:
    victoriametrics_tls_enabled: true
    victoriametrics_tls_cert_file: "/etc/ssl/victoriametrics/fullchain.pem"
    victoriametrics_tls_key_file: "/etc/ssl/victoriametrics/privkey.pem"
    victoriametrics_tls_validate_certs: true

    victoriametrics_http_auth_enabled: true
    victoriametrics_http_auth_username: "metrics-writer"
    victoriametrics_http_auth_password: "{{ vault_victoriametrics_http_password }}"

  roles:
    - role: halif.victoriametrics
```

The private key and certificate must be provisioned before the role runs. Keep the password in an encrypted Ansible Vault file; do not commit plaintext credentials or private keys to the repository.

### Using Basic Authentication with Prometheus remote_write

When Basic Authentication is enabled, configure Prometheus with matching credentials. For example:

```yaml
remote_write:
  - url: "https://vm01.example.com:8428/api/v1/write"
    basic_auth:
      username: "metrics-writer"
      password_file: "/etc/prometheus/secrets/victoriametrics-password"
    tls_config:
      ca_file: "/etc/prometheus/certs/victoriametrics-ca.pem"
```

Use a CA file appropriate for the certificate presented by VictoriaMetrics. Do not disable TLS verification in production.

## systemd resource controls

The role provides the following systemd settings:

| Variable | Default | Description |
|---|---|---|
| `victoriametrics_systemd_limit_nofile` | `65536` | Maximum number of open file descriptors. |
| `victoriametrics_systemd_restart_sec` | `5s` | Delay before systemd restarts the service. |
| `victoriametrics_systemd_timeout_stop_sec` | `60s` | Time allowed for a graceful stop. |
| `victoriametrics_systemd_memory_max` | `""` | Optional hard cgroup memory limit; empty leaves the limit unset. |

Example:

```yaml
victoriametrics_systemd_limit_nofile: 65536
victoriametrics_systemd_restart_sec: "5s"
victoriametrics_systemd_timeout_stop_sec: "60s"
# Optional. Set only after sizing for the actual workload.
victoriametrics_systemd_memory_max: "8G"
```

An inappropriately low `MemoryMax` can cause systemd to terminate VictoriaMetrics under load. It is unset by default.

## Checksum verification

The checksum is optional to preserve compatibility with existing playbooks. For production deployments, obtain the SHA-256 digest for the exact architecture-specific archive from the checksum asset attached to the official [VictoriaMetrics release](https://github.com/VictoriaMetrics/VictoriaMetrics/releases), then configure:

```yaml
victoriametrics_checksum: "sha256:<64-character-hex-digest>"
```

The role passes this value to Ansible `get_url` checksum validation.

## Testing

The GitHub Actions workflow runs 10 independent jobs:

1. One Lint job with `yamllint` and `ansible-lint`.
2. Seven x86_64 Molecule jobs: Ubuntu 22.04/24.04, Debian 12/13, Rocky Linux 8/9, and openSUSE Leap 16.x.
3. One native ARM64 Molecule job using Debian 12 on a GitHub-hosted ARM64 runner.
4. One dedicated SLES 15 SP7 BCI Molecule job using Docker.

The regular Linux Molecule jobs run the shared scenario, including installation, idempotence, configuration changes, version rollback/restoration, and verification of service state, HTTPS, Basic Authentication, file permissions, version marker, process ownership, and runtime flags. The SLES scenario reuses the shared role tests and additionally checks the SLES environment. Its result should be interpreted within the BCI container test scope described above.

Install local test dependencies:

```bash
python -m pip install ansible molecule "molecule-plugins[docker]" docker yamllint ansible-lint
```

Run the default local scenario (Ubuntu 22.04):

```bash
molecule test
```

Run the Debian 13 scenario:

```bash
VM_TEST_PLATFORM=debian13-victoriametrics \
VM_TEST_IMAGE=geerlingguy/docker-debian13-ansible:latest \
VM_TEST_INIT=/sbin/init \
molecule test
```

Run the Rocky Linux 9 scenario:

```bash
VM_TEST_PLATFORM=rockylinux9-victoriametrics \
VM_TEST_IMAGE=geerlingguy/docker-rockylinux9-ansible:latest \
VM_TEST_INIT=/usr/sbin/init \
molecule test
```

Run the dedicated SLES 15 SP7 BCI scenario with Docker:

```bash
ansible-galaxy collection install -r molecule/sles15sp7/requirements.yml
docker pull registry.suse.com/bci/python:3.11
molecule test --scenario-name sles15sp7
```

The openSUSE Leap 16.x entry is part of the CI matrix and uses Docker. The ARM64 CI job uses a native ARM64 runner. To run the ARM64 scenario locally, use an ARM64 host; an x86_64 emulation run is not equivalent to the native architecture check.

The rollback test validates the Ansible installation and version-marker path. It does not ingest production time-series data before downgrading and does not guarantee that downgrading a production data directory is safe. Review the VictoriaMetrics release notes for storage-format compatibility before a production downgrade.

## Releases and Ansible Galaxy

Releases and Ansible Galaxy imports are performed manually. The CI workflow does not publish releases or import the role into Galaxy.

Before publishing:

1. Merge the reviewed changes into `master`.
2. Confirm that the CI workflow is successful on `master`.
3. Update the role version/tag according to the project's release history and Semantic Versioning.
4. Create the GitHub Release and import/update the role in Ansible Galaxy manually.

## License

MIT

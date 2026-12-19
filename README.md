# Ansible role: VictoriaMetrics

An Ansible role for installing and configuring **VictoriaMetrics Single-Node** as a systemd service.

## Requirements

- Ansible 2.14 or newer.
- A systemd-based target host.
- Supported operating systems: Ubuntu 22.04/24.04, Debian 11/12, and RHEL/Rocky/AlmaLinux 8/9.
- Supported CPU architectures: `x86_64` (amd64) and `aarch64` (arm64).
- Internet access from the target host to download the official release archive from GitHub.

## Role variables

| Variable | Default | Description |
|---|---|---|
| `victoriametrics_version` | `1.158.0` | Release version, without the leading `v`. |
| `victoriametrics_architecture` | auto-detected | Release architecture: `amd64` or `arm64`. |
| `victoriametrics_checksum` | `""` | Optional checksum in `sha256:<hex>` format. |
| `victoriametrics_download_dir` | `/var/cache/victoriametrics` | Directory for downloaded release archives. |
| `victoriametrics_storage_dir` | `/var/lib/victoriametrics` | Persistent data directory. |
| `victoriametrics_install_dir` | `/opt/victoriametrics` | Directory containing the executable. |
| `victoriametrics_system_username` | `victoriametrics` | Unprivileged service account. |
| `victoriametrics_system_groupname` | `victoriametrics` | Service group. |
| `victoriametrics_http_address` | `""` | Bind address; empty means all interfaces. |
| `victoriametrics_http_port` | `"8428"` | HTTP listen port. |
| `victoriametrics_retention_period` | `12` | Retention period; a bare number means months. |
| `victoriametrics_selfscrape_interval` | `10s` | Self-scrape interval. |
| `victoriametrics_memory_allowed_percent` | `5` | Value passed to `-memory.allowedPercent`. |
| `victoriametrics_health_check_host` | derived from bind address | Address used for the post-start health check. |

The role intentionally keeps the existing `5` percent memory setting for backwards compatibility. Set this variable according to the memory available to the VictoriaMetrics process and your workload.

### Checksum verification

The checksum is optional so that existing playbooks continue to work without changes. For production use, obtain the SHA-256 digest for the matching archive from the `*_checksums.txt` asset attached to the official [VictoriaMetrics release](https://github.com/VictoriaMetrics/VictoriaMetrics/releases), then set:

```yaml
victoriametrics_checksum: "sha256:<64-character-hex-digest>"
```

The role passes this value to Ansible's `get_url` checksum validation.

## Example playbook

```yaml
---
- name: Install VictoriaMetrics
  hosts: monitoring_servers
  become: true
  roles:
    - role: halif.victoriametrics
      vars:
        victoriametrics_version: "1.158.0"
        victoriametrics_retention_period: 6
        victoriametrics_http_port: "8428"
```

VictoriaMetrics will be available at `http://<server-ip>:8428`. Prometheus or vmagent can write metrics to:

```yaml
remote_write:
  - url: "http://<server-ip>:8428/api/v1/write"
```

## Installation behavior

- The official archive is selected automatically for `amd64` or `arm64`.
- The archive is downloaded to `victoriametrics_download_dir`.
- A version marker records the installed version and architecture. This allows upgrades and downgrades, including switching back to a version whose archive is already cached.
- The executable and installation directory are owned by root; only the storage directory is writable by the VictoriaMetrics service account.
- Changes to the binary, environment file, or systemd unit trigger a service restart.
- The systemd unit enables filesystem and privilege hardening while allowing writes to `victoriametrics_storage_dir`.
- The role waits for the configured HTTP port and verifies `/health` after startup.

Storage and installation paths must be absolute and must not contain whitespace because the systemd environment file expands the command-line arguments as separate words.

## Testing

Install the test dependencies:

```bash
python -m pip install ansible molecule "molecule-plugins[docker]" docker
```

Run the default Ubuntu 22.04 scenario:

```bash
molecule test
```

Run the Rocky Linux 9 scenario locally:

```bash
VM_TEST_PLATFORM=rockylinux9-victoriametrics \
VM_TEST_IMAGE=geerlingguy/docker-rockylinux9-ansible:latest \
VM_TEST_INIT=/usr/sbin/init \
molecule test
```

GitHub Actions runs lint first, then starts one independent Molecule job per distribution using a matrix. `fail-fast: false` ensures that a failure on one distribution does not cancel the other distribution's test.

## License

MIT

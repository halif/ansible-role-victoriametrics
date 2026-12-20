# ansible-role-victoriametrics

Ansible role for installing and configuring [VictoriaMetrics](https://victoriametrics.com/) — a fast, cost-effective, Prometheus-compatible time series database, running as a single-node binary managed via systemd.

> **Release cadence:** VictoriaMetrics ships new releases frequently. The role pins a default `victoriametrics_version`; check the [official releases page](https://github.com/VictoriaMetrics/VictoriaMetrics/releases) periodically or override the version explicitly in your playbook.

## Requirements

- Ansible >= 2.14
- Target OS: Ubuntu 22.04/24.04, Debian 11/12, RHEL/Rocky/Alma 8/9 (systemd)
- Internet access on the target host to download the release archive from GitHub

## Role variables

See [`defaults/main.yml`](defaults/main.yml) for the complete list.

| Variable | Default | Description |
|---|---|---|
| `victoriametrics_version` | `1.158.0` | VictoriaMetrics release to install |
| `victoriametrics_architecture` | Auto-detected | Maps `x86_64` to `amd64` and `aarch64` to `arm64` |
| `victoriametrics_checksum` | `""` | Optional archive checksum in Ansible `get_url` format |
| `victoriametrics_http_address` | `""` | Bind address; empty means all interfaces |
| `victoriametrics_http_port` | `"8428"` | HTTP port |
| `victoriametrics_storage_dir` | `/var/lib/victoriametrics` | Persistent time-series storage directory |
| `victoriametrics_retention_period` | `12` | Retention in months when specified as a bare number |
| `victoriametrics_selfscrape_interval` | `"10s"` | Self-scrape interval |
| `victoriametrics_memory_allowed_percent` | `5` | `-memory.allowedPercent` flag |

## Example playbook

```yaml
- hosts: monitoring_servers
  become: true
  roles:
    - role: halif.victoriametrics
      vars:
        victoriametrics_retention_period: 6
        victoriametrics_http_port: "8428"
```

After the role runs, VictoriaMetrics is reachable at `http://<server-ip>:8428`. Point Prometheus (or vmagent) at it with:

```yaml
remote_write:
  - url: "http://<server-ip>:8428/api/v1/write"
```

## Testing

The GitHub Actions workflow runs lint checks and then starts two independent Molecule matrix jobs: Ubuntu 22.04 and Rocky Linux 9. Each job tests only its own container. `fail-fast: false` ensures that a failure on one platform does not cancel the other platform's result.

The default Molecule scenario checks:

1. Fresh installation and service startup.
2. Idempotence on a second converge.
3. Runtime HTTP port reconfiguration (`8429` -> `8430` -> `8429`).
4. Release rollback to `1.157.0` and restoration to the role's configured default release.
5. The health endpoint, custom storage directory ownership and permissions, binary ownership, version marker, and non-root service process.

Install test dependencies:

```bash
python -m pip install ansible molecule "molecule-plugins[docker]" docker
```

Run against Ubuntu 22.04 (the local default):

```bash
molecule test
```

Run against Rocky Linux 9:

```bash
VM_TEST_PLATFORM=rockylinux9-victoriametrics \
VM_TEST_IMAGE=geerlingguy/docker-rockylinux9-ansible:latest \
VM_TEST_INIT=/usr/sbin/init \
molecule test
```

> **Rollback-test scope:** the Molecule rollback test does not ingest time-series data before switching versions. It validates the Ansible installation and version-marker rollback path; it does not claim that downgrading an existing production data directory is safe. Review VictoriaMetrics release notes for storage-format compatibility before a production downgrade.

## License

MIT

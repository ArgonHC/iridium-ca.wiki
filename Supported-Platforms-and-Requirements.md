# Supported Platforms and Requirements

## Operating systems

| Distribution | Versions | Notes |
|---|---|---|
| Debian | 12, 13 | reference platform |
| Ubuntu Server LTS | 22.04, 24.04 | 22.04: no auto-unseal (systemd 249) |
| Red Hat Enterprise Linux | 9, 10 | SELinux enforcing supported |
| Rocky Linux, AlmaLinux | 9, 10 | as RHEL |
| CentOS Stream | 9, 10 | as RHEL |
| openSUSE Leap, SLES | 15 SP6 and newer | the installer adds `openssl-3` |

Architectures: **amd64** and **arm64** (including Raspberry Pi 4/5 with a 64-bit OS). Physical servers, virtual machines and LXC containers (e.g. Proxmox) are supported.

Other systemd-based distributions usually work with `install.sh --force`, but are not tested.

## Hardware

| | Minimum | Recommended |
|---|---|---|
| CPU | 1 core | 2 cores |
| RAM | 512 MB | 1 GB |
| Disk | 2 GB free | 10 GB (backups are kept 14 days) |

Iridium itself uses about 30–80 MB of RAM.

## Software and network

- **systemd 247** or newer (250+ for encrypted secrets and auto-unseal)
- **OpenSSL 3** — only to verify release signatures during installation and updates (installed automatically)
- a **DNS name** for the CA, e.g. `pki.example.internal` — it ends up in every certificate and cannot be changed later
- a synchronised clock (NTP)
- ports: **8443/tcp** web UI and API, **9443/tcp** ACME, **80/tcp** CA certificates, CRLs and SSH CA files
- a current browser (Firefox, Chrome, Edge, Safari)

No database server, Docker, web server or language runtime is needed.

## Check a machine before installing

```bash
curl -fLO https://raw.githubusercontent.com/ArgonHC/iridium-ca/main/scripts/install.sh
bash install.sh --check-only
```

The check works without root and reports the distribution, systemd version, memory, disk space, OpenSSL, SELinux, clock, free ports, firewall and container sandboxing.

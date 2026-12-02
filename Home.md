<p align="center"><img src="https://raw.githubusercontent.com/ArgonHC/iridium-ca/main/docs/assets/iridium-icon.svg" alt="Iridium" width="96"></p>

# Iridium Wiki

**Iridium is a self-hosted private certificate authority for internal infrastructure.** It issues, renews and revokes X.509 certificates for internal services and SSH certificates for servers and users — through a web UI, a REST API or ACME. It runs as a single Go binary on Debian, Ubuntu, RHEL, Rocky Linux, AlmaLinux, CentOS Stream, openSUSE and SLES.

This wiki answers the questions people ask most often and points to the detailed guides in the repository.

## Start here

| I want to … | Read |
|---|---|
| understand what a private CA does | [[Concepts]] |
| check whether my server is suitable | [[Supported Platforms and Requirements]] |
| install Iridium and issue my first certificate | [[Quick Start]] |
| stop browser warnings on my computers and phones | [[Trusting the Root CA]] |
| renew certificates automatically | [[ACME Clients]] |
| log in to servers with SSH certificates | [[SSH Certificates]] |
| use certificates with Windows and Active Directory | [[Windows and Active Directory]] |
| put certificates on a NAS, router or hypervisor | [[Appliances and NAS]] |
| harden the server Iridium runs on | [[Host Security]] |
| be ready for a disaster | [[Backup and Disaster Recovery]] |
| update Iridium | [[Installation and Updates]] |
| fix a problem | [[Troubleshooting]] · [[FAQ]] |

## Detailed documentation (in the repository)

- [Installation and operations guide](https://github.com/ArgonHC/iridium-ca/blob/main/docs/INSTALL.md)
- [SSH certificates step by step](https://github.com/ArgonHC/iridium-ca/blob/main/docs/SSH.md)
- [Enterprise guide](https://github.com/ArgonHC/iridium-ca/blob/main/docs/ENTERPRISE.md) — Windows, AD, users, databases, VPN, 802.1X, Kubernetes
- [Hardening the host](https://github.com/ArgonHC/iridium-ca/blob/main/docs/HARDENING.md)
- [REST API](https://github.com/ArgonHC/iridium-ca/blob/main/docs/API.md)
- [Security model](https://github.com/ArgonHC/iridium-ca/blob/main/SECURITY.md) · [Architecture](https://github.com/ArgonHC/iridium-ca/blob/main/docs/architecture.md)
- [Changelog](https://github.com/ArgonHC/iridium-ca/blob/main/CHANGELOG.md) · [Releases](https://github.com/ArgonHC/iridium-ca/releases)

> The repository documentation always matches the code of the current release. If this wiki and a document in the repository disagree, the repository is right.

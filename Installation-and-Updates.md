# Installation and Updates

## Installation options

| Option | Command | When |
|---|---|---|
| Download the latest release | `sudo bash install.sh --pki-host pki.example.internal` | normal case |
| Specific release | `sudo bash install.sh --version v0.3.1 …` | pin a version |
| Extracted release archive | `sudo ./install.sh` inside the archive folder | offline transfer |
| Self-built binary | `sudo bash install.sh --binary ./iridium` | from source |

Useful options: `--check-only` (requirements only), `--open-firewall` (open ports in firewalld/ufw), `--non-interactive`, `--no-host-check`. Full list: [INSTALL.md, section 3](https://github.com/ArgonHC/iridium-ca/blob/main/docs/INSTALL.md#3-install-iridium).

Every release archive is listed in `SHA256SUMS`, which is signed with the project's Ed25519 release key. `install.sh` and `update.sh` refuse releases whose signature does not verify.

## Updating

```bash
sudo /opt/iridium/update.sh                    # latest release
sudo /opt/iridium/update.sh --version v0.3.1   # specific release
sudo /opt/iridium/update.sh --rollback         # back to the previous release
```

The updater verifies the signature, takes a backup, migrates the data, starts the new version, checks its health and **rolls back automatically** if something fails. After an update Iridium is sealed again (unless auto-unseal is enabled).

## Update notifications

Iridium asks GitHub once a day for the latest release. Super admins then see **"Update available! vX.Y.Z"** at the top of every page; *System settings › Updates* shows the exact command and a *Check now* button. The same information is available as `sudo iridium update-check`, as the Prometheus metric `iridium_update_available` and as a notification (e-mail or webhook).

Only one HTTPS GET request per day is sent to `api.github.com`. Disable it on air-gapped hosts in `/etc/iridium/iridium.toml`:

```toml
[updates]
check = false
```

Iridium never updates itself — you decide when to run `update.sh`.

## Version history

See the [changelog](https://github.com/ArgonHC/iridium-ca/blob/main/CHANGELOG.md) and the [releases](https://github.com/ArgonHC/iridium-ca/releases).

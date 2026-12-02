# Backup and Disaster Recovery

## What you need to recover a CA

| Item | Where | Why |
|---|---|---|
| **A backup** | `/var/backups/iridium/iridium-<timestamp>-daily.tar.gz`, ideally a copy off the host | contains the whole database (CAs, certificates, users, ACME accounts, audit log) and the configuration |
| **The unseal passphrase** | your password manager | unseals the CA after every start |
| **The recovery key** | printed once by the setup wizard — store it offline | replaces the passphrase if it is lost; restores backups |
| **The same DNS name** (`pki_host`) | DNS | it is written into every certificate (CRL and CA addresses) |

CA keys inside a backup are encrypted. Without the passphrase or the recovery key nobody — including you — can use them.

## Backups

- Written **every day** at `backup.hour` (default 03:00), the last 14 are kept (`backup.keep`).
- **Copy them off the host:** *System settings › Remote backup copy* (WebDAV: Nextcloud, Synology/QNAP NAS, Hetzner Storage Box), or include `/var/backups/iridium` in your backup system (e.g. `rsync`).
- The dashboard, `iridium doctor` and the *backup* notification warn when the last remote copy is older than 48 hours.
- By hand:

  ```bash
  sudo iridium backup create
  sudo iridium backup list
  sudo iridium backup verify /var/backups/iridium/iridium-<timestamp>-daily.tar.gz
  ```

VM or container backups (e.g. Proxmox Backup Server) are an additional safety net. Protect them like the CA itself.

## Restore on the same machine

```bash
sudo systemctl stop iridium
sudo iridium backup restore /var/backups/iridium/iridium-<timestamp>-daily.tar.gz
sudo iridium migrate
sudo systemctl start iridium
```

The current data directory is moved aside to `/var/lib/iridium.pre-restore-<timestamp>`. Unseal in the web UI.

## Restore on a new machine

1. Install a supported Linux with the **same DNS name** (or repoint the DNS record).
2. `sudo ./install.sh --pki-host pki.example.internal --non-interactive`
3. Copy the backup over and restore — Iridium asks for the **unseal passphrase or the recovery key**:
   ```bash
   sudo iridium backup restore /root/iridium-<timestamp>-daily.tar.gz
   sudo iridium migrate
   sudo systemctl enable --now iridium
   ```
4. Unseal in the web UI, run `sudo iridium doctor`, re-enable auto-unseal if you used it.

Full details: [INSTALL.md, section 14](https://github.com/ArgonHC/iridium-ca/blob/main/docs/INSTALL.md#14-backup-and-restore).

## Test it

A backup you never restored is a hope, not a backup. Once a year, restore into a test VM on an isolated network and check that you can unseal and see your certificates.

## Lost passphrase or second factor

- **Unseal passphrase lost:** unseal with the recovery key (the unseal page accepts both), then *System settings › Change unseal passphrase* with the recovery key as "current passphrase".
- **TOTP device lost:** sign in with a recovery code, or on the server: `sudo systemctl stop iridium && sudo iridium user reset-2fa <name> && sudo systemctl start iridium`.
- **Passphrase and recovery key both lost:** the CA keys cannot be recovered. Create a new CA and replace the root on all clients.

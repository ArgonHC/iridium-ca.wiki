# Troubleshooting

**First steps for every problem:**

```bash
sudo iridium doctor                  # checks configuration, keys, listeners, backups
journalctl -u iridium -n 50          # service log
systemctl status iridium
```

The full list is in [INSTALL.md, section 18](https://github.com/ArgonHC/iridium-ca/blob/main/docs/INSTALL.md#18-troubleshooting).

## Installation and updates

| Symptom | Cause and fix |
|---|---|
| `install.sh`: "no published release found" | A tag alone is not a release. The *Release* workflow on GitHub must have finished and attached the archives. |
| `update.sh`: download failed, HTTP 404 | The release exists but has no archives yet: the *Release* workflow is still running or failed (GitHub › Actions › Release). Wait or re-run it, then try again. |
| "the signature of SHA256SUMS is INVALID" | Do not install. The download was modified or the release was not built by the official workflow. |
| `status=226/NAMESPACE` in an LXC container | The container cannot use systemd sandboxing. The installer adds a relaxed drop-in; better: `pct set <CTID> --features nesting=1` and reboot the container. |
| `status=203/EXEC` on RHEL/Rocky/AlmaLinux/SUSE | Wrong SELinux label: `sudo restorecon -Rv /opt/iridium` (or run `install.sh` again). |
| Web UI not reachable on RHEL/SUSE | firewalld blocks the ports: `sudo firewall-cmd --list-ports`; open 8443, 9443 and 80 ([INSTALL.md, section 7](https://github.com/ArgonHC/iridium-ca/blob/main/docs/INSTALL.md#7-firewall)). |
| `status=78` / "not initialised" | Run `sudo iridium setup`, then start the service. |

## Daily use

| Symptom | Cause and fix |
|---|---|
| "Iridium is sealed" | After every restart: unseal in the web UI, or set up auto-unseal. |
| Browser warning on Iridium or another service | The device does not trust the root ([[Trusting the Root CA]]), or the name in the address bar is not in the certificate. Firefox — also the Flatpak on Bazzite — has its own trust store. |
| `ERR_SSL_PROTOCOL_ERROR` on a NAS | You opened `https://` on the device's HTTP port (QNAP: 8080). Use the HTTPS port. |
| Appliance: "invalid private key" | Use the device's preset (RSA key in PKCS#1 form). See [[Appliances and NAS]]. |
| Proxmox Backup Server: "client error (Connect)" when Proxmox VE connects | PBS now presents an Iridium certificate: install the Iridium root on the PVE nodes and update the fingerprint in *Datacenter › Storage › (PBS)* — or remove it so the CA is used. |
| Update banner does not appear | Only super admins see it; check *System settings › Updates › Check now* and that the server can reach `api.github.com`. |

## ACME

| Symptom | Cause and fix |
|---|---|
| TLS error when the client fetches the directory | The client host does not trust the root. certbot/Python: `REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt`. |
| HTTP-01 validation fails | Iridium must reach `http://<name>/.well-known/acme-challenge/…` on port 80. Use *ACME › Test reachability*. |
| `externalAccountRequired` | EAB values missing or the EAB key was already used — create a new one. |
| "name not allowed" | Add the domain to the directory's (and the tenant's) allowed domains. |

## SSH certificates

See the troubleshooting section of [SSH.md](https://github.com/ArgonHC/iridium-ca/blob/main/docs/SSH.md#troubleshooting): still asked for a password, "name is not a listed principal", expired certificates, all key logins failing, fingerprint questions.

## Still stuck?

Open an [issue](https://github.com/ArgonHC/iridium-ca/issues) with the output of `sudo iridium doctor` and the relevant log lines. Remove host names and keys you do not want to publish. Security problems: please report privately as described in [SECURITY.md](https://github.com/ArgonHC/iridium-ca/blob/main/SECURITY.md).

# Trusting the Root CA

Browsers and programs accept Iridium's certificates only if they trust its **root certificate**. You install it once per device.

The easiest way: **Certificate authorities › (root) › Trust this hierarchy** in the web UI. It offers installer scripts (Linux, Windows), an Apple profile, a Firefox policy and a QR code for phones — and shows the SHA-256 fingerprint to compare.

> Always compare the fingerprint the installer prints with the one shown in the web UI. Whoever controls your root certificate controls every HTTPS connection of that device.

## Quick reference

| System | Store | Command / place |
|---|---|---|
| Debian, Ubuntu, Proxmox VE/PBS | `/usr/local/share/ca-certificates/iridium-root.crt` | `sudo update-ca-certificates` |
| Fedora, Bazzite, RHEL, Rocky, AlmaLinux | `/etc/pki/ca-trust/source/anchors/` | `sudo update-ca-trust` |
| openSUSE, SLES | `/etc/pki/trust/anchors/` | `sudo update-ca-certificates` |
| Windows | *Local Computer › Trusted Root Certification Authorities* | installer script, or `certutil -addstore -f Root iridium-root.crt` |
| macOS | System keychain, *Always Trust* | open the `.mobileconfig` profile |
| iPhone, iPad | Settings › General › VPN & Device Management, then **Settings › General › About › Certificate Trust Settings** | download the profile via the QR code |
| Android | Settings › Security › Encryption & credentials › Install a certificate › CA certificate | download the `.crt` via the QR code |
| Firefox (incl. Flatpak) | its own store | the Firefox policy from the trust page, or *Settings › Privacy & Security › Certificates › Import* |

Example for Debian/Ubuntu:

```bash
sudo curl -fsSL http://pki.example.internal/ca/system/system-root.pem \
  -o /usr/local/share/ca-certificates/iridium-root.crt
openssl x509 -in /usr/local/share/ca-certificates/iridium-root.crt -noout -fingerprint -sha256
sudo update-ca-certificates
```

## Many computers

- **Active Directory:** Group Policy (*Public Key Policies › Trusted Root Certification Authorities*) or `certutil -dspublish -f iridium-root.cer RootCA`.
- **Intune:** *Trusted certificate* configuration profile.
- **Linux fleets:** Ansible example in [ENTERPRISE.md](https://github.com/ArgonHC/iridium-ca/blob/main/docs/ENTERPRISE.md#11-automation-with-ansible-and-the-api).

Details per platform: [INSTALL.md, section 6](https://github.com/ArgonHC/iridium-ca/blob/main/docs/INSTALL.md#6-trust-the-root-ca-on-your-clients).

## Programs with their own trust store

Java (keystore `cacerts`), Python `requests`/certbot (`REQUESTS_CA_BUNDLE`), Node.js (`NODE_EXTRA_CA_CERTS`), Docker registries (`/etc/docker/certs.d/<host>/ca.crt`) and some appliances keep their own list. Point them to the root PEM or import it there.

# Quick Start

From a fresh Linux server to your first trusted certificate in about 15 minutes. Details for every step: [INSTALL.md](https://github.com/ArgonHC/iridium-ca/blob/main/docs/INSTALL.md).

## 1. Decide on the name

Pick a DNS name for the CA, for example `pki.example.internal`, and create a DNS record (or a router/Pi-hole entry) pointing to the server. The name is written into every certificate and cannot be changed later. Avoid `.local` (reserved for mDNS); `home.arpa` is the official choice for home networks.

## 2. Install

```bash
curl -fLO https://raw.githubusercontent.com/ArgonHC/iridium-ca/main/scripts/install.sh
less install.sh                     # read it first
sudo bash install.sh --pki-host pki.example.internal
```

The installer detects your distribution, downloads the latest release, **verifies its signature**, creates the `iridium` system user and the hardened service, and starts the setup wizard.

## 3. Answer the setup wizard

| Question | Recommendation |
|---|---|
| Topology | **two-tier** (root + issuing CA); `offline-root` if the root key should never touch the server |
| Organisation name | your organisation, e.g. `Example Corp` — appears in the CA names |
| Super admin username and password | a personal account, 12+ characters |
| Unseal passphrase | 16+ characters; you type it after every restart |
| Root passphrase (two-tier) | 16+ characters, different; only needed to sign intermediate CAs and root CRLs |

At the end the wizard prints the **recovery key**. Print it or store it in your password manager — together with a backup it is the only way to recover the CA.

## 4. First login

Open `https://pki.example.internal:8443`. The browser warns once, because it does not trust your root yet. Sign in, scan the TOTP QR code with an authenticator app, and **unseal** with the unseal passphrase.

## 5. Trust the root on your computer

*Certificate authorities › (root) › Trust this hierarchy* offers installers for Linux, Windows, macOS, iPhone/iPad and Android, each with a fingerprint check. Details: [[Trusting the Root CA]]. Reload the page — the warning is gone.

## 6. Issue a certificate

First set the domains you issue for under *Tenant settings › Allowed domains* (e.g. `example.internal`) and, optionally, the organisation fields (O, OU, L, ST, C).

- **A server with an ACME client** (Proxmox, Caddy, certbot, Traefik, …): create an ACME directory under *ACME* and follow [[ACME Clients]].
- **An appliance** (NAS, router, printer): *Issue certificate*, choose the preset for your device, download and upload it in the device's web UI — see [[Appliances and NAS]].

## 7. Before you rely on it

- Configure a backup copy off the host (*System settings › Backups*) — [[Backup and Disaster Recovery]].
- Look at *Host security* and follow the recommendations — [[Host Security]].
- Create a notification rule for expiring certificates and new releases (*Notifications*).

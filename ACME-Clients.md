# ACME Clients

ACME lets servers request and renew certificates on their own, as with Let's Encrypt. Full reference: [INSTALL.md, section 9](https://github.com/ArgonHC/iridium-ca/blob/main/docs/INSTALL.md#9-acme-automatic-certificates).

## Prepare once

1. **ACME › New ACME directory**, e.g. name `Servers`, slug `servers`. Keep *Require External Account Binding* on.
2. Optional: restrict allowed domains and client networks.
3. **Create EAB key** per host and copy *key ID* and *HMAC key*. The page shows ready-made commands for many clients.
4. **Every client must trust the Iridium root** ([[Trusting the Root CA]]) — the directory is served over HTTPS.
5. For **HTTP-01**, Iridium must reach the client on **port 80** under the requested name.

Directory URL: `https://pki.example.internal:9443/acme/<tenant>/<directory>/directory`, e.g. `…/acme/system/servers/directory`.

## Clients

| Client | Key settings |
|---|---|
| **Proxmox VE 8.2+** | *Datacenter › ACME › Accounts › Add* → directory *Custom*, paste URL, EAB fields appear; then *Node › System › Certificates › ACME* |
| **Proxmox Backup Server** | `proxmox-backup-manager acme account register default … --directory <URL>` (account must be named `default` for the GUI) |
| **certbot** | `--server <URL> --eab-kid KID --eab-hmac-key HMAC`; if TLS fails: `REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt` |
| **acme.sh** | `--register-account --server <URL> --eab-kid KID --eab-hmac-key HMAC`, then `--issue --server <URL>` |
| **Caddy** | global options `acme_ca <URL>` and `acme_eab { key_id KID mac_key HMAC }` |
| **Traefik** | certificate resolver with `caServer: <URL>` and `eab: { kid, hmacEncoded }` |
| **Apache mod_md** | `MDCertificateAuthority <URL>`, `MDExternalAccountBinding KID HMAC` |
| **cert-manager** (Kubernetes) | `ClusterIssuer` with `server`, `caBundle`, `externalAccountBinding` — [ENTERPRISE.md](https://github.com/ArgonHC/iridium-ca/blob/main/docs/ENTERPRISE.md#8-kubernetes-with-cert-manager) |
| **win-acme**, **Posh-ACME** (Windows) | `--baseuri <URL> --eab-key-identifier KID --eab-key HMAC` / `Set-PAServer -DirectoryUrl <URL>` |

### Example: certbot with Nginx

```bash
certbot --nginx -d app.example.internal \
  --server https://pki.example.internal:9443/acme/system/servers/directory \
  --eab-kid KID --eab-hmac-key HMAC --agree-tos -m admin@example.internal
```

## Wildcards

Wildcard certificates (`*.example.internal`) need the **DNS-01** challenge. Enable it on the directory and make sure Iridium can resolve your zone (`acme.dns_resolvers` in `iridium.toml`).

## When something fails

- The **ACME** page shows *Recent problems* per directory: wrong EAB key, name not allowed, client network blocked, failed challenges — with a hint.
- **Test reachability** checks DNS and port 80 exactly as HTTP-01 validation sees them.
- `externalAccountRequired`: the client sent no EAB values, or the EAB key was already used. Create a new one.

## Renewal

Clients renew on their own (usually 30 days before expiry). Clients that support ACME Renewal Information (certbot 2.8+, lego, Caddy, Traefik, cert-manager) also renew early when you click *Ask the ACME client to renew* on a certificate.

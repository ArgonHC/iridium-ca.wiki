# Concepts

A short introduction for everyone who has not run a certificate authority before.

## Why a private CA?

Internal services — a hypervisor, a NAS, a wiki, an API, a database — should use TLS just like public websites. Public CAs such as Let's Encrypt only issue certificates for names that are publicly resolvable and verifiable. For internal names (`nas.home.arpa`, `db01.corp.example`) and internal IP addresses you need your own CA. Clients that trust your CA's root certificate then trust every certificate it issues.

## The hierarchy

```mermaid
flowchart TD
  R["Root CA<br/>(long-lived, rarely used, can be offline)"] --> I["Issuing (intermediate) CA<br/>signs everyday certificates"]
  I --> A["Server certificate<br/>nas.home.arpa"]
  I --> B["Server certificate<br/>pve01.home.arpa"]
  I --> C["User certificate<br/>Jane Doe"]
```

- **Root CA** — the trust anchor. You install its certificate once on every client ([[Trusting the Root CA]]). Iridium's default is a two-tier hierarchy: the root only signs the issuing CA, and can be kept offline.
- **Issuing CA** (intermediate) — signs the everyday certificates. If it is ever compromised, it can be replaced without touching the clients.
- **Leaf certificate** — what a server or user actually uses, valid for a limited time (397 days by default for TLS servers, 90 days with ACME).

## How a certificate is requested

| Way | When |
|---|---|
| **Web UI** | one-off certificates, appliances, users. Iridium can generate the key or sign a CSR. |
| **CSR** (certificate signing request) | the device creates its own key and gives you a CSR; the private key never leaves the device. |
| **ACME** | servers that renew automatically (certbot, Caddy, Traefik, Proxmox, cert-manager, …). See [[ACME Clients]]. |
| **REST API** | scripts and configuration management. |

## Revocation

A certificate that must no longer be trusted (key leaked, device lost) is **revoked**. Iridium publishes a signed revocation list (CRL) over HTTP; the CRL address is in every certificate.

## Sealing

Iridium keeps all CA keys encrypted. After every restart it is **sealed**: it cannot sign anything until an administrator **unseals** it with the unseal passphrase in the web UI — or until it unseals itself with *auto-unseal* bound to the machine's TPM. A stolen disk or backup is useless without the passphrase or the **recovery key**, which the setup wizard prints once.

## Tenants, profiles, roles

- **Tenant** — a separate area with its own CAs, users, ACME directories and allowed domains (e.g. one per department or customer). Most installations use only the built-in `system` tenant.
- **Profile** — rules for a kind of certificate: allowed key types, validity, names and usages (TLS server, Windows computer, user, …).
- **Roles** — super admin (everything), tenant admin, operator (issue and revoke), auditor (read only). Administrators must use TOTP two-factor authentication.

## SSH certificates

Separate from X.509: Iridium can sign SSH keys so servers trust one CA instead of many `authorized_keys` files. See [[SSH Certificates]].

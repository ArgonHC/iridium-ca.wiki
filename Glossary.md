# Glossary

| Term | Meaning |
|---|---|
| **ACME** | Automatic Certificate Management Environment (RFC 8555): protocol with which servers request and renew certificates on their own. |
| **ARI** | ACME Renewal Information (RFC 9773): the CA tells clients when to renew. |
| **Auto-unseal** | Iridium unlocks its keys at boot using a systemd credential, ideally bound to the TPM. |
| **CA** | Certificate authority: signs certificates. |
| **Certificate** | A public key plus identity information, signed by a CA. |
| **CRL** | Certificate revocation list: signed list of revoked certificates, published over HTTP. |
| **CSR** | Certificate signing request: created by a device together with its key; the CA signs it. |
| **DNS-01 / HTTP-01** | ACME challenges: prove control of a name via a DNS TXT record or a file on port 80. |
| **EAB** | External Account Binding: ACME clients must present a key you issued before they can register. |
| **EKU** | Extended key usage: what a certificate may be used for (server, client, e-mail, RDP, …). |
| **Endpoint** | A server whose presented certificate Iridium monitors. |
| **Fingerprint** | SHA-256 hash of a certificate or key, used to verify it by eye. |
| **Host CA / user CA** | SSH certificate authorities for servers and for people. |
| **Intermediate / issuing CA** | CA signed by the root that signs everyday certificates. |
| **known_hosts** | File in which SSH clients store trusted host keys; `@cert-authority` lines trust a host CA. |
| **Leaf certificate** | Certificate of a server, device or person (not a CA). |
| **mTLS** | Mutual TLS: the client also presents a certificate. |
| **PKCS#1 / PKCS#8** | Formats for private keys (`BEGIN RSA PRIVATE KEY` / `BEGIN PRIVATE KEY`). Some appliances accept only PKCS#1. |
| **PKCS#12 / PFX** | Password-protected file with key, certificate and chain, common on Windows. |
| **PEM / DER** | Text (Base64 with `-----BEGIN …-----`) and binary encoding of certificates. |
| **pki_host** | The DNS name of the Iridium server; part of every certificate. |
| **Principal** | SSH certificates: login names (user certificates) or server names (host certificates). |
| **Profile** | Rules for a kind of certificate in Iridium: key types, validity, names, usages. |
| **Recovery key** | Shown once at setup; replaces the unseal passphrase and restores backups. |
| **Root CA** | The top of the hierarchy; clients trust its certificate. |
| **SAN** | Subject alternative name: the DNS names, IPs, e-mail addresses or UPNs a certificate is valid for. |
| **Sealed / unsealed** | Sealed: CA keys locked, nothing can be signed. Unsealed after entering the passphrase. |
| **Subject** | Identity fields of a certificate: CN, O, OU, L, ST, C. |
| **Tenant** | Separate area in Iridium with its own CAs, users, ACME directories and allowed domains. |
| **TOTP** | Time-based one-time passwords for two-factor sign-in. |
| **UPN** | User principal name (`jane@corp.example.com`), used by Windows logon. |

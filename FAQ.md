# FAQ

## General

**Why not just use Let's Encrypt?**
Public CAs only issue certificates for publicly resolvable names they can verify from the internet. Internal names (`nas.home.arpa`, `db01.corp.example`), internal IP addresses, client certificates for users and SSH certificates need your own CA. Use both: Let's Encrypt for public services, Iridium for internal ones.

**Who is Iridium for?**
Organisations and teams that run their own infrastructure and want internal TLS, mTLS and SSH certificates without operating a full enterprise PKI suite.

**Is it free?**
Yes, Apache License 2.0.

**Has it been audited?**
Not yet. It uses Go's standard cryptography (no custom algorithms), is tested against OpenSSL, OpenSSH and common ACME clients, and documents its security model in [SECURITY.md](https://github.com/ArgonHC/iridium-ca/blob/main/SECURITY.md). Read it before relying on Iridium for critical systems.

## Installation

**Is there a Docker image?**
No, deliberately. Iridium is a single static binary with a hardened systemd unit; there is nothing a container would add, and the CA's security relies on the host's systemd sandbox and credentials. It runs fine in an LXC container or VM.

**Which database does it use? What about SQLite?**
Iridium stores its data in an embedded, journaled file store in `/var/lib/iridium` — no database server. A SQLite backend is planned. Note that you cannot issue certificates *for* SQLite: SQLite is a library that reads a local file and has no network connection that TLS could protect.

**Can it run without internet access?**
Yes. Install from a release archive copied to the machine (`./install.sh` inside the extracted folder) and set `[updates] check = false`. ACME, issuance and CRLs need only your internal network.

**Does it run on ARM / Raspberry Pi?**
Yes, arm64 builds are part of every release (64-bit OS required).

## Certificates

**How long are certificates valid?**
TLS server certificates 397 days by default (at most 825), ACME certificates 90 days, user certificates 365 days; all configurable per profile. Shorter is safer — ACME makes 90 days or less painless.

**Can I add organisation, city and country to certificates?**
Yes: *Tenant settings › Default certificate subject* (O, OU, L, ST, C), or per certificate under *Issue certificate › Subject and validity*.

**Does Iridium support wildcards?**
Yes, via the web UI and via ACME with the DNS-01 challenge.

**OCSP?**
Not yet; Iridium publishes CRLs, which every common client supports.

**Can I keep the root key offline?**
Yes, choose the `offline-root` topology. The root lives on an air-gapped machine (`iridium offline`) and only signs the issuing CA.

**HSM / smart card for the CA keys?**
Not yet (planned: PKCS#11). Keys are encrypted at rest and can be bound to the machine's TPM for auto-unseal.

## Windows

**Can Windows computers enrol automatically via Group Policy?**
No — Microsoft's auto-enrollment protocols and SCEP are not implemented. Use the web UI/API with import scripts, or ACME clients such as win-acme. See [[Windows and Active Directory]].

## SSH

**Do SSH certificates replace my SSH keys?**
No, they complement them: you keep your key pair; the certificate (signed by Iridium) tells servers that the key may log in. See [[SSH Certificates]].

**What is a principal?**
For user certificates: the login name on the server (what comes before the `@`). For host certificates: the server's names.

## Operations

**What happens after a reboot?**
Iridium starts sealed and cannot sign until someone unseals it in the web UI — unless auto-unseal is set up. Certificates already issued, CRLs and the web pages keep working.

**How do I know when a new version is out?**
Super admins see "Update available!" in the web UI; you can also get a notification by e-mail or webhook. See [[Installation and Updates]].

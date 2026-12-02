# SSH Certificates

Iridium can sign SSH keys. Instead of copying public keys into `authorized_keys` on every server, servers trust **one user CA**; instead of answering fingerprint questions, clients trust **one host CA**.

**The complete beginner guide with every command is in [docs/SSH.md](https://github.com/ArgonHC/iridium-ca/blob/main/docs/SSH.md).** The **SSH certificates** page in the web UI contains the same step-by-step guide with your CA keys already filled in — the easiest way to start.

## The idea in one picture

```mermaid
flowchart LR
  subgraph Iridium
    U[User CA]
    H[Host CA]
  end
  U -- "signs your public key" --> C["Your computer<br/>id_ed25519 + id_ed25519-cert.pub"]
  H -- "signs the server's host key" --> S["Server<br/>trusts the user CA"]
  C -- "ssh root@web01" --> S
```

## The steps

<details>
<summary><b>1. Create the CAs</b> — once, in the web UI</summary>

*SSH certificates › Create user CA* and *Create host CA*.
</details>

<details>
<summary><b>2. Create a key</b> — on your computer</summary>

```bash
ssh-keygen -t ed25519          # Linux, macOS, Bazzite, Windows PowerShell
cat ~/.ssh/id_ed25519.pub      # Windows: Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub
```
</details>

<details>
<summary><b>3. Sign the public key</b> — in the web UI</summary>

Paste the `.pub` line. **Principals** are the login names you use: for `ssh root@server` enter `root`.
</details>

<details>
<summary><b>4. Save the certificate</b> — on your computer</summary>

The result page shows a command that saves it as `~/.ssh/id_ed25519-cert.pub`. Check it with `ssh-keygen -L -f ~/.ssh/id_ed25519-cert.pub`.
</details>

<details>
<summary><b>5. Prepare each server</b> — paste one block</summary>

The block from the web UI writes the user CA key to `/etc/ssh/iridium_user_ca.pub`, creates `/etc/ssh/iridium_revoked_keys` and adds `TrustedUserCAKeys` and `RevokedKeys` in `/etc/ssh/sshd_config.d/50-iridium.conf`, then reloads sshd.
</details>

<details>
<summary><b>6. Log in</b></summary>

`ssh root@server` — with `-v` you see `ED25519-CERT` being offered.
</details>

<details>
<summary><b>7–9. Optional: host certificates, known_hosts, revocation</b></summary>

- Sign the server's `/etc/ssh/ssh_host_ed25519_key.pub` with the host CA and install it (`HostCertificate`).
- Add one `@cert-authority` line to `~/.ssh/known_hosts` on your computer.
- Install the hourly refresh of the revocation list on every server, so revoked certificates are refused.
</details>

## Common questions

**What do I enter as principal?** The user name on the server — what you type before the `@`. For host certificates: the server's names.

**How long are certificates valid?** User certificates 30 days by default (up to 365, or just hours), host certificates 365 days. Renew by signing the same public key again.

**Can I still use my old keys?** Yes. Certificates are an addition; remove old `authorized_keys` entries when you no longer need them.

**Does it work with Windows?** As a client, yes (OpenSSH is built into Windows 10/11). Windows servers with OpenSSH Server: see *Special cases* in [SSH.md](https://github.com/ArgonHC/iridium-ca/blob/main/docs/SSH.md#special-cases).

**Proxmox VE?** Trusting the user CA works like on Debian. Do not put the `@cert-authority` line into the node's `/etc/ssh/ssh_known_hosts` — Proxmox manages that file.

Problems? See the troubleshooting section of [SSH.md](https://github.com/ArgonHC/iridium-ca/blob/main/docs/SSH.md#troubleshooting).

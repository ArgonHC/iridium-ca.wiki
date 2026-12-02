# Host Security

A CA is only as safe as the server it runs on. Iridium checks its host every day and lists recommendations under **Host security** in the web UI (super admins).

## What is checked

| Area | Examples |
|---|---|
| SSH | logins with keys, password logins, root login, weak keys, brute-force protection |
| Network | active firewall, services reachable from the network |
| Updates | automatic security updates, pending reboot |
| System | supported distribution, time synchronisation, SELinux/AppArmor |
| Accounts | additional root accounts, accounts without password, passwordless sudo |
| Iridium | permissions of configuration, data and program, sandbox, backups, auto-unseal |
| Storage, kernel | free space, disk and swap encryption, kernel settings |

Every finding includes the commands to fix it for your distribution.

```bash
sudo iridium host-check                          # readable report
sudo systemctl start iridium-host-check.service  # refresh the web UI now
```

The check runs as root from `iridium-host-check.timer` (read-only), because the Iridium service itself is sandboxed and cannot inspect the host.

## The five most important steps

1. **SSH keys instead of passwords** — create a key on your computer, copy it to the server, test, then disable password logins. Guide for Linux and Windows: [HARDENING.md, section 2](https://github.com/ArgonHC/iridium-ca/blob/main/docs/HARDENING.md#2-ssh-keys-instead-of-passwords). Even better: [[SSH Certificates]].
2. **Firewall** — SSH and the web UI (8443) only from admin networks; 9443 and 80 for clients.
3. **Automatic security updates** — `unattended-upgrades` (Debian/Ubuntu), `dnf-automatic` (RHEL family), YaST online update (SUSE).
4. **A dedicated machine** — nothing else on the CA host.
5. **Backups off the host** and the recovery key stored offline — [[Backup and Disaster Recovery]].

Everything else: [HARDENING.md](https://github.com/ArgonHC/iridium-ca/blob/main/docs/HARDENING.md).

## Notifications

Create a notification rule for *New Iridium releases and host security problems* in the system tenant to receive findings that need action by e-mail or webhook.

# Windows and Active Directory

Iridium issues certificates for Windows computers, domain controllers and users. Step-by-step instructions are in [ENTERPRISE.md](https://github.com/ArgonHC/iridium-ca/blob/main/docs/ENTERPRISE.md); this page is an overview.

## What works

| Use | Profile / preset | Notes |
|---|---|---|
| Remote Desktop without certificate warning | `windows-computer` / *Windows Server / client: RDP, WinRM, IIS* | bind with `Win32_TSGeneralSetting` (PowerShell) |
| WinRM over HTTPS, IIS | `windows-computer` | |
| LDAPS on domain controllers | `domain-controller` / *Active Directory domain controller* | names: DC FQDN and domain name |
| Certificate or smart-card logon | `domain-controller` + `user` with smart-card logon usage | needs NTAuth and a strong mapping (KB5014754) |
| S/MIME e-mail, VPN, Wi-Fi (802.1X) for people | `user` / *User certificate* | e-mail and UPN names |
| SQL Server encryption | *Microsoft SQL Server* | import with `certutil … AT_KEYEXCHANGE` |
| Automatic renewal on Windows servers | ACME with win-acme or Posh-ACME | |

## What does not work

- **Auto-enrollment** via Group Policy (Microsoft's MS-WCCE/CEP/CES protocols), **SCEP/NDES** and **EST** are not implemented. Certificates are issued in the web UI or API and imported, or requested with an ACME client.
- Windows **cannot read AES-encrypted PKCS#12** before Windows 10 1709 / Server 2019: use the *PKCS#12 legacy* format for older systems.

## Distributing the root

Group Policy (*Computer Configuration › Policies › Windows Settings › Security Settings › Public Key Policies*), or publish to AD:

```powershell
certutil -dspublish -f iridium-root.cer RootCA
certutil -dspublish -f iridium-issuing-ca.cer SubCA
```

## Certificate logon: the important part

Since the enforcement of **KB5014754** (2025), domain controllers reject certificates that are mapped to accounts only by name. Iridium's certificates carry no SID extension, so each user certificate needs an explicit **strong mapping**, for example by subject key identifier:

```powershell
$c = [System.Security.Cryptography.X509Certificates.X509Certificate2]::new(".\jane.cer")
$ski = ($c.Extensions | Where-Object { $_.Oid.Value -eq "2.5.29.14" }).SubjectKeyIdentifier
Set-ADUser jane -Add @{altSecurityIdentities = "X509:<SKI>$ski"}
```

Also publish the **issuing CA** to the NTAuth store: `certutil -dspublish -f iridium-issuing-ca.cer NTAuthCA`. Test with a pilot group first.

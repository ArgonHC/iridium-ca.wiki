# Appliances and NAS

Devices such as NAS systems, routers, firewalls and hypervisors usually cannot request certificates themselves (Proxmox VE and Proxmox Backup Server can — see [[ACME Clients]]). You issue the certificate in Iridium and upload it in the device's web interface.

## Procedure

1. **Issue certificate** › choose the **preset** for your device. It selects key type, format and file names the device expects and shows where to upload them.
2. Common name and names: the name you use in the browser (`nas.example.internal`) and, if you use it, the IP address.
3. Download, upload in the device, reload the device's web page.
4. Add the device under **Endpoints**: Iridium then checks regularly which certificate the device actually serves and warns you about expiry — appliances do not renew themselves.

## Presets

| Device | Files | Where to upload |
|---|---|---|
| QNAP QTS / QuTS hero | `cert.pem`, `privkey.pem` (RSA, PKCS#1), `chain.pem` | *Control Panel › Security › SSL Certificate & Private Key › Replace Certificate › Import Certificate* |
| Synology DSM | `privkey.pem`, `cert.pem`, `chain.pem` | *Control Panel › Security › Certificate › Add › Import certificate*, then assign it to DSM and services |
| AVM FRITZ!Box | one file `<name>-fritzbox.pem` (key + certificate + chain) | *Internet › Permit Access › FRITZ!Box Services › Certificate › Import* |
| UniFi OS console (UDM, UCG, Cloud Key) | `fullchain.pem`, `privkey.pem` | *Settings › Control Plane › Console › Certificate* (or *Settings › System › Advanced › Certificate*) |
| TrueNAS SCALE / CORE | contents of `fullchain.pem` and `privkey.pem` | *Credentials › Certificates › Add › Import Certificate*, then *System › General › GUI › Settings* |
| OPNsense | contents of `cert.pem` and `privkey.pem` | import the root under *System › Trust › Authorities*, then *System › Trust › Certificates*, then *System › Settings › Administration* |
| pfSense | contents of `cert.pem` and `privkey.pem` | import the root under *System › Cert. Manager › CAs*, then *Certificates*, then *System › Advanced › Admin Access* |
| Home Assistant | `fullchain.pem`, `privkey.pem` in `/ssl` | `http: ssl_certificate / ssl_key` in `configuration.yaml`, restart |
| Printer, switch, other | `cert.pem` + `privkey.pem`, `<name>-combined.pem`, or *PKCS#12 legacy* | as the device asks |

Menu names change between firmware versions; the preset's hint in the web UI shows the current knowledge.

## Typical problems

- **"Invalid private key"**: the device expects an RSA key in the traditional PKCS#1 format — use the preset (it does this) or convert: `openssl rsa -in privkey.pem -traditional -out privkey-rsa.pem`.
- **`ERR_SSL_PROTOCOL_ERROR`** after the upload: you opened `https://` on the device's HTTP port (QNAP: 8080). Use the HTTPS port from the device settings.
- **Browser still warns**: the name in the address bar is not in the certificate, or the computer does not trust the root yet ([[Trusting the Root CA]]).
- **Endpoint monitor reports "TLS 1.0 or 1.1 only"**: the device only offers outdated TLS versions; update its firmware or TLS settings.

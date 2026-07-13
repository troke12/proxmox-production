# iBMC Remote Console Troubleshooting

Symptom: opening the Virtual Console (HTML5 or Java) from the iBMC WebUI
connects successfully but shows a permanently black/blank screen. This is
common on old, unlicensed/refurbished Huawei iBMC firmware.

## 1. Rule out the network layer first

Before touching certificates or Java, confirm the required ports are
actually reachable from the machine you're connecting from (not from a
sandboxed/relayed shell — test from the real client):

```powershell
# From Windows, PowerShell:
Test-NetConnection -ComputerName <ibmc-ip> -Port 443   # WebUI
Test-NetConnection -ComputerName <ibmc-ip> -Port 2198  # KVM
```

Also check the iBMC WebUI's **Config → Service Settings** page — confirm
`KVM`, `Video`, and `Web Server (HTTPS)` are toggled **ON**, and note the
ports (defaults: KVM `2198`, Video `2199`, HTTPS `443`).

## 2. Check for a stuck/orphaned session

If another session (often the very browser tab you're troubleshooting from)
still holds the KVM/console session open on the BMC side, new attempts can
silently fail or conflict. In the iBMC WebUI, check **Online Users** — if
you see an existing session for your own account via "GUI", log that
session out fully (not just close the tab) before retrying.

If you have IPMI access, `sol activate`/`sol deactivate` errors are a good
diagnostic signal:

- `payload already active on another session` → a stale session is holding
  it; find and terminate it via Online Users, or reset the iBMC (see below).
- `cannot activate payload without encryption` → see the SOL section below,
  the BMC has "Force Encryption"/"Force Authentication" enabled for SOL and
  your IPMI client needs to explicitly request that.

As a last resort (and this is often what actually fixes a persistently
black KVM screen), do a soft **iBMC reset** from the WebUI
(Maintenance/System Settings → Reset iBMC). This only restarts the
management controller, not the physical server or its OS — safe to do
without downtime to whatever the server is actually running.

## 3. Serial-over-LAN (SOL) as a text-console fallback

If the visual KVM console is unusable, SOL gives you BIOS/GRUB/OS boot
access over IPMI without needing Java or a browser at all. `ipmitool` is
the standard client, but if you'd rather not install extra software, the
pure-Go [`bougou/go-ipmi`](https://github.com/bougou/go-ipmi) project ships
a CLI (`cmd/goipmi`) that cross-compiles cleanly for Windows:

```bash
GOOS=windows GOARCH=amd64 go build -o goipmi.exe ./cmd/goipmi
```

```powershell
.\goipmi.exe sol activate -I lanplus -H <ibmc-ip> -U root -P '<password>' -C 3
```

- `-C 3` forces cipher suite 3 (HMAC-SHA1 / HMAC-SHA1-96 / AES-CBC-128) —
  needed if the BMC's SOL config requires encryption (check via
  `goipmi.exe sol info`, look for `Force Encryption: true`).
- If the BMC also has `Force Authentication: true`, the `ActivatePayload`
  IPMI request needs its `EnableEncryption`/`EnableAuthentication` bits set
  — the stock `go-ipmi` library doesn't expose this by default; you may
  need to patch `SOLActivateOptions` to add these fields and wire them into
  the `sol activate` subcommand as `--encrypt`/`--auth` flags (default
  `true`).
- To exit an active SOL session: type `~.` (tilde, then dot) at the start
  of a line.
- SOL only shows output if BIOS **Console Redirection** is enabled and
  matches the BMC's configured baud rate (check `sol info` → Non-Volatile
  Bit Rate). It won't show a graphical installer (e.g. a GUI-based OS
  installer) — for that you need the visual KVM working, or use your OS
  installer's text/TUI mode instead if one is offered.

## 4. Legacy Java KVM console (old iBMC firmware)

Old iBMC firmware (~2014-2016 vintage) often ships a Java-applet-based KVM
viewer that no modern browser/JRE combination can run:

- **NPAPI browser plugin support** was removed from all major browsers
  around 2015-2017. You need a browser from before that cutoff:
  - Firefox **52 ESR** is the last release with non-Flash NPAPI support.
  - Chrome **42** (pre-NPAPI-removal) also works.
  - Internet Explorer 11 is a safer bet for enterprise Java applets in
    general, if available.
- Pair with **Java 7 or 8** (the JRE browser plugin was fully removed in
  Java 9+).
- **Prevent the browser from auto-updating** — otherwise it silently
  upgrades past the point where the applet works. On Windows, for Chrome:
  - Disable services `Google Update Service (gupdate)` and `(gupdatem)`.
  - Disable scheduled tasks `GoogleUpdateTaskMachineCore` /
    `GoogleUpdateTaskMachineUA`.
  - Registry, under `HKLM\SOFTWARE\Policies\Google\Update` (DWORD values):
    `UpdateDefault=0`, `AutoUpdateCheckPeriodMinutes=0`,
    `DisableAutoUpdateChecksCheckboxValue=1`, and
    `Update{8A69D345-D564-463C-AFF1-A69D9E530F96}=0` (Chrome's app ID —
    scopes the block to Chrome only).
  - Set these **before** installing the old browser version, otherwise it
    updates itself before you get the chance to lock it down.

### Expired code-signing certificate

Old iBMC KVM applets are commonly signed with a code-signing certificate
that has since expired, producing:

> Your security settings have blocked an application signed with an
> expired or not-yet-valid certificate from running.

This is unrelated to the website's TLS certificate — it's the signature
baked into the applet's `.jar` file itself, checked entirely client-side.
Fix in the Java Control Panel (`javacpl.exe`):

1. **Advanced** tab → `Perform signed code certificate revocation checks
   on:` → set to `Do not check (not recommended)`.
2. **Security** tab → set security level to `Medium` if available.
3. **General** tab → Temporary Internet Files → Settings → Delete Files
   (clears a possibly-cached "blocked" verdict).
4. **Security** tab → `Edit Site List` → add the iBMC's URL
   (`https://<ibmc-ip>`) as an exception — this is a *separate* check from
   the code-signing one (it covers the site's own TLS certificate).

## 5. Custom SSL certificate for the iBMC WebUI

If the iBMC's self-signed certificate is causing persistent browser
warnings and you want to replace it:

1. In the iBMC WebUI: **Config → SSL Certificate → Customize → Step 1:
   Generate CSR** — fill in subject fields, save, download the CSR.
   **The iBMC generates and keeps the private key internally** — it is
   never exported. Don't regenerate the CSR after this or you'll orphan it
   (the doc explicitly warns: a new CSR invalidates the old one, and you'd
   need a fresh CA-signed cert against the new one).
2. You now need a CA to sign that CSR (you don't have the private key, so
   you can't self-sign it — you sign it *with your own separate CA*):

   ```bash
   # One-time: create your own CA
   openssl req -x509 -newkey rsa:2048 -keyout ca.key -out ca.crt -days 3650 \
     -nodes -subj "/CN=My Internal CA"

   # Sign the iBMC's CSR (add an IP SAN since you connect by IP, not FQDN)
   cat > san.ext <<'EOF'
   subjectAltName = IP:<ibmc-ip>
   extendedKeyUsage = serverAuth
   EOF
   openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key \
     -CAcreateserial -out server.crt -days 3650 -sha256 -extfile san.ext
   ```
3. Upload `server.crt` (`.crt`/`.cer`/`.pem` are all accepted, same content,
   max 1 MB) via **Step 2: Import Server Certificate**, then restart the
   iBMC for it to take effect.
4. Install `ca.crt` into the **Trusted Root Certification Authorities**
   store on every client machine that needs to trust it (Windows:
   `certmgr.msc`, or via IE: Internet Options → Content → Certificates →
   Trusted Root Certification Authorities → Import). Do this in each
   browser you use too — Firefox keeps its own separate certificate store
   from Windows.

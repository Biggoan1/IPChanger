# IPChanger — Network Configuration Tool

A small Windows Forms GUI that lets a field technician change IPv4 settings (IP address,
subnet/CIDR, gateway, DNS) on a selected physical network adapter, or switch the adapter
back to DHCP — **without local admin rights and without a UAC prompt**.

## What it does

- Lists **all physical adapters** (connected or not), excluding Wi-Fi, WWAN/cellular, and Hyper-V/VMware vEthernet switches.
- Validates IP address, subnet mask, and gateway input; auto-fills the gateway as network + 1.
- Reads the currently selected adapter's settings into the form.
- Applies a static configuration, or re-enables DHCP.
- Shows the running build version bottom-right, so you can confirm which exe you launched.

## How the privilege model works

Membership in **Network Configuration Operators** (NCO) is enough to change an IP with
`netsh` — but Windows UAC *filters NCO out of interactive logon tokens*, so a non-admin
technician sitting at the desktop cannot use that right, and cannot elevate to get it back
(elevation requires local Administrators). See `jea/` for the full write-up.

The app therefore runs in one of two modes, picked automatically at launch:

| Mode | When | How the change is applied |
|------|------|---------------------------|
| **JEA** (preferred) | Launched non-elevated on a box where the `TechIP` endpoint is registered | Connects to the local constrained JEA endpoint as the signed-in user (integrated auth, no prompt). Whitelisted functions only, run as a virtual account whose sole group membership is NCO — never admin, never SYSTEM. Every call is transcribed for audit. |
| **Admin** (fallback) | Launched elevated, or where `TechIP` isn't deployed | The original direct path: relaunch through UAC and write with `netsh` directly. |

## Requirements

- Windows 10/11, PowerShell 5.1+
- **Technician mode:** the `TechIP` JEA endpoint registered on the box (the installer does
  this) and membership in the group its `RoleDefinitions` maps. WinRM must be running,
  permit an auth method, and **not** have `DisableRunAs=1` — a hardening baseline that
  disables any of the three will stop JEA virtual accounts from running.
- **Admin mode:** membership in `Network Configuration Operators` *and* elevation.
- To build: the [`ps2exe`](https://github.com/MScholtes/PS2EXE) module
- To sign: a code-signing certificate in `Cert:\CurrentUser\My` (or `LocalMachine\My`)

## Project layout

| File | Purpose |
|------|---------|
| `Set-NetworkConfig.ps1` | The app: mode selection, the WinForms GUI, and all network logic. |
| `SetNet-Install.ps1` | Install/uninstall. Copies the exe to `C:\Program Files\IPChanger`, creates Desktop + Start Menu shortcuts, and registers/unregisters the JEA endpoint (`-SkipJEA` for exe only). |
| `build.ps1` | Compiles `Set-NetworkConfig.ps1` to an exe with ps2exe, embeds the icon, and (optionally) signs the exe + installer + the `jea\` scripts. |
| `jea\TechIP.pssc` | Session configuration: `RestrictedRemoteServer`, virtual account in NCO only, role mapping, transcript directory. |
| `jea\IPChangerJEA\RoleCapabilities\TechIP.psrc` | The whitelist — exposes only `Get-NetworkAdapter`, `Set-TechnicianIP`, `Reset-TechnicianIP`, each re-validating its parameters. |
| `jea\Register-TechIPEndpoint.ps1` | Lays down the role-capability module, validates, and registers/unregisters the endpoint. Idempotent. |
| `jea\Invoke-TechIP.ps1` | Command-line client (`-List` / `-Set` / `-Reset`) — the same calls the GUI makes. |
| `tools\Sign-ScriptWithCodeSigningCert.ps1` | Standalone signer (PS 5.1 + PS 7): dot-source, then `Sign-ScriptWithCodeSigningCert .\jea -Recurse`. `.pssc`/`.psrc` are data files — not signable, not policy-checked — and are skipped. |
| `Make-Icon.ps1` | Generates `IPChanger.ico` (re-run to tweak the icon design). |
| `IPChanger.ico` | App icon embedded into the exe; the installer's shortcuts inherit it. |
| `VERSION` | Single source of truth for the app version (auto-bumped by the git pre-commit hook). |
| `hooks/pre-commit` | Git hook that increments `VERSION` on each commit. Install with `cp hooks/pre-commit .git/hooks/`. |

> The compiled `.exe` is a build artifact and is **not** committed (see `.gitignore`).

## Build

```powershell
# Compile only
.\build.ps1

# Compile and sign the exe + installer + the .ps1/.psd1 files under jea\
.\build.ps1 -Sign

# Sign with a specific certificate and set the version
.\build.ps1 -Sign -CertThumbprint <THUMBPRINT> -Version 4.0.1.0
```

Output: `IPChanger.exe` next to the script.

## Install / uninstall

Ship `IPChanger.exe`, `SetNet-Install.ps1` and the `jea\` folder together, then run
elevated (or from an SCCM deployment, which runs as SYSTEM):

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\SetNet-Install.ps1 -Action Install
powershell.exe -ExecutionPolicy Bypass -File .\SetNet-Install.ps1 -Action Uninstall
```

- Installs to: `C:\Program Files\IPChanger`
- Shortcuts: Public Desktop and All-Users Start Menu, named **Network Configuration Tool**
- Logs: `C:\ProgramData\IPChanger\Logs`
- Registers the `TechIP` JEA endpoint. A JEA failure is caught and warned about — it never
  blocks the exe install, so the app still installs and falls back to admin mode.
- Removes leftovers from older versions (`C:\Distrib\*.exe`, the `Apps\NetCfg` folder, and
  old shortcuts). `C:\Distrib` and its `\logs` are left untouched.

## Versioning

The version lives in `VERSION` (e.g. `4.0.5`). The git `pre-commit` hook bumps the patch
number on every commit, `build.ps1` stamps it into the exe, and the app displays it in the
bottom-right corner of the window. On a fresh clone, install the hook once:
`cp hooks/pre-commit .git/hooks/pre-commit`.

## License

[MIT](LICENSE) © 2026 Biggoan1

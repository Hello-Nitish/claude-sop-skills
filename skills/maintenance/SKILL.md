---
name: maintenance
description: 'Windows 11 maintenance, diagnostics, and component servicing: read-only inventory audit (hardware, drivers, startup, stability), DISM RestoreHealth and SFC, safe disk cleanup, crash dump and event log triage (BSOD, minidump), firmware and UEFI diagnostics, Fast Startup tuning.'
argument-hint: "[audit|repair|cleanup|stability|hardware|yoga-aura|all] [target]"
tags: [maintenance, windows, windows11, dism, sfc, hardware, yoga-aura, lenovo, cleanup, diagnostics, bios, uefi, crash-dump]
---

# 🛠️ Maintenance — Master Windows 11 Diagnostics & Maintenance Suite

The **Maintenance** master skill orchestrates end-to-end Windows 11 system health, hardware diagnostics, component store servicing, safe disk cleanup, and stability analysis.

It integrates two premier diagnostic engines:
1. **Windows System & Health Auditor** ([`modules/windows-audit`](modules/windows-audit/SKILL.md)): Automated read-only inventory collection, driver verification, startup audit, safe cleanup bounds, and snapshot diffing.
2. **Hardware & Firmware Engineering Standard** ([`modules/yoga-aura`](modules/yoga-aura/SKILL.md)): Windows 11 kernel architecture, UEFI chain of trust, dual-SPI self-healing BIOS crisis resolution, EC power rail sequencing, OLED display refresh, and Intel Core Ultra / Lenovo Yoga Aura (83KF) platform tuning.

---

## ⚡ <30s Read-Only Quick Sysadmin Triage (Zero Mutation)

Run this non-destructive check first before touching DISM or cleanup:
```powershell
# 1. Check pending reboot, Fast Startup (HiberbootEnabled), recent WER/BugCheck events & battery
Get-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager\Power" -Name HiberbootEnabled -EA SilentlyContinue | Select HiberbootEnabled
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Microsoft-Windows-WER-SystemErrorReporting','Microsoft-Windows-Kernel-Power'; Level=1,2} -MaxEvents 5 -EA SilentlyContinue | Format-Table TimeCreated, Id, Message -Wrap
```
*For script integrity or untrusted PS1 audits before execution, run [`/security fast`](../security/SKILL.md).*

## Map

| Section | Load |
|---|---|
| 🧭 Sub-Commands & Operational Modes | [references/02-sub-commands-operational-modes.md](references/02-sub-commands-operational-modes.md) |
| 🛡️ The 5 Maintenance Pillars & Safety Standards | [references/03-the-5-maintenance-pillars-safety-standar.md](references/03-the-5-maintenance-pillars-safety-standar.md) |
| 🚀 Quick Execution Commands | [references/04-quick-execution-commands.md](references/04-quick-execution-commands.md) |

Module index (name, use, size): [modules/INDEX.md](modules/INDEX.md)

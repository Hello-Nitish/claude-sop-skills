## 🛡️ The 5 Maintenance Pillars & Safety Standards

### 1. Read-Only Inventory Audit ([`modules/windows-audit`](../modules/windows-audit/SKILL.md))
- **Safety First**: Runs strictly read-only PowerShell collection scripts (`Collect-MaintenanceSnapshot.ps1`). Zero silent modifications.
- **Avoid `Win32_Product`**: Never uses `Win32_Product` WMI queries (which trigger MSI consistency self-repairs and slow down the machine). Inspects registry uninstall keys (`HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall` and `WOW6432Node`) instead.
- **Snapshot Diffing**: Run `Compare-MaintenanceSnapshots.ps1` before and after maintenance to generate a factual diff of real changes.

### 2. Windows Component Store Servicing & Repair
- **Servicing Sequence**:
  1. *DISM Component Store Health*: Run `dism /online /cleanup-image /restorehealth` to repair corrupted manifests in `%SystemRoot%\WinSxS` using Windows Update sources.
  2. *System File Checker*: Run `sfc /scannow` to verify protected system files against the repaired component store.
  3. *Verification*: Confirm exit code and check `%SystemRoot%\Logs\CBS\CBS.log` for unrepairable corruption before attempting cleanup.

### 3. Safe Cleanup & Disk Optimization Guardrails
- **The Non-Negotiable Safety Checklist**:
  - **Reparse Point Protection**: `Resolve-MaintenanceChildPath` strictly verifies all target paths are inside designated temp roots and never traverses junction points or symlinks.
  - **Never Touch Critical Caches**: Strictly ban manual deletion of `C:\Windows\Installer`, `C:\Windows\WinSxS`, pagefile, swapfile, or recovery partitions.
  - **Supported WinSxS Cleanup**: Use only supported Windows servicing: `dism /online /cleanup-image /startcomponentcleanup`.
  - **Zero `/ResetBase`**: Never pass `/ResetBase` unless explicitly ordered by the user (preserving rollback ability for recent cumulative updates).
  - **Shader Cache Awareness**: Do not clear DirectX/GPU shader caches as "routine cleanup" — clearing them causes stuttering while shaders recompile.

### 4. Stability, Event Log & Crash Dump Analysis
- **Crash Artifact Preservation**: Never wipe crash logs or turn off dump generation during maintenance.
- **Evidence Sources**:
  - Kernel memory dumps: `C:\Windows\MEMORY.DMP`
  - Minidumps: `C:\Windows\Minidump\*.dmp`
  - Windows Error Reporting: `C:\ProgramData\Microsoft\Windows\WER\`
  - Live Kernel Reports: `C:\Windows\LiveKernelReports\`
- **Triage**: Extract BugCheck stop code (e.g. `0x124 WHEA_UNCORRECTABLE_ERROR`, `0x9F DRIVER_POWER_STATE_FAILURE`), identify failing driver (.sys), and check device firmware.

### 5. Hardware, Firmware & Lenovo Yoga Aura Platform ([`modules/yoga-aura`](../modules/yoga-aura/SKILL.md))
- **UEFI Boot Chain & VBS**: Inspect ESP boot partition (`bootmgfw.efi`), Virtualization-Based Security (VBS), and Hypervisor-Protected Code Integrity (HVCI).
- **Fast Startup Desynchronization**: Disable Windows Fast Startup (`HiberbootEnabled = 0`) on developer/high-performance creator machines to prevent Embedded Controller (EC) and dynamic RAM register desync during cold boots.
- **Lenovo Dual-SPI Self-Healing BIOS**: Identify and resolve false-positive "Fixing BIOS / Self-Healing" loops caused by failed capsule updates or EC watchdog triggers.
- **OLED Panel Health**: Audit panel refresh rates (60Hz vs 120Hz dynamic VRR), Intel Arc GPU driver power states, and Panel Self Refresh (PSR) stability.
- **Battery & Thermal State**: Run `powercfg /batteryreport` and inspect CPU/GPU power throttle flags.

---

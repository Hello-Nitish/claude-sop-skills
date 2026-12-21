## 🚀 Quick Execution Commands

```powershell
# 1. Collect full system inventory snapshot (Read-Only)
powershell -ExecutionPolicy Bypass -File "modules/windows-audit/scripts/Collect-MaintenanceSnapshot.ps1" -OutputBase "$env:TEMP\before"

# 2. Run Windows Component Repair
dism /online /cleanup-image /restorehealth
sfc /scannow

# 3. Run Supported Component Store Cleanup (Safe)
dism /online /cleanup-image /startcomponentcleanup

# 4. Check Battery & Power Diagnostics
powercfg /batteryreport /output "$env:TEMP\battery_report.html"
powercfg /systemsleepdiagnostics /output "$env:TEMP\sleep_report.html"
```

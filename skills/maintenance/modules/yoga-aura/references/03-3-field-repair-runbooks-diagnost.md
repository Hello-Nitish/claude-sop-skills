## 3. Field Repair Runbooks & Diagnostic Procedures

### Runbook 1: Resolving Recurring BIOS Auto-Repair / Boot Loops

When a Lenovo Yoga laptop drops into "Fixing BIOS" or "Self-healing BIOS backup progressing" on boot:

```mermaid
flowchart TD
    START["Symptom: Intermittent 'Fixing BIOS' Prompt"] --> EC["Step 1: 60-Second EC Power Drain (Hardware Level)"]
    EC --> NVRAM["Step 2: Reload BIOS Setup Defaults (F9 -> F10)"]
    NVRAM --> DEVMGR["Step 3: Audit Device Manager Firmware Node"]
    DEVMGR --> VERIFY{"Resolved on Cold Boots?"}
    VERIFY -- Yes --> DONE["System Verified Healthy"]
    VERIFY -- No --> RMA["Escalate to Lenovo Warranty (Defective SPI Chip)"]
```

#### Step 1: The 60-Second EC Hard Power Drain
1. Shut down Windows completely.
2. Disconnect the USB-C AC power adapter and all external peripherals.
3. **Press and hold the physical Power button (on the right edge) down for a full 60 seconds continuously.**
4. Release the button and leave the laptop completely untouched for **3 to 5 minutes** to drain motherboard capacitors.
5. Reconnect the charger and power on normally.

#### Step 2: Flush NVRAM & Load Optimized Defaults
1. Power on and immediately tap **`F2`** (or **`Fn + F2`**) repeatedly to enter UEFI Setup.  
   *(Alternative: Press the pinhole **Novo Button** on the side using a paperclip while powered off).*
2. Press **`F9`** $\rightarrow$ select **Yes** (Load Setup Defaults / OS Optimized Defaults).
3. Press **`F10`** $\rightarrow$ select **Yes** (Save and Exit).

#### Step 3: Clear Staged Windows Capsule Update Flags
1. Open **Device Manager** $\rightarrow$ expand **Firmware**.
2. If `System Firmware` has a yellow exclamation mark:
   - Right-click $\rightarrow$ **Uninstall device** $\rightarrow$ Leave *"Attempt to remove the driver"* **UNCHECKED** $\rightarrow$ click **Uninstall**.
3. Reboot the laptop. Windows will rebind the firmware driver with clean handshake flags.

---

### Runbook 2: Modern Standby (S0ix) Battery Drain & Sleep Study

If the laptop drains battery while the lid is closed or runs hot inside a backpack:

```powershell
# 1. Generate an interactive Modern Standby Sleep Study
powercfg /sleepstudy /output "$env:USERPROFILE\Desktop\sleepstudy.html"

# 2. Check 72-hour battery wear and discharge cycles
powercfg /batteryreport /output "$env:USERPROFILE\Desktop\batteryreport.html"

# 3. Check power states supported by the hardware
powercfg /availablesleepstates
```

#### Triage Actions:
- Open `sleepstudy.html` and look for **red/orange highlight blocks**.
- If `NoHwDrips` or Wi-Fi adapter is preventing low-power sleep:
  - Open **Settings** $\rightarrow$ **System** $\rightarrow$ **Power & battery**.
  - Change network connectivity in sleep to **Never** when on battery.

---

### Runbook 3: Windows Component Store & System File Recovery

Execute this sequential protocol when Windows 11 exhibits sluggishness, corrupt context menus, or update failures:

```powershell
# Step 1: Audit Component Store (Non-destructive check)
dism /online /cleanup-image /checkhealth

# Step 2: Deep Scan for Component Store corruption
dism /online /cleanup-image /scanhealth

# Step 3: Repair Component Store using official Windows Update delta
dism /online /cleanup-image /restorehealth

# Step 4: Scan and repair protected system binaries
sfc /scannow

# Step 5: Purge superseded update backups (frees 2-5 GB disk space)
dism /online /cleanup-image /startcomponentcleanup /resetbase
```

---

### Runbook 4: Purging Uninstaller Residue & Ghost Startup Entries

To completely eradicate ghost startup programs (like Wondershare, McAfee remnants, or older tool updaters):

```powershell
# Check 64-bit and 32-bit system startup keys
Get-ItemProperty "HKLM:\Software\Microsoft\Windows\CurrentVersion\Run"
Get-ItemProperty "HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Run"

# Check User startup keys
Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run"

# Remove specific orphaned keys (Run from PowerShell as Administrator)
Remove-ItemProperty -Path "HKLM:\Software\Microsoft\Windows\CurrentVersion\Run" -Name "<ValueName>" -ErrorAction SilentlyContinue
Remove-ItemProperty -Path "HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Run" -Name "<ValueName>" -ErrorAction SilentlyContinue
```

---

### Runbook 5: Windows 11 SSD Health & TRIM Verification

```powershell
# Verify TRIM is actively communicating with the NVMe controller
# Output 0 = Active (TRIM enabled) | Output 1 = Disabled
fsutil behavior query DisableDeleteNotify

# Manually trigger background SSD re-trim & slab consolidation
Optimize-Volume -DriveLetter C -Defrag -Verbose
```

---

## 🧭 Sub-Commands & Operational Modes

```mermaid
flowchart TD
    M["🛠️ /maintenance\nMaster Maintenance Suite"] --> P1["1. Read-Only Inventory (/maintenance audit)"]
    M --> P2["2. Component Store Servicing (/maintenance repair)"]
    M --> P3["3. Safe Disk Cleanup (/maintenance cleanup)"]
    M --> P4["4. Crash & Stability Triage (/maintenance stability)"]
    M --> P5["5. Hardware & Yoga Aura Diagnostics (/maintenance hardware)"]
```

| Command Mode | Sub-Command | Primary Focus | Output Artifact |
| :--- | :--- | :--- | :--- |
| **System Audit** | `/maintenance audit [path]` | Read-only hardware, OS, driver, software & startup inventory | `<Artifact Directory>/system_inventory.md` |
| **Component Repair** | `/maintenance repair` | DISM `/RestoreHealth` + `sfc /scannow` component store repair | `<Artifact Directory>/component_repair.md` |
| **Safe Cleanup** | `/maintenance cleanup` | Safe temp file & DISM component cleanup (no `/ResetBase`) | `<Artifact Directory>/cleanup_report.md` |
| **Stability Triage** | `/maintenance stability` | BSOD stop codes, Minidump, WER crash events, LiveKernelReports | `<Artifact Directory>/stability_report.md` |
| **Hardware Diagnostics** | `/maintenance hardware` | UEFI boot chain, EC power rails, OLED panel health, battery stats | `<Artifact Directory>/hardware_diagnostics.md` |
| **Yoga Aura Engine** | `/maintenance yoga-aura` | Model 83KF dual-SPI self-healing BIOS & Fast Startup desync fixes | `<Artifact Directory>/yoga_aura_report.md` |
| **Full 360° Inspection** | `/maintenance all` | Complete diagnostic sweep: Inventory + Repair + Cleanup + Hardware | `<Artifact Directory>/maintenance_master_report.md` |

---

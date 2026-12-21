## 2. Lenovo Yoga Aura Series Architecture (Model 83KF Deep-Dive)

The **Lenovo Yoga Pro 7 / Yoga Pro 7i Gen 10 Aura Edition** (Machine Type **83KF**) represents Lenovo's premium Intel Core Ultra platform.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     LENOVO YOGA AURA HARDWARE TOPOLOGY                  │
├─────────────────────────────────────────────────────────────────────────┤
│  [Intel Core Ultra CPU] ◄──► [LPDDR5x RAM: 7467/8533 MHz Soldered]      │
│         │                                                               │
│         ├──► [Intel Arc 140T GPU] ──► [eDP: 10-Bit OLED 60/120Hz + PSR] │
│         │                                                               │
│         └──► [SPI Flash 1: Active BIOS] ◄──┐ (Cryptographic Watchdog)   │
│              [SPI Flash 2: Golden Backup] ──┴─► [Embedded Controller]   │
└─────────────────────────────────────────────────────────────────────────┘
```

### A. Dual-SPI Self-Healing BIOS Mechanism
Lenovo Aura laptops integrate a dual-ROM or isolated golden-backup firmware crisis architecture:
* **The Active SPI**: Contains the runtime UEFI, microcode, and NVRAM configuration.
* **The Golden Backup**: A write-protected recovery image sealed at the factory.
* **The Embedded Controller (EC)**: A standalone microprocessor running low-level hardware control, power sequencing, fan curves, keyboard scanning, and early boot integrity auditing.

#### Why "Fixing BIOS / Self-Healing BIOS" Appears:
1. **Residual Capacitive Charge**: The aluminum unibody power delivery circuit retains static voltage dips during hybrid sleep or rapid power cycling. The EC misreads the power rail as a corrupted flash hash.
2. **LPDDR5x Memory Retraining**: High-frequency memory undergoes periodic training during cold boot. If training exceeds the timing threshold, POST aborts and requests a BIOS self-repair.
3. **Dirty NVRAM Offsets**: When a BIOS update (e.g. `QGCN36WW`) updates Intel MCU microcode without loading Setup Defaults, old NVRAM pointers cause sanity check faults.

---

### B. Display Controller: 10-Bit OLED, Refresh Rates & PSR
* **Panel Configuration**: 10 bits per color (1.07 billion colors), RGB color format, DisplayPort/eDP internal bus.
* **Fixed Dual-Mode Controller**: Natively supports **60 Hz** and **120 Hz**.
* **Why DRR is "Not Supported"**: The timing controller (TCON) lacks hardware-level Variable Refresh Rate (VRR/Adaptive-Sync). Windows 11 Dynamic Refresh Rate (DRR) is therefore officially unsupported.
* **Panel Self Refresh (PSR)**: Enabled at the hardware layer. When content is static, the panel refreshes from local frame memory while the Intel Arc GPU sleeps, matching the battery savings of DRR.
* **Hardware Refresh Hotkey**: **`Fn + R`** immediately toggles the panel between 60 Hz and 120 Hz with an on-screen display (OSD) confirmation.

---

### C. Lenovo Aura Software Ecosystem & Power Profiles

| Component / Service | Process Name | Purpose & Management |
| :--- | :--- | :--- |
| **Lenovo Vantage Service** | `LenovoVantageService.exe` | Core telemetry, hardware diagnostics, battery conservation. Runs in Efficiency Mode. |
| **Universal Device Client** | `UDC Service` | Cloud synchronization and Lenovo Smart Share connectivity. |
| **Lenovo Hotkeys** | `utility.exe` | On-screen notifications for `Fn + Q`, `Fn + R`, mic mute, e-shutter camera switch. |
| **Aura Smart Modes** | Built into Vantage / Aura suite | Attention Mode (reduces distractions), Wellness Mode (eye fatigue & posture alerts), Shield Mode (privacy alerts). |
| **Battery Conservation** | Controlled via Vantage | Limits charging to **75%–80%** to double non-removable Li-Po battery lifespan. |
| **Performance Thermal Modes** | Cycled via **`Fn + Q`** | • **Extreme Performance** (Max TDP/fan curve)<br>• **Intelligent Cooling** (Balanced auto-scaling)<br>• **Battery Saver** (Strict power ceiling) |

---

## 1. Windows 11 System Architecture & Core Subsystems

### A. The Modern UEFI Boot Pipeline & Chain of Trust

Understanding the exact sequence of Windows 11 pre-boot execution is critical for isolating whether an issue is firmware, hardware, or kernel-space:

```mermaid
flowchart TD
    POST["1. Motherboard Power-On Self-Test (POST) & EC Handshake"] --> SECURE["2. UEFI Secure Boot & TPM 2.0 PCR Validation"]
    SECURE --> BOOTMGR["3. Windows Boot Manager (bootmgfw.efi in ESP)"]
    BOOTMGR --> BCD["4. Boot Configuration Data (BCD) Parsing"]
    BCD --> WINLOAD["5. Windows OS Loader (winload.efi)"]
    WINLOAD --> ELAM["6. Early Launch Anti-Malware (ELAM) & Boot Drivers"]
    WINLOAD --> KERNEL["7. NT Kernel (ntoskrnl.exe) & HAL (hal.dll) Initialized"]
    KERNEL --> SMSS["8. Session Manager Subsystem (smss.exe)"]
    SMSS --> WINLOGON["9. Winlogon.exe & Security Authority (lsass.exe)"]
    WINLOGON --> EXPLORER["10. User Shell (explorer.exe) & Startup Applications"]
```

#### Key Architecture Nuances:
1. **EFI System Partition (ESP)**: Formatted FAT32 (`\EFI\Microsoft\Boot\bootmgfw.efi`). Houses UEFI Capsule Update payloads (`\EFI\UpdateCapsule`).
2. **Virtualization-Based Security (VBS)**: Uses the Windows Hypervisor to create an isolated virtual secure mode (VSM) separating the core kernel from normal user space.
3. **Hypervisor-Protected Code Integrity (HVCI / Memory Integrity)**: Restricts unsigned code execution in kernel memory using Mode-Based Execution Control (MBEC).
4. **Fast Startup (`HiberbootEnabled`)**:
   - Does **not** perform a clean shutdown. It logs off user sessions and hibernates the Windows kernel and drivers into `hiberfil.sys`.
   - **Field Insight**: On high-speed LPDDR5x platforms with dynamic firmware training, Fast Startup frequently desynchronizes the Embedded Controller (EC) and RAM registers on cold boots, causing false-positive self-healing recoveries. Keep disabled (`HiberbootEnabled = 0`) on developer and creator machines.

---

### B. Windows Servicing, Component Store, and UEFI Capsule Updates

#### 1. Component-Based Servicing (CBS) & WinSxS
- Windows stores all hardlinks and delta updates in `%SystemRoot%\WinSxS` (the Component Store).
- `sfc /scannow` checks integrity against the local manifest store.
- `dism /online /cleanup-image /restorehealth` queries Windows Update servers to repair corrupted WinSxS store payloads.

#### 2. UEFI Firmware Capsule Updates
- Modern OEM updates (Lenovo, Dell, HP) deliver BIOS updates through the Windows Update pipeline via the `Firmware` device class in Device Manager.
- **Registry Node**: `HKLM:\SYSTEM\CurrentControlSet\Control\FirmwareResources\{GUID}`
  - `LastAttemptStatus = 0` indicates `STATUS_SUCCESS` (`EFI_SUCCESS`).
  - Non-zero values (e.g., `0xC0000058` or `Status: 0x1`) indicate a failed or stuck capsule payload that triggers recursive BIOS recovery prompts.

---

### C. 64-Bit vs 32-Bit Registry Architecture (`WOW6432Node`)

On 64-bit Windows, 32-bit legacy and bridge applications have their registry keys mirrored or redirected to:
`HKEY_LOCAL_MACHINE\Software\WOW6432Node\...`

#### Critical Startup Registration Paths:
- **64-bit System Run**: `HKLM:\Software\Microsoft\Windows\CurrentVersion\Run`
- **32-bit System Run**: `HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Run`
- **Per-User Run**: `HKCU:\Software\Microsoft\Windows\CurrentVersion\Run`
- **Task Scheduler Folders**: `C:\Windows\System32\Tasks\` and registry hive `HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Schedule\TaskCache`

> [!WARNING]
> Uninstallers for third-party tools (e.g., Wondershare, older AV utilities) frequently delete disk binaries while leaving the 32-bit `WOW6432Node` startup keys intact. This creates permanent "ghost" entries in Windows 11 Task Manager Startup apps.

---

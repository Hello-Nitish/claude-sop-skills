---
name: windows11-yoga-aura
description: >-
  Comprehensive engineering, diagnostic, and field repair guide for Windows 11 OS
  and the Lenovo Yoga Aura Edition series (Machine Type 83KF / Intel Core Ultra).
  Covers Windows 11 kernel architecture, boot sequencing, servicing pipelines,
  Lenovo Self-Healing BIOS, EC power rails, OLED display controllers, Aura smart
  features, and step-by-step troubleshooting runbooks.
---

# Windows 11 OS & Lenovo Yoga Aura Series: Master Engineering & Field Repair Guide

This skill provides an authoritative, deep-dive reference and troubleshooting standard for diagnosing, maintaining, and repairing **Windows 11** on modern high-efficiency hardware, with specialized focus on the **Lenovo Yoga Aura Edition series** (Machine Type **83KF** / Yoga Pro 7 & 7i Gen 10, Intel Core Ultra platforms).

---

## 4. Key Keyboard Shortcuts & Diagnostic Combinations

| Shortcut | Function | System Layer |
| :--- | :--- | :--- |
| **`F2`** or **`Fn + F2`** | Enter Lenovo UEFI BIOS Setup Utility | Pre-boot POST |
| **`F12`** or **`Fn + F12`** | Open One-Time Boot Menu | Pre-boot POST |
| **Novo Button** (Pinhole) | Access Novo Menu (BIOS, Boot, Recovery) | Hardware EC / Pre-boot |
| **Power Button (60s hold)** | Embedded Controller Deep Hard Reset | Hardware Power Rail |
| **`Fn + R`** | Toggle Display Refresh Rate (60 Hz $\leftrightarrow$ 120 Hz) | Lenovo Hotkey / Display TCON |
| **`Fn + Q`** | Toggle Thermal Mode (Performance / Balanced / Quiet) | Lenovo EC / Fan Management |
| **`Ctrl + Shift + Win + B`** | Restart Graphics Subsystem & WDDM Display Driver | Windows OS / DWM |
| **`Ctrl + Shift + Esc`** | Direct access to Windows Task Manager | Windows Shell |

## Map (load only what the task needs)

| Section | File | ~tokens |
|---|---|---|
| 1. Windows 11 System Architecture & Core Subsystems | [references/01-1-windows-11-system-architecture.md](references/01-1-windows-11-system-architecture.md) | 956 |
| 2. Lenovo Yoga Aura Series Architecture (Model 83KF Deep-Dive) | [references/02-2-lenovo-yoga-aura-series-archit.md](references/02-2-lenovo-yoga-aura-series-archit.md) | 1121 |
| 3. Field Repair Runbooks & Diagnostic Procedures | [references/03-3-field-repair-runbooks-diagnost.md](references/03-3-field-repair-runbooks-diagnost.md) | 1167 |

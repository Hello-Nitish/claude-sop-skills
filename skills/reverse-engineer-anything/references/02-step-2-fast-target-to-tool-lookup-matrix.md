## 🧭 Step 2: Fast Target-to-Tool Lookup Matrix

> **Token Rule**: Load full flag caveats & format constraints for specialized targets from [`references/target-matrix.md`](target-matrix.md) ONLY when analyzing that target.

| Target Artifact / Capture | Primary Entry Tool | Detail / Scope Rule |
| :--- | :--- | :--- |
| **ASAR / Extracted Electron JS** | `analyze_javascript_application` | Start with `"detail": "summary"` for large apps; drill via `parent_evidence_id` |
| **Archive / PyInstaller / DMG / ZIP** | `open_binary` → `inspect_artifact` | `detail: "summary"` first for large inventories |
| **Native Binary / `.so` / `.dll` / `.exe`** | `open_binary` (`provider_id: "ida"` / Ghidra / `kuna`) | Pass original binary, NOT `.idb`/`.i64`; IDA omits `binary_overview` |
| **Android APK / AAB** | `inspect_android_package` · `inspect_apk_signature` | Archive inventory still uses `open_binary`; v1–v3.1 integrity only |
| **Apple Bundle / Plist / Nib** | `open_bundle_resources` | No `CFBundleExecutable` required |
| **Managed PE / .NET / NativeAOT** | `inspect_managed_artifact` (or Ghidra for NativeAOT) | See `references/native-and-artifacts.md` for NativeAOT |
| **Unity `global-metadata.dat`** | `inspect_il2cpp_metadata` | Defaults compact; filter pages via `inspect_analysis_view` |
| **Firmware Image** | `inspect_firmware_regions` / `extract_firmware` | Linux Binwalk/Unblob; requires explicit new output dir |
| **Embedded Metadata (Go/Rust/CUDA/GGUF/PE/ELF/pyc/BEAM)** | `inspect_go_binary`, `inspect_rust_binary`, `inspect_gpu_code_objects`, `inspect_model_artifact`, `inspect_pe_certificates`, `inspect_elf_notes`, `inspect_python_pyc`, `inspect_erlang_beam` | Target-free built-ins; read [`references/target-matrix.md`](target-matrix.md) for hashing/section rules |
| **Live Browser / Electron / Captures** | `list_browser_targets`, `capture_browser_scenario`, `list_electron_targets`, `inspect_web_network_capture` | Check Electron fuses first (`inspect_electron_fuses`); SAZ/HAR/qlog read-only |
| **Packet / Logic Traces / SQLite / WASM / Core** | `inspect_pcap_capture`, `inspect_packet_capture`, `decode_signal_recording`, `inspect_sqlite_database`, `inspect_wasm_artifact`, `inspect_recorded_crash`, `inspect_evm_interface` | Use `detail: "summary"` first; page bounded results |

*Clarification Guard*: If the user says only *"my app"* without a path/name, ask which app first — never pick a fixture or cached report on their behalf.

---

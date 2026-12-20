# Third-Party Notices & Provenance (`1C-CUSTOM-theme`)

All original code under `DarkModCore/`, `DarkModDLL/`, and `DarkModLauncher/` was written **from scratch** and is licensed under the **[MIT License](LICENSE)** (`Copyright (c) 2026 BIXXEZ`).

This repository contains **no 1C source code**, no decompiled or leaked proprietary code, and no patched platform binaries.

## External Build Dependencies & Runtime APIs (Not Bundled)

| Component | Role | Upstream / License |
|---|---|---|
| **Microsoft Detours** (`<detours.h>`) | API hooking library linked when building `DarkModDLL` | https://github.com/microsoft/Detours · **MIT License** (Microsoft Corporation; not redistributed in source form here — verify exact license of your installed copy) |
| **Windows SDK (Win32 / GDI / Toolhelp / CommDlg)** | Native launcher UI, process detection, resource loading | Microsoft Windows SDK system headers/libraries |
| **Cairo** (`cairo_set_source_rgb/rgba`, `cairo_pattern_*`, `cairo_mesh_pattern_*`) | Public C ABI symbol names resolved at runtime inside the client process | Runtime host library (not bundled in this repository) |

## Trademark Disclaimer

*1C:Enterprise* / *«1С:Предприятие»* is a trademark of 1C Company. `1C-CUSTOM-theme` is an independent open-source project and is not affiliated with, sponsored by, or endorsed by 1C Company.

# TrafficMonitor

Windows desktop C++/MFC application for real-time network speed, CPU/RAM, and hardware monitoring.

## Cursor Cloud specific instructions

### Platform constraint

This is a **Windows-only** project. Building requires **Visual Studio 2022** (v17+) with the C++ desktop development workload (MFC, ATL, Windows SDK) and **MSBuild** with platformToolset **v143**. The application cannot be built or run on Linux.

### What you CAN do on Linux

- **Static analysis / linting**: `cppcheck` is installed. Run:
  ```
  cppcheck --enable=warning,style,performance,portability \
    --suppress=missingInclude --suppress=noValidConfiguration --suppress=unknownMacro \
    --quiet TrafficMonitor/ OpenHardwareMonitorApi/ PluginDemo/
  ```
  The `unknownMacro` suppression is needed because MFC macros like `DECLARE_MESSAGE_MAP`, `IMPLEMENT_DYNAMIC`, etc. are not available on Linux.
- **Code review and editing**: All source files (216 `.cpp`/`.h` files) are readable and editable.

### Build (Windows CI only)

The CI workflow at `.github/workflows/main.yml` builds x86, x64, and ARM64EC configurations on `windows-latest`:
```
msbuild -p:configuration=release -p:platform=x64 -p:platformToolset=v143
```

### Project structure

| Project | Path | Description |
|---|---|---|
| TrafficMonitor | `TrafficMonitor/` | Main MFC desktop app |
| OpenHardwareMonitorApi | `OpenHardwareMonitorApi/` | C++/CLI wrapper for hardware monitoring (optional, excluded in Lite build) |
| PluginDemo | `PluginDemo/` | Example plugin DLL |

### No automated tests

This project has no automated test suite. Validation is done via building and manual testing on Windows.

### Dependencies

All dependencies are vendored or system-level (Windows SDK, MFC). No package manager is used. `tinyxml2` is bundled at `TrafficMonitor/tinyxml2/`. `LibreHardwareMonitorLib.dll` is checked in at `OpenHardwareMonitorApi/`.

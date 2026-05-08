# CLAUDE.md — GoodbyeBigSlow2.kext

## Project Overview

**GoodbyeBigSlow2.kext** is a macOS kernel extension (kext) designed to address CPU throttling and power management issues on Intel-based Macs. It is the successor to the original GoodbyeBigSlow kext, targeting the CPU performance management problems introduced in macOS Big Sur and later versions.

The project is in its **early bootstrapping phase** — currently only an empty `README.md` exists. All source code, build scripts, and configuration files are yet to be created.

---

## Repository State

| Path | Status |
|------|--------|
| `README.md` | Empty placeholder |
| Source code | Not yet created |
| Build system | Not yet created |

**Default branch:** `main`  
**Remote:** `Mouhamedn/GoodbyeBigSlow2.kext` on GitHub

---

## Intended Project Structure

When implemented, a macOS kext project of this type follows this layout:

```
GoodbyeBigSlow2.kext/
├── CLAUDE.md                    # This file
├── README.md                    # User-facing documentation
├── GoodbyeBigSlow2/
│   ├── Info.plist               # Kext bundle metadata (CFBundleIdentifier, OSBundleLibraries, etc.)
│   ├── GoodbyeBigSlow2.cpp      # Main kext entry point (start/stop lifecycle)
│   ├── GoodbyeBigSlow2.hpp      # Primary header
│   └── kern_*.cpp / kern_*.hpp  # Per-feature kernel patching modules
├── Lilu.kext/                   # Lilu SDK dependency (submodule or embedded)
├── Scripts/
│   └── bootstrap.sh             # Dev environment setup
├── Makefile                     # Top-level build entry point
└── .github/
    └── workflows/
        └── build.yml            # CI build (Xcode)
```

---

## Technology Stack

- **Language:** C++ (kernel-space, no STL, no exceptions, no RTTI)
- **Build system:** Xcode (`.xcodeproj`) + `xcodebuild` CLI
- **Framework:** [Lilu](https://github.com/acidanthera/Lilu) — kernel patching framework used by most modern macOS kexts
- **Target platform:** macOS 11 (Big Sur) and later, Intel x86_64
- **Signing:** requires Apple Developer kext signing certificate for production; `amfi_get_out_of_my_way=0x1` boot arg for development

---

## Development Environment

### Prerequisites

- macOS on an Intel Mac (or an Intel VM for testing)
- Xcode 12+ with Command Line Tools
- A second Mac or VM for safe kext testing (kext panics can crash the host)
- [Lilu SDK](https://github.com/acidanthera/Lilu) headers
- Apple Developer account with a kext-signing certificate (for production)

### Initial Setup

```bash
# Clone with submodules if Lilu is included as one
git clone --recursive https://github.com/Mouhamedn/GoodbyeBigSlow2.kext.git
cd GoodbyeBigSlow2.kext

# Open the Xcode project
open GoodbyeBigSlow2.xcodeproj
```

### Build

```bash
# Debug build (kext unsigned, suitable for dev with SIP disabled)
xcodebuild -configuration Debug

# Release build
xcodebuild -configuration Release
```

### Load / Test (on a test machine with SIP disabled)

```bash
# Copy kext to /Library/Extensions
sudo cp -R build/Debug/GoodbyeBigSlow2.kext /Library/Extensions/

# Fix permissions
sudo chown -R root:wheel /Library/Extensions/GoodbyeBigSlow2.kext
sudo chmod -R 755 /Library/Extensions/GoodbyeBigSlow2.kext

# Load
sudo kextutil /Library/Extensions/GoodbyeBigSlow2.kext

# Verify
kextstat | grep GoodbyeBigSlow

# Unload
sudo kextunload -b com.yourname.goodbyebigslow2
```

---

## Key Conventions

### Code Style

- C++14 or earlier; no C++17 features (kernel environment)
- No STL, no `new`/`delete` — use `IOMalloc`/`IOFree` or Lilu's `kern_os_*` allocators
- No exceptions (`-fno-exceptions`), no RTTI (`-fno-rtti`)
- All global/static variables must be explicitly initialized — the kernel does not zero BSS reliably for kexts
- Prefix internal symbols with `gbs2_` to avoid namespace collisions

### Lilu Integration

- Extend `BaseDeviceInfo` or implement `KextPatch` structures for binary patching
- Register patches in `processKext()` callbacks
- Never call blocking or sleeping functions from interrupt context
- Use `DBGLOG`, `SYSLOG` macros (Lilu) for logging; never `printf`/`IOLog` directly

### Info.plist Requirements

Every kext must have a valid `Info.plist` with:
- `CFBundleIdentifier` — reverse-DNS, e.g. `com.mouhamedn.goodbyebigslow2`
- `CFBundleVersion` and `CFBundleShortVersionString`
- `OSBundleLibraries` declaring exact Lilu version compatibility
- `IOKitPersonalities` if the kext matches IOKit devices

### Commits

- Use imperative mood: `Add MSR patching for Coffee Lake`, `Fix race on kext unload`
- Keep commits focused — one logical change per commit
- Do not commit build artifacts (`.kext` bundles, `build/` directories)

### Branch Strategy

- `main` — stable, release-ready
- `claude/<description>` — AI-assisted feature branches (current: `claude/add-claude-documentation-I2pe3`)
- Feature branches merge via PR; squash-merge preferred to keep `main` history clean

---

## Safety Notes

> **Kernel extensions run in ring 0. A bug can kernel panic the machine and corrupt the filesystem.**

- **Always test on a secondary/disposable machine or VM**, never the primary development machine
- Disable SIP (`csrutil disable` in Recovery Mode) on the test machine before loading unsigned kexts
- Use serial console or `nvram boot-args="debug=0x14e kext-dev-mode=1"` to capture panic logs
- Keep a bootable USB recovery drive available
- For hardware MSR writes (power management registers), verify register addresses against Intel SDM before use — writing incorrect values can cause permanent hardware damage on some platforms

---

## Related Projects & References

- [acidanthera/Lilu](https://github.com/acidanthera/Lilu) — Kernel patching framework this project builds on
- [Original GoodbyeBigSlow](https://github.com/linux-on-ibm-z/goodbyebigslow) — predecessor project
- [Apple Kext Programming Guide](https://developer.apple.com/library/archive/documentation/Darwin/Conceptual/KEXTConcept/KEXTConceptIntro/introduction.html)
- [Intel SDM Volume 3B](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) — MSR reference for power management registers

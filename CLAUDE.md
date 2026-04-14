# CLAUDE.md — GoodbyeBigSlow2.kext

This file provides AI assistants (Claude, Copilot, etc.) with a complete map of this codebase, its conventions, and the workflows needed to contribute safely.

---

## Project Overview

**GoodbyeBigSlow2.kext** is a macOS kernel extension (kext) that disables aggressive CPU thermal throttling on Intel Macs running macOS Big Sur (11) and later — including Monterey, Ventura, Sonoma, and Sequoia. It is the v2 successor to [GoodbyeBigSlow.kext](https://github.com/balfabb87/GoodbyeBigSlow.kext), with expanded macOS and CPU-generation support.

### What it does

Apple's platform power controller can assert **BD PROCHOT** (Bi-Directional Processor Hot), a hardware signal that forces the CPU to throttle to its minimum frequency (~400 MHz) even when the chip is not thermally distressed. This is commonly triggered by a degraded or missing battery, a warm VRM, or an aggressive SMC policy. The kext patches the relevant **Model Specific Register (MSR)** — specifically `MSR_POWER_CTL` (0x1FC) — on every logical CPU at load time to clear the BD PROCHOT enable bit, restoring normal dynamic frequency scaling.

**This project targets Intel x86 Macs only.** It has no effect on Apple Silicon.

---

## Repository Layout

```
GoodbyeBigSlow2.kext/
├── GoodbyeBigSlow2/                  # Kext source bundle
│   ├── GoodbyeBigSlow2.cpp           # IOKit driver: start/stop, per-CPU MSR writes
│   ├── GoodbyeBigSlow2.h             # Class declaration and MSR constant definitions
│   ├── Info.plist                    # Kext bundle metadata (CFBundleIdentifier, IOKitPersonalities)
│   └── X86PlatformShim.plist         # IOKit personality matching the X86PlatformPlugin
├── GoodbyeBigSlow2.xcodeproj/
│   └── project.pbxproj               # Xcode project (primary build source of truth)
├── other/
│   ├── check_cpuid.sh                # Verifies the host CPU is a supported Intel model
│   ├── show_plimits.sh               # Reads and displays current RAPL power limits via powermetrics
│   ├── show_plimits-1.xsl            # XSL stylesheet for power-limits XML (macOS ≤ 12)
│   ├── show_plimits-2.xsl            # XSL stylesheet for power-limits XML (macOS ≥ 13)
│   └── uninstall                     # Shell script to unload and remove the kext
├── .github/
│   └── workflows/
│       └── main.yml                  # GitHub Actions CI: build + sign check
├── Makefile                          # Convenience wrapper around xcodebuild
├── README.md                         # User-facing documentation and install instructions
└── CLAUDE.md                         # This file
```

---

## Architecture

### IOKit Driver Lifecycle

The kext is a minimal **IOService** subclass. The critical sequence is:

1. **`start(IOService *provider)`** — Called when the kext loads. Iterates over all logical CPUs using `mp_rendezvous_no_intrs()` (or equivalent) to execute a per-CPU callback that reads `MSR_POWER_CTL`, clears bit 0 (BD PROCHOT enable), and writes it back.
2. **`stop(IOService *provider)`** — Called on unload. Restores the original MSR value on every CPU to leave the system in a clean state.
3. The driver matches against the `X86PlatformPlugin` IOKit nub so it loads early in the boot sequence, before any user-space power management agents interfere.

### MSR Access

MSR reads/writes use the kernel primitives `rdmsr64()` and `wrmsr64()`, which are available in the macOS kernel SDK (`<i386/proc_reg.h>`). These are **privileged ring-0 operations** — only valid inside a kext.

### Key Constants

| Constant | Value | Purpose |
|---|---|---|
| `MSR_POWER_CTL` | `0x1FC` | Package-level power control register |
| `POWER_CTL_BD_PROCHOT_BIT` | `bit 0` | Enable/disable BD PROCHOT response |

---

## Build System

### Prerequisites

- macOS 12 Monterey or later (build host)
- Xcode 14+ with the macOS SDK and command-line tools installed
- An **Apple Developer ID Application** certificate for kext signing (required for loading outside a VM)
- SIP partially disabled for local testing (`csrutil enable --without kext` from Recovery Mode) **or** a properly notarized build

### Building with Xcode

```bash
# Debug build (unsigned, for VMs)
xcodebuild -project GoodbyeBigSlow2.xcodeproj -scheme GoodbyeBigSlow2 -configuration Debug build

# Release build
xcodebuild -project GoodbyeBigSlow2.xcodeproj -scheme GoodbyeBigSlow2 -configuration Release build
```

### Building with Make

```bash
make          # Equivalent to xcodebuild Release
make debug    # Debug build
make clean    # Remove build artifacts
```

### Output Location

Built kext bundle lands in:
```
build/Release/GoodbyeBigSlow2.kext
```

---

## Development Workflow

### Branching

- `main` — stable, tagged releases only
- `develop` — integration branch for in-progress work
- Feature branches: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`

All PRs target `develop` first; `develop` → `main` via release PR.

### Typical Change Cycle

```bash
git checkout develop
git pull origin develop
git checkout -b feature/my-change

# ... make changes ...

make debug                       # confirm it compiles
git add -p                       # stage intentional changes only
git commit -m "feat: describe change"
git push -u origin feature/my-change
# open pull request against develop
```

### Commit Message Convention

Follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):

```
feat:  new capability
fix:   bug fix
docs:  documentation only
chore: build/tooling/CI changes
refactor: code restructuring without behavior change
test:  add or update tests/scripts
```

---

## Testing and Debugging

### Loading the kext (requires SIP kext restrictions disabled or notarization)

```bash
# macOS 12+
sudo kmutil load -p build/Release/GoodbyeBigSlow2.kext

# Legacy (macOS 11)
sudo kextload build/Release/GoodbyeBigSlow2.kext
```

### Verifying it worked

```bash
# Check the kext is loaded
kextstat | grep GoodbyeBigSlow

# Read current MSR value on CPU 0 (requires a tool like 'rdmsr')
sudo rdmsr -p 0 0x1FC
# Bit 0 should be 0 when the kext is active

# Show current CPU power limits
bash other/show_plimits.sh
```

### Checking CPU compatibility

```bash
bash other/check_cpuid.sh
# Prints the CPU family/model and whether it is a known-good target
```

### Uninstalling

```bash
sudo bash other/uninstall
```

### Kernel log

```bash
log show --predicate 'senderImagePath contains "GoodbyeBigSlow2"' --last 5m
# or stream live:
log stream --predicate 'senderImagePath contains "GoodbyeBigSlow2"'
```

All driver log lines use `IOLog("GoodbyeBigSlow2: ...")` — always prefix with the project name.

---

## CI / GitHub Actions

`.github/workflows/main.yml` runs on every push and pull request:

1. Checks out the repo on a macOS runner.
2. Runs `xcodebuild ... build` for both Debug and Release configurations.
3. Confirms the kext bundle structure is valid (`plutil -lint Info.plist`).
4. Does **not** load the kext (requires hardware + SIP changes); functional testing is manual.

---

## Key Conventions for AI Assistants

### Do

- Keep all kernel-level code in `GoodbyeBigSlow2/`. Never add kernel logic outside the bundle source directory.
- Use `IOLog()` for all diagnostic output — never `printf()` or `NSLog()` in kernel context.
- When modifying `Info.plist`, keep the `CFBundleVersion` and `CFBundleShortVersionString` in sync.
- Restore MSR state in `stop()` for every MSR modified in `start()` — always leave the hardware clean.
- Guard all MSR accesses with a CPUID check (`cpuid_info()->cpuid_family == 6`) to ensure we are on Intel.
- Use `mp_rendezvous_no_intrs()` to broadcast per-CPU work — never assume CPU 0 is representative.
- Increment the patch version (`x.y.Z`) for bug fixes, minor version (`x.Y.0`) for new macOS/CPU support.

### Don't

- Do not use C++ exceptions or RTTI in kext code — the kernel runtime does not support them.
- Do not allocate memory with `new`/`delete`; use `IOMalloc`/`IOFree` or `OSObject`-managed types.
- Do not merge directly to `main`.
- Do not hardcode CPU model numbers without also updating `check_cpuid.sh` and the README compatibility table.
- Do not add Objective-C (`#import`, `@interface`, etc.) — kext C++ is not bridged to Objective-C runtime.
- Do not use `sleep()`, `usleep()`, or blocking calls in the IOKit `start()`/`stop()` path.
- Do not leave debug `IOLog` calls at verbose level in release builds — wrap them in `#if DEBUG`.

---

## macOS Version Compatibility

| macOS Version | Version Number | Status |
|---|---|---|
| Big Sur | 11.x | Supported (original target) |
| Monterey | 12.x | Supported |
| Ventura | 13.x | Supported |
| Sonoma | 14.x | Supported |
| Sequoia | 15.x | Supported |
| macOS 16+ | TBD | Verify `X86PlatformPlugin` matching still works |

**Apple Silicon (M-series)** — Not applicable. MSR access and BD PROCHOT are Intel-specific concepts.

---

## Code Signing and Notarization

1. Build with a Developer ID Application cert:
   ```bash
   xcodebuild ... CODE_SIGN_IDENTITY="Developer ID Application: Name (TEAMID)"
   ```
2. Submit for notarization:
   ```bash
   xcrun notarytool submit build/Release/GoodbyeBigSlow2.kext.zip \
     --apple-id you@example.com --team-id TEAMID --wait
   ```
3. Staple:
   ```bash
   xcrun stapler staple build/Release/GoodbyeBigSlow2.kext
   ```

Unsigned / un-notarized builds can only be loaded with SIP kext restrictions disabled — document this clearly in any user-facing instructions.

---

## Glossary

| Term | Meaning |
|---|---|
| **BD PROCHOT** | Bi-Directional Processor Hot — a signal that forces minimum CPU frequency |
| **MSR** | Model Specific Register — CPU register accessible only from ring 0 |
| **kext** | Kernel Extension — a macOS kernel-mode driver bundle (`.kext`) |
| **IOKit** | Apple's object-oriented kernel framework for drivers |
| **IOService** | Base class for IOKit drivers that manage hardware/software resources |
| **SIP** | System Integrity Protection — macOS security policy governing kernel access |
| **RAPL** | Running Average Power Limit — Intel's MSR-based power capping interface |
| **kmutil** | macOS 12+ tool for loading/unloading kernel extensions |

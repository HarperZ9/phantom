<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/HarperZ9/phantom/main/docs/art/hero-dark.svg">
  <img src="https://raw.githubusercontent.com/HarperZ9/phantom/main/docs/art/hero-light.svg" alt="phantom: Audit and rotate hardware identifiers with exact backup and revert. Bundles of fine lines carry the work through 5 stations, audit, generate, apply, validate and revert, along a sweeping path into a bright core." width="100%">
</picture>

<p align="center">
  Part of the <a href="https://harperz9.github.io/">HarperZ9 five-flagship ecosystem</a> |
  Flagships: <a href="https://github.com/HarperZ9/buildlang">BuildLang</a> &amp; <a href="https://github.com/HarperZ9/flywheel">The Flywheel</a> |
  <a href="https://harperz9.github.io/">Sovereign Epistemics Stack</a>
</p>

# phantom

Audit and rotate operating-system hardware identifiers with deterministic vendor-consistent profiles, pre-write typed backups, exact one-command revert, and a sealed-policy local model boundary gateway (`phantom boundary`).

[![version: 1.1.1](https://img.shields.io/badge/version-1.1.1-e6e1d6?style=flat-square&labelColor=1a1712)](https://github.com/HarperZ9/phantom/releases/latest)
[![CI](https://github.com/HarperZ9/phantom/actions/workflows/ci.yml/badge.svg)](https://github.com/HarperZ9/phantom/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-Phantom_Proprietary_License-e6e1d6?style=flat-square&labelColor=1a1712)](https://github.com/HarperZ9/phantom/blob/main/LICENSE)

## Tools Are Philosophy

User sovereignty over a personal workstation begins with knowing what local software reads from your hardware and controlling what leaves your machine. Installed applications, telemetry SDKs, and local model clients routinely inspect OS-exposed machine GUIDs, installation timestamps, network MAC prefixes, and raw device tables without surfacing an inventory to the owner. `phantom` turns opaque host fingerprinting into an explicit, auditable, and reversible discipline: `phantom audit` inspects seven hardware and OS identifier sources without elevation, `phantom profile generate` derives vendor-authentic profiles deterministically from a single SHA-256 + ChaCha20 seed, `phantom apply` records a typed pre-write backup before mutating a single OS key, `phantom revert` restores the exact original state on demand or during uninstall, and `phantom boundary` enforces sealed-policy approvals on outbound local LLM traffic.

Inside Zain Dana Harper's Sovereign Epistemics Stack ([harperz9.github.io](https://harperz9.github.io/)), `phantom` operates as the native host-telemetry and local-boundary companion paired with [`BuildLang v2.1.0`](https://github.com/HarperZ9/buildlang) (`GAPS=0` self-hosted Stage-2 zero-C compiler, `BuildOS` zero-C microkernel, `Debuild` `192,797` funcs/s binary lifter, and `N100` `83.8M` ticks/s hardware/kinematics sentinel), [`The Flywheel v2.2.0`](https://github.com/HarperZ9/flywheel) (`31` consolidated packages, `115/115` Three-Plate Oracle recall, `Data Forge` `283.7k` rows/s Merkle-sealed privacy/egress controls), [`The Playground / Superframe v2.1.0`](https://github.com/HarperZ9/superframe) (`40/40` BLD + `600/600` 5-backend GPU shaders + `N102` + `N99` + `254/254` Wave 2 DAW), [`RAW DX12 v7.1.0`](https://github.com/HarperZ9/raw) (`583/583` runtime checks), and [`The Commons / CMMNS v3.12.0`](https://github.com/HarperZ9/cmmns) (`465,147` multimodal records + RFC 6962 `cib-verify`).

## Platform Overview

Phantom is a Rust systems CLI and boot-reapply service for Windows and Linux:

- **Windows (`Layer 2`):** Rotates five machine-wide OS registry identifiers (`MachineGuid`, `HwProfileGuid`, SQM `MachineId`, `ProductId`, and `InstallDate`) after recording every original value and registry data type to disk.
- **Linux (`Layer 2`):** Rotates `/etc/machine-id` (and `/var/lib/dbus/machine-id`), `/etc/hostname` + live `sethostname()`, and the link-layer MAC address of each physical network interface, with `phantom.service` reapplying transient link state across reboots.
- **Cross-Layer Profile Coherence:** Every generated profile models firmware and bus-level identifiers (`SMBIOS` board/system serials, NVMe/SATA disk serials, PCI GPU IDs, `TPM` vendor strings, and `EDID` display codes) using real vendor prefixes, OUI allocations, and character-set rules so profiles remain structurally consistent across layers. `v1.1.1` applies `Layer 2` OS identifiers in production and validates all seven sources side by side (see [Architectural Scope](#architectural-scope)).
- **Authorized Host Policy:** Built for machines you own or are expressly authorized to test. Its Terms of Use prohibit fraud or unauthorized evasion and never target anti-cheat or fraud-detection infrastructure.

## Who Uses Phantom

- **Privacy engineers and security researchers** auditing which host identifiers desktop software reads and measuring behavior across clean profile rotations.
- **QA and release-engineering teams** testing fresh-machine onboarding, licensing flows, and hardware-profile edge cases on bare metal without reimaging hosts.
- **Red teams and penetration testers** resetting OS-level test-rig state cleanly between authorized engagements.
- **Forensic and incident-response analysts** controlling OS-visible host identity inside repeatable analysis environments.

![Eight stages of applying a hardware identity: audit, generate, consistent, capture, backup, write, validate, and revert. The audit reads seven identifier sources and writes nothing. Generate hashes one seed string with SHA-256 and uses the result to key a ChaCha20 stream, so the same seed rebuilds the same identity on any machine. The generated values stay internally consistent: a Samsung disk serial carries Samsung's format, and an Intel network adapter takes one of the registered Intel prefixes. Capture reads each live registry value together with the type it is stored under, because a string written where a number belongs corrupts the value. The backup is saved to disk before a single write happens. Then the identifiers are written: five registry values on Windows, three on Linux. Validate re-reads every source and compares it field by field. Revert restores each original at the type it was recorded under. Three outcomes: originals kept, nothing written, and modeled only.](docs/art/apply-lane.svg)

## Five-Stage Core Workflow (`v1.1.1`)

- **Audit.** Reads seven independent sources (`SMBIOS` raw firmware tables, Windows registry / Linux machine files, disks, network adapters, GPUs, display `EDID`, and `TPM`) and emits human-readable or `--json` inventories without elevation or writes.
- **Generate.** Expands one seed string via `SHA-256` into a deterministic `ChaCha20` stream that populates authentic vendor formats (`Samsung` disk serials, registered `Intel`/`Realtek`/`Broadcom`/`Qualcomm` MAC OUIs, real `NVIDIA`/`AMD` PCI device IDs). Identical seeds rebuild identical profiles on any machine.
- **Apply.** Captures live OS values alongside their exact storage types, flushes the backup to disk before the first write, and applies `Layer 2` identifiers. Subsequent applies preserve the original baseline backup so `revert` always restores true hardware-install originals.
- **Validate.** Independently re-reads all seven sources (parsing raw `SMBIOS` bytes directly rather than trusting OS summary caches) and diffs every field as `match`, `mismatch`, or `unavailable`.
- **Revert.** Restores each original identifier under its recorded registry/file type. Uninstallation triggers `revert` automatically before removing binaries.

Note on host side effects: applications that bind local activation state to `MachineGuid` or `/etc/machine-id` will observe a new OS identity while a profile is active, and `systemd-networkd` configurations using machine-id-derived DHCP client identifiers may receive a new lease until reverted.

## How It Compares

- **Single-identifier utilities (`macchanger`, Technitium MAC Changer)** rotate only network MACs without coordinated machine-id/registry rotation, seeded cross-vendor profiles, or unified backup/revert.
- **Manual OS commands (`systemd-machine-id-setup`, `hostnamectl`, `regedit`)** mutate live state in place without pre-write typed backups, seven-source validation diffs, or one-command rollback.
- **Windows `Sysprep`** performs a destructive, one-way imaging generalization; Phantom rotates live OS identifiers non-destructively and reverts cleanly in seconds.
- **Full hypervisors (`Hyper-V`, `QEMU/KVM`, `VMware`)** virtualize firmware and virtual disks inside a guest OS; Phantom operates directly on the bare-metal host without hypervisor overhead, pairing deterministic OS-layer rotation with pre-write backup and exact revert.
- **Browser anti-fingerprinting (`Tor Browser`, `Brave`)** scopes protection to web origins; Phantom governs the OS-level identifiers read by native desktop binaries and services.

## Getting Started

### Windows User Quickstart (Portable ZIP or MSI)

Unzip `phantom-v1.1.1-x86_64-pc-windows-msvc.zip` and run read-only auditing and profile generation from any standard terminal (no elevation required):

```powershell
phantom --version                       # phantom 1.1.1
phantom audit                           # read-only 7-source inventory
phantom profile generate my-profile --seed "any memorable string"
phantom profile list
phantom validate my-profile             # compares live host against my-profile
```

If installing via `PhantomSetup-v1.1.1.msi` from [Releases](https://github.com/HarperZ9/phantom/releases), verify the SHA-256 digest against `SHA256SUMS.txt` first:

```powershell
certutil -hashfile PhantomSetup-v1.1.1.msi SHA256
```

The MSI installs `phantom.exe`, the boot-reapply service `phantom-svc.exe`, and `phantom-tray.exe` under `Program Files\Phantom`. Run `apply` and `revert` from an Administrator shell:

```powershell
phantom apply my-profile --layers 2     # elevated: backup originals + apply Layer 2
phantom validate my-profile
phantom revert                          # elevated: restore exact originals
```

### Linux User Quickstart (`.deb`, `.rpm`, or Portable Tarball)

Install via native package manager or tarball (`apply` and `revert` require root; link-layer MAC rotation uses `iproute2`):

```bash
# Debian / Ubuntu
sudo apt-get install ./phantom_1.1.1-1_amd64.deb

# Fedora / RHEL / openSUSE
sudo dnf install ./phantom-1.1.1-1.x86_64.rpm

# Portable tarball on any systemd distribution
tar -xzf phantom-1.1.1-x86_64-linux.tar.gz && cd phantom-1.1.1-x86_64-linux && sudo ./install.sh
```

Installing registers `phantom.service` for boot-time MAC persistence while leaving host identifiers untouched until you explicitly invoke `apply`:

```bash
phantom --version
phantom audit                           # read-only
phantom profile generate my-profile --seed "any memorable string"
sudo phantom apply my-profile           # backup + rotate machine-id, hostname, and MAC
phantom validate my-profile
sudo phantom revert                     # restore exact originals
```

See [`docs/linux-install.md`](docs/linux-install.md) and [`docs/linux-vm-dogfood.md`](docs/linux-vm-dogfood.md) for full power-cycle verification logs.

### Developer Verification Walkthrough (Build, Art Gate, and Rust Suites)

Phantom pins its architecture diagrams (`docs/art/*.svg`) to deterministic JSON specifications (`docs/art/phantom.art.json`) and verifies every vendor count, OUI prefix, and stage claim directly against the Rust source tree in `phantom-cli/tests/repo_art.rs`:

```bash
# 1. Verify deterministic SVG artwork rendering, layout bounds, and README alt-text parity
python3 tools/check_repo_art.py

# 2. Verify code-to-diagram truth assertions (7 readers, 18 OUIs, vendor tables, seeded ChaCha20)
cargo test --package phantom-cli --test repo_art

# 3. Run full workspace Rust tests (apply/revert roundtrip, boundary gateway policy, IPC, license)
cargo test --workspace
```

![Twelve rows covering what a generated profile holds and where each part gets its shape. The seed is one string, hashed with SHA-256 into a ChaCha20 stream, so the same seed rebuilds the same identity on any machine. Four board vendors, ASUSTeK, Gigabyte, Micro-Star and ASRock, each carrying its own serial prefix, length, character set and BIOS vendor string. Four disk vendors, Samsung, Western Digital, Seagate and Crucial. Four network vendors, Intel, Realtek, Broadcom and Qualcomm, drawn from eighteen registered OUI prefixes rather than random leading bytes. Fourteen GPU models, eight NVIDIA and six AMD, each with the real PCI device id it carries. Four TPM vendors and seven display vendors under the three letter EDID codes the standard assigns. On Windows five registry values are applied: MachineGuid, HwProfileGuid, MachineId, ProductId and InstallDate, four strings and one number. On Linux three identifiers are applied: machine id, hostname, and the MAC of each physical interface. The accented row is the computer name, which is modeled and deliberately not applied, because writing it at the registry level alone desyncs the machine name and breaks shutdown and WMI. The backup is written before any value changes, and a second apply keeps the first one. Profile limits run two, fifty, and unlimited across the three tiers.](docs/art/identity-table.svg)

## Layer-2 Identifier Coverage

At `Layer 2`, `phantom apply` rotates OS-managed identifiers that userland applications query and that can be backed up and restored byte-for-byte without flashing firmware:

**Windows (`5` registry identifiers):**

| Identifier | Registry Path |
|:-|:-|
| `MachineGuid` | `HKLM\SOFTWARE\Microsoft\Cryptography\MachineGuid` |
| `HwProfileGuid` | `HKLM\SYSTEM\CurrentControlSet\Control\IDConfigDB\Hardware Profiles\0001` |
| `MachineId` | `HKLM\SOFTWARE\Microsoft\SQMClient\MachineId` |
| `ProductId` | `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProductId` |
| `InstallDate` | `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\InstallDate` |

`ComputerName` is modeled in profiles and intentionally left untouched on Windows at `Layer 2` so direct registry edits never desynchronize NetBIOS/WMI state or `Restart-Computer`.

**Linux (`3` host identifiers):**

| Identifier | System Location |
|:-|:-|
| `machine-id` | `/etc/machine-id` and `/var/lib/dbus/machine-id` |
| `hostname` | `/etc/hostname` and live `sethostname()` |
| `MAC` (per physical NIC) | `ip link set dev <if> address` |

## Tiers and Licensing

Phantom runs out of the box on the **Free** tier (including the boot-time reapply service and `Layer 2` rotation for up to two saved profiles):

| Tier | Active Layers | Saved Profiles |
|:-|:-|:-|
| Free | Layer 2 | 2 |
| Pro | All shipped layers | 50 |
| Enterprise | All shipped layers | Unlimited |

Activate Pro or Enterprise HMAC-signed machine keys via `phantom license request` and `phantom license activate <key> [--accept-tou --acknowledge-privacy-notice]`. Details in [`docs/user/licensing.md`](docs/user/licensing.md).

## CLI Reference and Local Boundary Gateway

```text
# Audit & Profiles
phantom audit [--json]
phantom profile generate <name> [--seed "memorable-string"]
phantom profile show <name> | list | export <name> | import <file> | delete <name>

# Apply, Validate, Revert (elevated on Windows, root on Linux)
phantom apply <name> --layers 2
phantom validate <name>
phantom revert
phantom status [--json]

# Boundary Gateway (sealed-policy local model disclosure control)
phantom boundary content-id --session <id> --content request.json
phantom boundary seal --policy policy.unsigned.json --out policy.sealed.json
phantom --json boundary check --policy policy.sealed.json --session <id> --content request.json
phantom boundary serve --policy policy.sealed.json --listen 127.0.0.1:43117

# Configuration, Licensing, and Integrity
phantom config show | path | set <key> <value>
phantom license request | activate <key> | status | fingerprint | deactivate
phantom privacy-notice | tou | self-check | tamper-report
```

Configuration precedence (`PHANTOM_*` env vars > `<data_dir>/config.json` > compiled defaults):

| Variable | Default (Windows) | Default (Linux) | Description |
|:-|:-|:-|:-|
| `PHANTOM_DATA_DIR` | `%ProgramData%\Phantom` | `/var/lib/phantom` | Store for profiles, logs, config, pre-write backups, and license state |
| `PHANTOM_LOG_LEVEL` | `info` | `info` | `trace`, `debug`, `info`, `warn`, `error` |
| `PHANTOM_CONFIG` | `<data_dir>/config.json` | `<data_dir>/config.json` | Explicit config file override |
| `PHANTOM_TELEMETRY` | `false` | `false` | Opt-in diagnostics (`false` by default) |

## Privacy and Sealed Boundary Gateway

Phantom makes zero outbound network calls by default. Optional license heartbeat callbacks run only if an explicit callback URL is configured (`phantom config set phone_home_enabled false` disables at any time) and transmit zero hardware fingerprints, profile contents, or host identifiers; see [`docs/user/privacy.md`](docs/user/privacy.md).

`phantom boundary` (`phantom-boundary/`) provides an opt-in local loopback gateway (`127.0.0.1`) governing outbound `POST /v1/chat/completions` payloads from local AI clients. It enforces exact-body cryptographic policy approvals against a sealed session policy and writes content-free local audit receipts; see [`docs/boundary-gateway.md`](docs/boundary-gateway.md).

![Eight stages of validating an applied identity: sources, firmware, registry, devices, expect, compare, status, and report. Seven readers run, each one independent of the others. The firmware reader parses the SMBIOS table out of its raw bytes rather than asking an operating system service for a summary. The registry reader reads back the five Layer 2 values. The device readers enumerate disks, network adapters, GPUs, displays, and the TPM. Against each reading stands the profile field that identifier is supposed to carry. The two are compared, and each field lands on match, mismatch, or unavailable. The result is a diff a person can read, or the same content in the stable JSON envelope. Three outcomes: match, mismatch, and unavailable.](docs/art/validate-lane.svg)

## Ecosystem Integration and BuildLang v2.1.0 Migration Bridge

`phantom` integrates directly as the host-boundary and hardware-telemetry discipline inside Zain Dana Harper's Sovereign Epistemics Stack:

- **`BuildLang v2.1.0` Systems, `BuildOS`, `Debuild`, and `N100` Bridge:** Pairs OS-level telemetry auditing and `phantom boundary` local gateway policies with [`BuildLang v2.1.0`](https://github.com/HarperZ9/buildlang) (self-hosted Stage-2 zero-C compiler, `GAPS=0`, beating `gcc -O3` and `rustc -O3`), specifically complementing the `BuildOS` capability-enforced zero-C microkernel, `Debuild` (`192,797` funcs/s binary lifter for static inspection of binary hardware-query imports), and the `N100` (`83.8M` ticks/s) deterministic hardware and kinematics integrity sentinel. Through `BuildSDK` (`N109`) and `buildc port`, Phantom's deterministic `SHA-256` + `ChaCha20` vendor-profile generator, raw `SMBIOS`/`EDID` binary parsers, and `phantom-boundary` sealed-policy receipt verifiers map cleanly to zero-C `.bld` modules.
- **`The Flywheel v2.2.0` Egress & Receipt Sealing:** Connects `phantom boundary` content-free approval receipts with [`The Flywheel v2.2.0`](https://github.com/HarperZ9/flywheel) (`31` consolidated packages, `115/115` Three-Plate Oracle recall, `Data Forge` `283.7k` rows/s Merkle-sealed privacy and egress gates) and [`The Commons / CMMNS v3.12.0`](https://github.com/HarperZ9/cmmns) (`465,147` multimodal records + RFC 6962 `cib-verify`).
- **Bare-Metal Graphics & Audio Companion (`Superframe v2.1.0` & `RAW DX12 v7.1.0`):** Operates alongside [`The Playground / Superframe v2.1.0`](https://github.com/HarperZ9/superframe) (`40/40` BLD + `600/600` 5-backend GPU shaders) and [`RAW DX12 v7.1.0`](https://github.com/HarperZ9/raw) (`583/583` runtime checks) for deterministic hardware-level diagnostics.

## Clean Uninstall and System Requirements

Uninstalling on Windows (`Settings > Apps` / MSI) or Linux (`apt-get remove phantom`, `dnf remove phantom`, or `sudo ./uninstall.sh`) automatically reverts any active `Layer 2` profile from backup before removing the service.

- **Windows:** Windows 10 `22H2` or Windows 11 `23H2`+ (`x86-64`); Administrator privileges for install, `apply`, and `revert`.
- **Linux:** `x86-64` systemd distribution; root privileges for `apply` and `revert`; `iproute2` for link-layer MAC rotation.

## Architectural Scope

- **Production `Layer 2` Path:** `v1.1.1` ships end-to-end `Layer 2` rotation, 7-source raw validation, boot persistence, `phantom boundary`, and automatic uninstall revert across Windows and Linux. `Layer 1` (`phantom-driver/` Windows kernel filter) and `Layer 0` (`phantom-dxe/` UEFI module) live in-tree as architectural scaffolds under staged verification and are not enabled in `v1.1.1` release builds (see [`docs/kernel-driver-review.md`](docs/kernel-driver-review.md) and [`docs/windows-driver-signing.md`](docs/windows-driver-signing.md)).
- **Artifact Verification:** All Windows and Linux release archives publish `SHA256SUMS.txt` manifests; verify digests before installation (Windows MSI packages trigger a standard SmartScreen prompt before EV code-signing certificate enrollment).
- **Authorized Machines Only:** Licensed strictly for hosts owned by the operator or covered by explicit written test authorization.

## License

Proprietary. See [LICENSE](LICENSE).

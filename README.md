# ADx Kernel

**Prebuilt Android kernel packages for Xiaomi Redmi K20 Pro (raphael / raphaelin).**

> Community-maintained release repository. Flashing a kernel modifies a critical boot component and can prevent a device from booting. Read the compatibility notes and keep a known-good boot image/ROM backup before proceeding.

## Release: 27 November 2026

- **Kernel version:** 4.14.357
- **Device identifiers in installer:** `raphael`, `raphaelin`
- **Available variants:** Air, Pro and Max
- **Package type:** Prebuilt AnyKernel-style ZIP installers

| Variant | Package | SHA-256 |
|---|---|---|
| Air | `ADx-Kernel-Air-Raphaelin-4.14.357.zip` | See [`checksums/SHA256SUMS`](checksums/SHA256SUMS) |
| Pro | `ADx-Kernel-Pro-Raphaelin-4.14.357.zip` | See [`checksums/SHA256SUMS`](checksums/SHA256SUMS) |
| Max | `ADx-Kernel-Max-Raphaelin-4.14.357.zip` | See [`checksums/SHA256SUMS`](checksums/SHA256SUMS) |

Download packages from the [GitHub Releases page](../../releases). Original uploaded ZIPs are preserved; their contents have not been rebuilt or modified.

## Package information inspected

The three installer scripts identify the kernel as **Azuronix Kernel by RAAJK20Pro**, kernel 4.14.357, and include device checks for `raphael` and `raphaelin`. Their installer banners identify the variants as Air, Pro and Max.

Embedded installer build dates:
- Air: `2026.11.24`
- Pro: `2026.11.23`
- Max: `2026.11.23`

These embedded dates differ from the repository release date (27 November 2026) and have intentionally not been altered.

The supplied release notes describe EEVDF + ATLAS scheduling, BakaSU, GPU frequency tuning, BBR3 + CAKE, ATLAS I/O, 60–90 Hz support and KCAL. These are maintainer-provided claims and have not been independently benchmarked or verified by this repository.

## Compatibility

The supplied notes claim Android 11–17 compatibility across MIUI, HyperOS and AOSP. The installer scripts do not encode a specific Android-version allowlist, so compatibility with every ROM/build is **not independently confirmed**. Check with the maintainer and community before flashing, especially across major Android or ROM-base changes.

## Installation

1. Confirm the exact device and ROM build. The installer accepts `raphael` and `raphaelin`; do not flash on another device.
2. Download the desired variant from [Releases](../../releases).
3. Verify its SHA-256 checksum against [`checksums/SHA256SUMS`](checksums/SHA256SUMS).
4. Keep a backup of the current boot image and a recovery/restore method available.
5. Follow the installer's instructions and the maintainer's support guidance. Do not mix Air, Pro and Max packages or their components.
6. If the device fails to boot, restore the known-good boot image or follow the ROM/device recovery procedure.

**Support:** [Azuronix Kernel Telegram](https://t.me/AzuronixKernel)

## Credits and licensing

The uploaded ZIPs contain AnyKernel3 scripts and a `LICENSE` file. Preserve the original notices and license terms when redistributing. The presence of the AnyKernel script license does not by itself establish the license/source compliance of every kernel component. Kernel source and corresponding GPL-required materials should be linked or provided by the original kernel maintainer before presenting this repository as a source-code repository.

## Repository scope

This is a **prebuilt-binary release repository**, not a kernel source tree and not a reproducible build environment. No source code, compiler configuration, CI build system, or independent device testing was supplied with these packages.

## Changelog

See [`docs/CHANGELOG.md`](docs/CHANGELOG.md).

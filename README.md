# Portable Wine 11.21 Staging — Black Ops 7 / Kronos Offline Edition

A self-contained, preconfigured Wine 11.21 Staging distribution with Black Ops 7–specific compatibility modifications for running the **Kronos offline client** on Linux.

The package includes a patched Wine build, DXVK, VKD3D-Proton, DXVK-NVAPI, and supporting compatibility components. It also includes scripts to configure a dedicated Wine prefix and launch the client.

## Features

- **Black Ops 7 compatibility:** Custom Wine and driver compatibility modifications.
- **Co-op support:** Includes compatibility changes for the game's LAN co-op functionality.
- **Graphics:** Bundled DXVK 3.1.1 and VKD3D-Proton 3.1.
- **NVIDIA support:** DXVK-NVAPI and automatic NVIDIA NGX runtime configuration for DLSS.
- **DLSS Frame Generation:** Includes an optional HAGS compatibility implementation. Tested with 2x Frame Generation on an RTX 4080 SUPER.
- **Performance tools:** NVIDIA shader-cache configuration and optional MangoHud monitoring.
- **Portable setup:** Uses a dedicated Wine prefix (`~/.wine-bo7` by default) without replacing system Wine.
- **Diagnostics:** Run logs and a log-collection script for troubleshooting.

## Compatibility and Testing

Tested environments include:

- Fedora, CachyOS, SteamOS
- Linux 6.x–7.x
- AMD Radeon GPUs using Mesa RADV
- NVIDIA RTX 4000-series GPUs
- Steam Deck

The documented DLSS and Frame Generation testing was performed on an NVIDIA RTX 4080 SUPER with driver 620.73.04 and a Ryzen 5 5600X.

Hardware and driver combinations may behave differently. Additional testing is welcome.

## Quick Start

To obtain Kronos download the Kronos Launcher from the Kronos discord: https://discord.gg/kronosmod

Below is the instructions to use the Wine build to run Kronos

1. Extract the archive.
2. Open a terminal in the extracted directory.
3. Run:

```bash
chmod +x ./run-kronos.sh
./run-kronos.sh "/path/to/KronosLauncher.exe"
```

The launcher automatically initializes the Wine prefix when needed, installs the bundled graphics components, applies the required configuration, and starts the executable.

For installing the Wine prefix to a different location:

```bash
./setup-prefix.sh /path/to/custom/prefix/location
```

## Support and Community

**IMPORTANT: DO NOT CONTACT THE ORIGINAL KRONOS DEVELOPERS FOR LINUX SUPPORT OR TROUBLESHOOTING.**

We are independent community members, not Kronos developers. Although we've worked to make the client run on Linux, we do not have access to its source code and cannot fix bugs or problems within the client itself.

The Kronos team does not provide Linux support or troubleshooting. This applies even to client-side bugs that also occur on Windows.

- **Issues caused by this Wine build or its Linux configuration:** Contact us through our Discord.
- **Issues within the Kronos client itself:** Please wait for the Kronos team to address them in a future client update. Do not send these reports or support requests to the Kronos developers.

**Community Discord:** https://discord.gg/ypjyjg5mvK

## Diagnostics

For problems with this Wine build, please use our Discord rather than contacting the original Kronos developers.

Each launch produces a log in the `logs/` directory. The newest 10 logs are retained by default.

To collect troubleshooting information:

```bash
./collect-logs.sh
```

This creates a compressed diagnostic archive containing relevant logs and system information. Personal settings and Steam-related identifiers are excluded from the collected text files.

When reporting a Wine-build issue in our Discord, include the diagnostic archive if requested. Client-side issues cannot be fixed by our team and should be left for a future Kronos client update.

## Important Notes

- The compatibility modifications target a specific version of the Kronos driver. A different driver build may not work.
- NVIDIA-specific features require a compatible NVIDIA GPU and installed driver.
- DLSS Frame Generation support is hardware-dependent.
- This package is intended for the Kronos offline client. It does not include Black Ops 7 game files or game assets.

## Licensing and LGPL Disclosure

**This distribution is currently not fully compliant with the LGPL licensing requirements applicable to its bundled Wine components.**

The package contains modified Wine binaries, but the complete corresponding source code and all materials required to satisfy the applicable LGPL source-distribution obligations are not included with this release.

This is a known licensing deficiency. It is being disclosed openly rather than represented as a compliant distribution. Publishing this notice does not remedy the missing source or make the distribution LGPL-compliant.

Other bundled third-party components may be subject to their own licenses. Please consult the notices and license information included in the archive.

## Disclaimer

This is an independently maintained compatibility project. It is not affiliated with or endorsed by Activision, Microsoft, WineHQ, or the developers of the bundled graphics components.

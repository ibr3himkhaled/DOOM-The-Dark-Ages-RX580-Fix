<div align="center">

# DOOM: The Dark Ages
## AMD Radeon RX 580 Compatibility Fix

**An independent Windows compatibility project for AMD Polaris graphics hardware.**

![GPU](https://img.shields.io/badge/GPU-RX_580_Series-ED1C24?style=for-the-badge&logo=amd&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![Graphics](https://img.shields.io/badge/API-Vulkan-AC162C?style=for-the-badge&logo=vulkan&logoColor=white)
![Architecture](./assets/amd-polaris-badge.svg)

**Developed and tested primarily on an AMD Radeon RX 580 Series.**

</div>

---

## ❤️ Support My Work

I'm **Ibrahim Khaled**, an independent developer researching graphics compatibility solutions that help older AMD GPUs run modern games.

These projects involve graphics API investigation, shader analysis, reverse engineering, debugging, and repeated testing on real hardware. They are developed independently and shared with the community free of charge.

Your support helps me dedicate more time and resources to maintaining existing fixes and researching new compatibility projects.

<div align="center">

### ☕ Support Development

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support_Me-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/ibr3himkhaled)

[![PayPal](https://img.shields.io/badge/PayPal-Donate-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/IbrahimKhaled011)

**The compatibility fix will remain free and publicly available.**

Thank you for supporting independent compatibility research. ❤️

</div>

---

## 🎮 Explore My Other Game Fixes

This is one of several independent AMD Polaris compatibility projects.

[**Browse my other game fixes on GitHub →**](https://github.com/ibr3himkhaled?tab=repositories)

---

## Overview

This project provides a custom **Windows graphics-compatibility solution for DOOM: The Dark Ages**, focused on getting the game to run on older AMD Polaris hardware that is not supported by the game's normal hardware requirements.

The primary target is the **AMD Radeon RX 580 Series (Polaris / GFX8)**.

The compatibility work uses a game-specific Vulkan compatibility layer and targeted handling of shader and graphics-pipeline behavior. The components are designed to work together as one fix; do not mix files from different builds or releases.

### Current Verified Result

- The game has been confirmed to launch into actual gameplay on the target RX 580 configuration.
- Extended gameplay sessions have been observed without the game exiting.
- The compatibility fix has been tested with the Steam build listed below.
- The developer has since resolved the performance bottleneck and reports **stable 60 FPS** on the tested RX 580 configuration.

> [!IMPORTANT]
> **The developer's current tested result is a stable 60 FPS on the RX 580 configuration.** Actual results may vary with the game scene, graphics settings, driver, and system configuration; the reported result is not a universal FPS guarantee.

> [!WARNING]
> **Hardware compatibility is verified only on the AMD Radeon RX 580 Series used for development and testing.** I do not guarantee that this fix will work on other GPU models or architectures, and I cannot take responsibility for compatibility failures on hardware that has not been tested.
>
> **4GB VRAM cards are not guaranteed to work**, including cards from the AMD Radeon RX 400 / RX 500 series. During my testing, the game used approximately **5GB of VRAM at the lowest observed point**. This is a developer-observed usage figure, not an official minimum requirement, but it means 4GB cards may run out of video memory and fail to work correctly.

---

## ⚠️ Supported Game Version

| Item | Verified Configuration |
|:---|:---|
| Game | DOOM: The Dark Ages |
| Game edition | Steam |
| Tested Steam Build ID | **`27066359`** |
| Platform | Windows |
| GPU target | AMD Radeon RX 580 Series |

> [!IMPORTANT]
> **Build ID `27066359` is the Steam build confirmed during testing.** Compatibility with other builds, future updates, or other game editions must not be assumed until they have been tested.

Game updates can change executable code, shaders, rendering behavior, or other components that affect compatibility. Check the release notes before updating or replacing the fix.

### Important Notes

- This project targets the **Steam edition** of DOOM: The Dark Ages.
- The confirmed build is Steam Build ID `27066359`.
- Do not use files from unrelated game fixes or older experimental builds.
- Keep all files from one release together.
- Back up any files before replacing or removing them.
- Report problems with the exact Steam Build ID and fix version.

---

## Features

- Windows-focused compatibility work for AMD Polaris / GFX8 hardware.
- Custom game-specific Vulkan compatibility layer.
- Targeted shader and SPIR-V compatibility handling.
- Graphics-pipeline and command-submission compatibility work.
- Testing on a real AMD Radeon RX 580 Series.
- Confirmed launch into actual gameplay on Steam Build ID `27066359`.
- Stable 60 FPS reported on the developer's tested RX 580 configuration.
- Release packages and installation instructions distributed through GitHub Releases when published.

The exact components and changes included in each version are documented in that release's notes.

---

## 📦 Download

Official downloads will be published through this repository's GitHub Releases page:

[⬇️ **Download DOOM: The Dark Ages — RX 580 Compatibility Fix**](https://github.com/ibr3himkhaled/DOOM-The-Dark-Ages-RX580-Fix/releases)

Download only the release package intended for the Steam edition. Each release should include its own version number, supported Steam Build ID, package contents, installation instructions, and known limitations.

> [!NOTE]
> A release is not considered available until an archive is attached to the GitHub Releases page. Do not download DLLs or replacement files from unofficial mirrors.

---

## Installation

Installation details can vary between releases as the compatibility layer and packaging evolve. Always follow the `INSTALL.md` file included with the exact release you downloaded.

General procedure:

1. Close the game before installing or updating the fix.
2. Download the Steam package from the official Releases page.
3. Extract the ZIP archive to a normal folder; do not run files from inside the archive.
4. Read the release's `INSTALL.md` and copy or configure only the files and locations specified there.
5. Keep all files from the same package together. Do not combine files from different releases.
6. Launch the game using the method documented by that release.

> [!WARNING]
> Do not guess installation paths, rename compatibility files, or delete existing game files. Back up files before replacing anything, and use the release-specific uninstall instructions to roll back safely.

---

## Updating or Removing the Fix

### Updating to a New Release

1. Close the game.
2. Check the new release's supported Steam Build ID and changelog.
3. Back up the currently installed compatibility files.
4. Follow the new release's update instructions.
5. Replace only the files identified by the release documentation.
6. Keep the new release's files together and do not mix them with older versions.

### Removing the Fix

1. Close the game.
2. Follow the `UNINSTALL.md` included with the installed release.
3. Remove only files installed by this compatibility fix.
4. Restore original files from the backup, where applicable.

Do not delete unrelated game files, Steam files, save data, or configuration files.

---

## How the Fix Works

DOOM: The Dark Ages relies on modern graphics functionality and behavior that can be problematic on older GPU architectures and driver paths.

This project implements a Windows-side, game-specific compatibility path that works at the Vulkan layer. The development work includes targeted handling of shader/SPIR-V compatibility and graphics-pipeline/command-buffer behavior that was found to affect the game's initialization and runtime on the target hardware.

The goal is to preserve the game's normal Windows/Steam installation while providing the compatibility adjustments needed for the tested Polaris configuration.

### Important Implementation Notes

- Use only the files supplied together in one official release.
- Do not replace individual DLLs with files from another project.
- Do not assume Linux-only solutions or drivers are part of this Windows package.
- Do not remove required components unless the release documentation explicitly instructs you to.
- Implementation details may change between releases; consult the matching changelog.

---

## Performance and Stability

The project has passed an important compatibility milestone: the game reaches actual gameplay on the target RX 580 system, and extended sessions have been observed without the game exiting.

The performance bottleneck has been addressed. The developer now reports **stable 60 FPS** on the tested RX 580 configuration. Results can vary by scene, resolution, settings, driver version, and system configuration.

Actual results can vary with scene complexity, graphics settings, driver behavior, CPU load, and the exact game build.

### Reporting Performance Problems

When reporting a performance issue, include:

- The approximate FPS and where it was measured.
- Whether the issue occurs in menus, during loading, or in gameplay.
- Graphics settings and resolution.
- GPU utilization, clock speed, and VRAM use, if available.
- CPU utilization and per-core load, if available.
- GPU driver version.
- Steam Build ID and compatibility-fix version.

Avoid changing several settings at once; reproducible measurements make performance issues easier to investigate.

---

## GPU Compatibility

| GPU | Compatibility Status |
|:---|:---|
| AMD Radeon RX 580 Series (tested configuration) | Verified development and testing target |
| AMD Radeon RX 400 / RX 500 Series with 4GB VRAM | Not guaranteed; not verified |
| Other AMD Polaris GPUs | Not verified |
| Other AMD GPU architectures | Not verified |
| NVIDIA GPUs | Not verified |
| Intel GPUs | Not verified |

> [!WARNING]
> Compatibility has only been verified on the tested RX 580 Series configuration. Do not assume that the fix will work on other cards, even when they belong to the same GPU generation.
>
> The game used approximately **5GB of VRAM at the lowest observed point during developer testing**. This is not an official minimum specification, but 4GB VRAM cards may not have enough memory to run the game reliably. Compatibility on RX 400 / RX 500 cards with 4GB VRAM is therefore not guaranteed.

---

## Tested Hardware and Software

| Component | Developer Test Configuration |
|:---|:---|
| GPU | AMD Radeon RX 580 Series 8GB GDDR5 |
| GPU Architecture | AMD Polaris / GCN 4 / GFX8 |
| CPU | Intel Core i5-12400F |
| RAM | 16GB |
| Operating System | Windows 11 Pro |
| AMD Driver | Adrenalin 26.5.2 |
| Game Edition | Steam |
| Steam Build ID | `27066359` |

These are the developer's tested configuration details, not minimum or universal requirements. Other systems have not been independently verified unless explicitly stated in a release note.

---

## Troubleshooting

### The Game Does Not Start

- Confirm that the installed game is the Steam edition.
- Verify that the installed Steam Build ID matches the build supported by your downloaded release.
- Re-read the release-specific installation instructions.
- Confirm that all required files from the same package are present.
- Check whether Windows Security or another security product quarantined a file.
- Restore the previous installation from your backup if the issue began after an update.

### The Game Starts but Crashes

- Record the Steam Build ID and fix version.
- Note whether the crash occurs during startup, loading, or gameplay.
- Include relevant crash logs or error messages, if available.
- Do not replace individual DLLs with files from another release.

### The Game Reaches Gameplay but Runs Slowly

The developer's current tested configuration reaches stable 60 FPS. If you experience lower performance, record the scene, resolution, settings, driver version, and available CPU/GPU utilization data when reporting the issue.

### The Fix Stops Working After a Steam Update

A game update may change the components that the compatibility fix relies on. Record the new Steam Build ID and check the Releases page for a version that explicitly supports it. Do not assume compatibility with an untested build.

### Rendering Errors or Missing Graphics

- Confirm that all files come from one release.
- Restore any files changed by unrelated mods.
- Record the affected scene and graphics settings.
- Include screenshots and logs where possible.

---

## Reporting Issues

Before opening an issue, include as many of these details as possible:

- GPU model and VRAM capacity.
- CPU and system RAM.
- Windows version.
- AMD graphics-driver version.
- Steam Build ID.
- Compatibility-fix release/version.
- Whether the game reaches gameplay.
- Whether the issue is a launch failure, crash, rendering problem, or performance problem.
- Reproduction steps, screenshots, and relevant logs.

[**Open a GitHub Issue**](../../issues)

Clear, reproducible reports are much more useful than a statement that the game simply does not work.

---

## Disclaimer

This is an independent, community-developed compatibility project. It is not affiliated with, endorsed by, or sponsored by id Software, Bethesda Softworks, ZeniMax Media, AMD, Microsoft, or Valve.

DOOM and all related names, trademarks, and game assets belong to their respective owners. This repository distributes compatibility components and documentation only; it does not include the game or copyrighted game assets.

Compatibility and performance are not guaranteed across every GPU, driver, operating-system configuration, or game update. Use the fix at your own discretion and keep backups before modifying game files.

---

## Credits

**Project Author:** [ibr3himkhaled](https://github.com/ibr3himkhaled)

Developed through independent graphics-compatibility research, Vulkan investigation, shader analysis, debugging, and testing focused on AMD Polaris hardware.

---

<div align="center">

**The compatibility fix will remain free and publicly available.**

Thank you for supporting independent development and older-GPU compatibility research.

</div>

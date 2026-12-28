<div align="center">

# DOOM: The Dark Ages
## AMD Radeon RX 580 Compatibility Layer

**A community-developed Vulkan compatibility layer for AMD Polaris GPUs.**

![GPU](https://img.shields.io/badge/GPU-AMD_RX_400%2F500-ED1C24?style=for-the-badge&logo=amd&logoColor=white)
![API](https://img.shields.io/badge/API-Vulkan-AC162C?style=for-the-badge&logo=vulkan&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![Status](https://img.shields.io/badge/Status-Working-28A745?style=for-the-badge)
![Target](https://img.shields.io/badge/Target-AMD_Polaris-ED1C24?style=for-the-badge)

**Built for the AMD Radeon RX 400 / RX 500 series with 4 GB and 8 GB of VRAM. Developed and tested on the AMD Radeon RX 580 2048SP 8GB.**

</div>

---

## ❤️ Support My Work

Hi, I'm **Ibrahim Khaled**, an independent developer from Egypt, working on compatibility fixes that help older AMD graphics cards run modern games.

Developing these projects takes countless hours of research, reverse engineering, graphics API investigation, shader analysis, debugging, and repeated testing. I dedicate my personal time and resources to finding solutions that allow people with older hardware to enjoy modern games.

I want to be completely honest with you. **Life in Egypt has become extremely difficult financially, and I'm struggling to cover my living expenses while trying to continue this independent development work.**

I genuinely love what I do, and I want to continue developing compatibility fixes, supporting more games, and helping the gaming community. However, maintaining these projects and continuing development has become increasingly difficult without financial support.

**I genuinely need your financial support to keep going.**

Your contributions will help me cover my living expenses, dedicate more time to development, maintain existing projects, and continue researching compatibility solutions for older AMD GPUs.

<div align="center">

### ☕ Support Development

**Your financial support can make a real difference in helping me continue this work.**

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support_Me-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/ibr3himkhaled)

[![PayPal](https://img.shields.io/badge/PayPal-Donate-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/IbrahimKhaled011)

**My compatibility fixes will remain free and publicly available.**

Your support helps me continue doing what I love, improve existing projects, and bring more compatibility fixes to the community.

**Thank you for believing in my work and helping me move forward. ❤️**

</div>

---

## 🎮 Explore My Other Game Fixes

Looking for compatibility fixes for other games?

Check out my GitHub repositories to discover more game fixes and compatibility projects.

[**Browse All My Game Fixes on GitHub →**](https://github.com/ibr3himkhaled?tab=repositories)

---

## 📥 Download

**Download the fix from here.** There is no installer and no GitHub Release: the download is a single archive containing the launcher and the layer files.

[⬇️ **Download DOOM: The Dark Ages RX 580 Fix**](https://stly.link/doomthedarkages)

<!-- Download link placeholder: replace PASTE-YOUR-SHORT-LINK-HERE with the short link for the release archive, for example https://stly.link/doomrx580. -->

The archive contains:

```text
Play DOOM - RX580.bat
README.txt
layer\VK_LAYER_DOOM_RX580_COMPAT.dll
layer\VK_LAYER_DOOM_RX580_COMPAT.json
```

Extract it and follow the installation steps below. Nothing is installed into Windows and nothing is written to the registry.

---

## Overview

This project provides a custom Vulkan compatibility layer that allows **DOOM: The Dark Ages** to run on AMD Polaris-class graphics cards, particularly the **Radeon RX 580 8GB**, which is not officially supported by the game.

The layer is loaded into the game process by the included launcher and works around the graphics capabilities the game expects but that Polaris hardware and its Vulkan driver do not provide. Specifically, it:

- Spoofs `shaderFloat16` support.
- Filters faulty descriptor writes.
- Stubs and fills ray-tracing entry points.
- Clamps zero-byte `vkAllocateMemory` requests to 4096 bytes.

Ray tracing is not rendered. The game runs with ray tracing effectively disabled, which is why it can start and play on this hardware.

The project has been developed and tested on an **AMD Radeon RX 580 2048SP 8GB**. Compatibility and performance on other Polaris cards, drivers, and game builds may vary.

> [!IMPORTANT]
> **You must launch the game using `Play DOOM - RX580.bat` when using this compatibility layer.**
>
> The launcher is the intended entry point. Starting `DOOMTheDarkAges.exe` directly, or launching through Steam, does not load the layer and the game will not run correctly.

This repository holds the documentation and the release package for the layer. It does not contain the layer's source code.

---

## Features

- Enables DOOM: The Dark Ages to run on AMD Polaris-class GPUs, tested on the RX 580 2048SP 8GB.
- A custom Vulkan layer (`VK_LAYER_DOOM_RX580_COMPAT`) loaded only into the game process.
- A dedicated `Play DOOM - RX580.bat` launcher that sets the tested environment.
- A built-in game build check that refuses to start on an unsupported `.exe`.
- Ray-tracing entry points stubbed and filled so the game's initialization completes.
- Descriptor and memory workarounds for known driver limitations.
- No installer, no administrator rights, and no registry changes.
- Complete rollback by deleting the files that were extracted.

---

## Requirements

- 64-bit Windows 10 or 11 (tested only on Windows 11 build 22631).
- AMD Polaris-class GPU: a Radeon RX 400 or RX 500 series card with 4 GB or 8 GB of VRAM. Developed and tested on a Radeon RX 580 2048SP 8 GB; other RX 400 / RX 500 models and 4 GB cards are supported but not individually verified.
- An AMD display driver that provides AMDVLK (`amdvlk64.dll`). Tested with display driver 31.0.21927.6001 and AMDVLK 9.2.10.279. Other versions are untested. This package does not include `amdvlk64.dll`; it uses the one supplied by your AMD display driver.
- A Vulkan loader in the game folder (`vulkan-1.dll`). It normally comes with the game. Tested with version 1.3.250.0, SHA256 `2D0508670500E152C8D093A3B8A95C896CFD6B02CD51C3B37B2DCB32ACB82B67`.
- Exactly the game build listed below. No other build is supported.

---

## ⚠️ Supported Game Build

| Item | Value |
|:---|:---|
| File | `DOOMTheDarkAges.exe` |
| Size | 131,031,456 bytes |
| File version | 1.0.0.1 |
| Game build | 26633253 |
| Date | 16 November 2026 |
| SHA256 | `B4BAE8961C8EE364294118A648E6E0955D6466A2977E5EE3946489A4DB05F386` |

> [!WARNING]
> **The layer writes to fixed offsets inside the `.exe` and has no internal build check. On any other build it can corrupt memory. Do not use it on another build.**

### Verify the Game Build First

Open a Command Prompt in the game folder and run:

```text
certutil -hashfile DOOMTheDarkAges.exe SHA256
```

The SHA256 line must be `B4BAE8961C8EE364294118A648E6E0955D6466A2977E5EE3946489A4DB05F386` (letter case does not matter). The launcher performs the same check and refuses to start the game on a mismatch.

---

## Steam, and Why the Build Check Matters

The repack and the Steam copy of build 26633253 are the same file: the same `DOOMTheDarkAges.exe`, the same size, and the same SHA256. Both pass the hash check and both work with this layer.

The real Steam risk is updates. Steam updates the game in the background without asking, and an update produces a different build, which changes the code the layer patches. That is exactly what the build check is for: after an update your `.exe` no longer matches, so the launcher prints the expected and found hashes and does not start the game at all. An updated copy fails safely instead of freezing halfway through a level.

Consequences to be aware of:

- If Steam has already updated your copy, this package will refuse to run until a version of the layer built for that `.exe` is released.
- Do not launch through Steam regardless: the launcher's environment is what loads the layer, and Steam does not use it.

If you want to keep a working setup, keep a copy of the game folder that you know runs, and do not let Steam update that copy.

---

## Installation

### Step 1 — Download

Download the release archive from the **Download** section at the top of this README.

**[⬇️ Download DOOM: The Dark Ages RX 580 Fix](https://stly.link/doomthedarkages)**

Extract the archive with 7-Zip, WinRAR, or another compatible archive manager.

### Step 2 — Back Up and Close the Game

Close the game completely.

If the game folder already has a `layer` folder, move it aside (for example rename it to `layer_backup`) or copy it somewhere safe.

### Step 3 — Install the Fix

Extract the whole release archive directly into the game folder, next to `DOOMTheDarkAges.exe`, not into a subfolder.

You should end up with `Play DOOM - RX580.bat` and `README.txt` next to `DOOMTheDarkAges.exe`, plus `layer\VK_LAYER_DOOM_RX580_COMPAT.dll` and `layer\VK_LAYER_DOOM_RX580_COMPAT.json`.

> [!IMPORTANT]
> **There is no Windows installer.** The files are copied manually, and the launcher and its `layer` folder must stay together in the game folder.

No installer, administrator rights, or registry changes are used.

### Step 4 — Launch the Game

Double-click **`Play DOOM - RX580.bat`** in the game folder.

- Never launch through Steam: that does not use this launcher's environment, so the layer will not be loaded.
- Never use an old `Play DOOM - RX580 Fix.exe` if you still have one (it patches an obsolete entry point and crashes this build).
- Never use a DIAG `.bat` file.

The launcher computes the `.exe` hash, clears inherited `DOOM_*` diagnostic variables, sets the tested environment, and starts `DOOMTheDarkAges.exe` directly. If the hash is wrong or the layer files are missing, it prints the expected and found values or the missing file and does not start the game.

---

## Verify It Is Working

After launching, look in `%TEMP%` (usually `C:\Users\<you>\AppData\Local\Temp`) for a new `doom_layer_<pid>.log`, where `<pid>` is the game process ID. Near the start of the log you should see lines like these (the ICD path can differ):

```text
Loaded AMD ICD from: amdvlk64.dll
GetPhysicalDeviceFeatures2: shaderFloat16 spoofed to TRUE
RTFILL2: filled 18 of 18 RT table entries
vkAllocateMemory: zero-size request clamped to 4096 (stubbed RT TLAS block)
```

A `doom_rtstub.log` file is also created in `%TEMP%`. If the layer log instead says `ERROR: Failed to load AMD ICD!`, your AMD driver did not provide AMDVLK; the layer cannot work without it.

The game should reach the main menu and load into gameplay. The layer log is verbose; the lines above and many others are expected.

---

## Logs and Disk Use

Each launch writes to `%TEMP%`:

- `doom_layer_<pid>.log`: verbose layer log. Short runs produced about 0.5-5 MB; longer verbose runs on the test machine reached 40-235 MB. The 42-minute test run used quiet logging and its log was only 37 KB; this launcher leaves quiet logging off so the verification lines above are written, so expect a larger log for a long session.
- `doom_rtstub.log`: append-only shader-scrub log. About 34 MB had built up on the test machine over many runs.

This launcher clears `DOOM_SPVDUMP`, so shader dumps are not written. If older diagnostic runs left folders named `doom_spv`, `doom_spv_dump`, or `doom_spv_big` in `%TEMP%` (about 8.4 GB on the test machine), delete them. Delete `doom_layer_*.log`, `doom_rtstub.log`, and any `doom_spv*` folders when the game is closed; none of them is needed by the game or the layer.

---

## Known Limitations

- Only this exact `DOOMTheDarkAges.exe` build is supported (build 26633253, hash above). The repack and the Steam copy of that build are the same file; any newer build, including one Steam has updated to, is not supported.
- Tested by the developer on one machine only: Radeon RX 580 2048SP 8 GB, Windows 11 build 22631, AMD display driver 31.0.21927.6001 / AMDVLK 9.2.10.279. Other RX 400 / RX 500 models, including 4 GB cards, are supported but were not verified individually. Other GPUs, drivers, AMDVLK versions, and Windows versions are untested.
- The 42-minute clean session used an instrumented copy of the same fix code that adds live counters and a periodic log line. Memory and resource counts stayed flat and the game closed normally. That session used quiet logging, not this launcher's verbose setting. Longer sessions are untested, and whether an older ~1.5-hour freeze seen before this release is fixed has not been proven.
- Startup has not been proven reliable in every case: two diagnostic runs with extra test flags stalled during loading and exited with an access violation (0xC0000005). The cause was not fixed. Those test flags are not used by this release launcher, and the 42-minute run reached gameplay.
- The corrected layer-disable list was checked against the Vulkan loader; it and the `DISABLE_IJGC_LAYER` setting were not re-tested in gameplay.
- The launcher disables the RTSS, Steam overlay, and AMD switchable graphics layers. Other overlay, capture, or compatibility layers may still interfere.
- The layer is unsigned and modifies the game process at runtime. It does not provide ray tracing output.

---

## GPU Compatibility

| GPU | Compatibility Status |
|:---|:---|
| AMD Radeon RX 580 2048SP 8GB | Primary development and testing target |
| AMD Radeon RX 580 8GB | Same Polaris architecture; not individually verified |
| Other AMD Radeon RX 400 / RX 500 GPUs with 8GB VRAM | Supported; not individually verified |
| AMD Radeon RX 400 / RX 500 GPUs with 4GB VRAM | Supported; not individually verified |
| Other AMD GPUs | Not verified |
| NVIDIA GPUs | Not verified |
| Intel GPUs | Not verified |

> [!NOTE]
> The **AMD Radeon RX 580 2048SP 8GB** is the primary target and the only configuration the developer has tested directly. The fix is built for the RX 400 / RX 500 series with 4 GB or 8 GB of VRAM, but the individual models in that range have not been verified one by one; GPU model, memory capacity, driver version, and AMDVLK version can affect compatibility and performance.

---

## Tested Hardware and Software

The fix was developed and tested using the following configuration:

| Component | Specification |
|:---|:---|
| GPU | AMD Radeon RX 580 2048SP 8GB (Polaris / GCN 4) |
| CPU | Intel Core i5-12400F |
| RAM | 16GB |
| Operating System | Windows 11 build 22631 |
| Graphics Driver | AMD display driver 31.0.21927.6001 |
| AMDVLK | 9.2.10.279 |
| Vulkan Loader | 1.3.250.0 |
| Graphics API | Vulkan compatibility layer |

Results may differ on other configurations.

---

## Troubleshooting

### The Game Does Not Start

- Confirm that you launched the game through **`Play DOOM - RX580.bat`**, not `DOOMTheDarkAges.exe` and not Steam.
- Confirm that the release archive was extracted into the game folder itself, not into a subfolder.
- Confirm that `layer\VK_LAYER_DOOM_RX580_COMPAT.dll` and `layer\VK_LAYER_DOOM_RX580_COMPAT.json` are present next to the `.exe`.
- Confirm that `vulkan-1.dll` is in the game folder.
- Run `certutil -hashfile DOOMTheDarkAges.exe SHA256` and compare it with the hash above. The launcher refuses to start on a mismatch and prints both values.
- Check whether security software quarantined the layer DLL.

### The Launcher Refuses to Start the Game

The launcher prints the expected and found `.exe` hashes, or the name of a missing file. A hash mismatch means the installed game build is not the supported build; a missing file means the archive was not extracted correctly or was partially removed.

### The Layer Log Says the AMD ICD Could Not Be Loaded

`ERROR: Failed to load AMD ICD!` means `amdvlk64.dll` was not found through your AMD display driver. The layer cannot work without AMDVLK. Install or reinstall a recent AMD display driver that ships AMDVLK, and confirm that `amdvlk64.dll` is registered as a Vulkan ICD on your system.

### Crashes or Startup Stalls

- Confirm that you are using the files from a single release.
- Confirm that you did not keep an old `Play DOOM - RX580 Fix.exe` in the folder.
- Record the Windows version, AMD driver version, AMDVLK version, and whether the problem occurs at startup or in gameplay.
- Attach the relevant part of `doom_layer_<pid>.log` when opening an issue.

### The Game Freezes During Play

A long-session freeze was seen on the developer's machine during development and has not been fully explained. If you encounter it, note how long the session ran before the freeze and attach `doom_layer_<pid>.log`. Do not assume that reinstalling the fix resolves it.

### Performance Is Lower Than Expected

The game runs without ray tracing on this hardware, and performance depends on the scene, resolution, graphics settings, driver version, and translation-layer overhead. Report the area, the approximate frame rate, and your settings when reporting a performance problem.

---

## Reporting Issues

Before opening an issue, include as many of the following details as possible:

- GPU model and VRAM capacity.
- CPU and system RAM.
- Windows version and build.
- AMD display driver version and AMDVLK version.
- Game build number and the `.exe` SHA256.
- Compatibility-fix release version.
- Confirmation that the game was started through `Play DOOM - RX580.bat`.
- Whether the problem occurs at startup or during gameplay.
- Steps to reproduce the problem.
- Relevant logs, screenshots, or a short description of the observed behavior.

[**Open a GitHub Issue**](../../issues)

Please distinguish launch failures, crashes, rendering problems, freezes, and performance issues so each problem can be investigated appropriately.

---

## Roll Back Completely

1. Close the game.
2. Delete the `layer` folder you extracted, or restore your backup by renaming `layer_backup` back to `layer`.
3. Delete `Play DOOM - RX580.bat` and `README.txt`.
4. Optionally delete `%TEMP%\doom_layer_*.log`, `%TEMP%\doom_rtstub.log`, and any `%TEMP%\doom_spv*` folders.

Nothing was written to the Windows registry, and this package does not modify any game files.

---

## Building From Source

The layer's source code is not part of this repository. The repository hosts the release package and its documentation only, so there is nothing here to build; use the release package as described above.

---

## Disclaimer

This is an independent, community-developed compatibility project. It is not affiliated with, endorsed by, or sponsored by id Software, Bethesda Softworks, ZeniMax Media, AMD, Microsoft, or Valve.

DOOM and all related names, trademarks, and game assets belong to their respective owners. This repository distributes compatibility components and documentation only; it does not include the game or copyrighted game assets.

The layer is unsigned, modifies the game process at runtime, and is tested on a single hardware and software configuration. Use it at your own discretion, and keep a copy of your working game folder before installing it.

---

## Credits

**Project Author:** [ibr3himkhaled](https://github.com/ibr3himkhaled)

Developed through independent graphics compatibility research, Vulkan layer development, debugging, and testing focused on AMD Polaris hardware.

---

<div align="center">

**The compatibility fix remains free and publicly available. Your financial support helps make continued development possible.**

</div>


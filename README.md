<div align="center">

# DOOM: The Dark Ages
## AMD Radeon RX 580 Compatibility Layer — v1.0

**A Vulkan compatibility layer that gets DOOM: The Dark Ages running on AMD Polaris-class cards.**

![GPU](https://img.shields.io/badge/GPU-RX_580_Series-ED1C24?style=for-the-badge&logo=amd&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![Graphics](https://img.shields.io/badge/API-Vulkan-AC162C?style=for-the-badge&logo=vulkan&logoColor=white)
![Architecture](./assets/amd-polaris-badge.svg)

**Tested on a Radeon RX 580 2048SP, 8 GB.**

</div>

---

## What this is

A Vulkan compatibility layer for DOOM: The Dark Ages on AMD Polaris-class cards (tested on a Radeon RX 580 2048SP, 8 GB). It spoofs `shaderFloat16` support, filters faulty descriptor writes, stubs and fills ray-tracing entry points, and clamps zero-byte `vkAllocateMemory` requests to 4096 bytes. Ray tracing is not rendered; the game runs without ray tracing.

This repository holds the documentation and the release package for the layer. It does not contain the layer's source code.

The v1.0 release package contains:

```
Play DOOM - RX580.exe
README.txt
layer\VK_LAYER_DOOM_RX580_COMPAT.dll
layer\VK_LAYER_DOOM_RX580_COMPAT.json
```

There is no installer. The launcher sets environment variables for the game process only, and nothing is written to the Windows registry.

---

## Requirements

- 64-bit Windows 10 or 11 (tested only on Windows 11 build 22631).
- AMD Polaris-class GPU with 8 GB VRAM. Tested only on Radeon RX 580 2048SP 8 GB. 4 GB cards are untested.
- An AMD display driver that provides AMDVLK (`amdvlk64.dll`). Tested with display driver 31.0.21927.6001 and AMDVLK 9.2.10.279. Other versions are untested. This package does not include `amdvlk64.dll`; it uses the one supplied by your AMD display driver.
- A Vulkan loader in the game folder (`vulkan-1.dll`). It normally comes with the game. Tested with version 1.3.250.0, SHA256 `2D0508670500E152C8D093A3B8A95C896CFD6B02CD51C3B37B2DCB32ACB82B67`.
- Exactly the game build listed below. No other build is supported.

---

## Supported game build

| Item | Value |
|:---|:---|
| File | `DOOMTheDarkAges.exe` |
| Size | 131,031,456 bytes |
| File version | 1.0.0.1 |
| Game build | 26633253 |
| Date | 13 November 2026 |
| SHA256 | `B4BAE8961C8EE364294118A648E6E0955D6466A2977E5EE3946489A4DB05F386` |

> [!WARNING]
> The layer writes to fixed offsets inside the `.exe` and has no internal build check. On any other build it can corrupt memory. Do not use it on another build.

### Verify the game build first

Open a Command Prompt in the game folder and run:

```
certutil -hashfile DOOMTheDarkAges.exe SHA256
```

The SHA256 line must be `B4BAE8961C8EE364294118A648E6E0955D6466A2977E5EE3946489A4DB05F386` (letter case does not matter). The launcher performs the same check and refuses to start the game on a mismatch.

---

## Steam, and why the build check matters

The repack and the Steam copy of build 26633253 are the same file: the same `DOOMTheDarkAges.exe`, the same size, and the same SHA256. Both pass the hash check and both work with this layer.

The real Steam risk is updates. Steam updates the game in the background without asking, and an update produces a different build, which changes the code the layer patches. That is exactly what the build check is for: after an update your `.exe` no longer matches, so the launcher prints the expected and found hashes and does not start the game at all. An updated copy fails safely instead of freezing halfway through a level.

Consequences to be aware of:

- If Steam has already updated your copy, this package will refuse to run until a version of the layer built for that `.exe` is released.
- Do not launch through Steam regardless: the launcher's environment is what loads the layer, and Steam does not use it.

If you want to keep a working setup, keep a copy of the game folder that you know runs, and do not let Steam update that copy.

---

## Install

1. Close the game.
2. If the game folder already has a `layer` folder, move it aside (for example rename it to `layer_backup`) or copy it somewhere safe.
3. Extract the whole release zip directly into the game folder, next to `DOOMTheDarkAges.exe`, not into a subfolder.

You should end up with `Play DOOM - RX580.exe` and `README.txt` next to `DOOMTheDarkAges.exe`, plus `layer\VK_LAYER_DOOM_RX580_COMPAT.dll` and `layer\VK_LAYER_DOOM_RX580_COMPAT.json`.

No installer, administrator rights, or registry changes are used.

---

## Launch

Double-click **`Play DOOM - RX580.exe`** in the game folder. It opens no console window: it checks the build, sets the environment and starts the game.

- Never launch through Steam: that does not use this launcher's environment, so the layer will not be loaded.
- Never use an old `Play DOOM - RX580 Fix.exe` if you still have one (it patches an obsolete entry point and crashes this build).
- Never use a DIAG `.bat` file.

The launcher computes the `.exe` hash, clears inherited `DOOM_*` diagnostic variables, sets the tested environment, and starts `DOOMTheDarkAges.exe` directly. If the hash is wrong or the layer files are missing, it shows the expected and found values or the missing file in a message box and does not start the game.

The launcher is not code-signed, so Windows SmartScreen may warn the first time you run it. That is expected for an unsigned executable.

If Windows still shows an older launcher icon after you replace the file, that is the icon cache: press F5 in the folder, or restart Explorer, and the current icon appears.

---

## Verify it is working

After launching, look in `%TEMP%` (usually `C:\Users\<you>\AppData\Local\Temp`) for a new `doom_layer_<pid>.log`, where `<pid>` is the game process ID. Near the start of the log you should see lines like these (the ICD path can differ):

```
Loaded AMD ICD from: amdvlk64.dll
GetPhysicalDeviceFeatures2: shaderFloat16 spoofed to TRUE
RTFILL2: filled 18 of 18 RT table entries
vkAllocateMemory: zero-size request clamped to 4096 (stubbed RT TLAS block)
```

A `doom_rtstub.log` file is also created in `%TEMP%`. If the layer log instead says `ERROR: Failed to load AMD ICD!`, your AMD driver did not provide AMDVLK; the layer cannot work without it.

The game should reach the main menu and load into gameplay. The layer log is verbose; the lines above and many others are expected.

---

## Logs and disk use

Each launch writes to `%TEMP%`:

- `doom_layer_<pid>.log`: verbose layer log. Short runs produced about 0.5-5 MB; longer verbose runs on the test machine reached 40-235 MB. The 42-minute test run used quiet logging and its log was only 37 KB; this launcher leaves quiet logging off so the verification lines above are written, so expect a larger log for a long session.
- `doom_rtstub.log`: append-only shader-scrub log. About 34 MB had built up on the test machine over many runs.

This launcher clears `DOOM_SPVDUMP`, so shader dumps are not written. If older diagnostic runs left folders named `doom_spv`, `doom_spv_dump`, or `doom_spv_big` in `%TEMP%` (about 8.4 GB on the test machine), delete them. Delete `doom_layer_*.log`, `doom_rtstub.log`, and any `doom_spv*` folders when the game is closed; none of them is needed by the game or the layer.

---

## Known limits

- Only this exact `DOOMTheDarkAges.exe` build is supported (build 26633253, hash above). The repack and the Steam copy of that build are the same file; any newer build, including one Steam has updated to, is not supported.
- Tested on one machine only: Radeon RX 580 2048SP 8 GB, Windows 11 build 22631, AMD display driver 31.0.21927.6001 / AMDVLK 9.2.10.279. Other GPUs, drivers, AMDVLK versions, and Windows versions are untested.
- The 42-minute clean session used an instrumented copy of the same fix code that adds live counters and a periodic log line. Memory and resource counts stayed flat and the game closed normally. That session used quiet logging, not this launcher's verbose setting. Longer sessions are untested, and whether an older ~1.5-hour freeze seen before this release is fixed has not been proven.
- Startup has not been proven reliable in every case: two diagnostic runs with extra test flags stalled during loading and exited with an access violation (0xC0000005). The cause was not fixed. Those test flags are not used by this release launcher, and the 42-minute run reached gameplay.
- The corrected layer-disable list was checked against the Vulkan loader; it and the `DISABLE_IJGC_LAYER` setting were not re-tested in gameplay.
- The launcher disables the RTSS, Steam overlay, and AMD switchable graphics layers. Other overlay, capture, or compatibility layers may still interfere.
- The layer is unsigned and modifies the game process at runtime. It does not provide ray tracing output.

---

## Roll back completely

1. Close the game.
2. Delete the `layer` folder you extracted, or restore your backup by renaming `layer_backup` back to `layer`.
3. Delete `Play DOOM - RX580.exe` and `README.txt`.
4. Optionally delete `%TEMP%\doom_layer_*.log`, `%TEMP%\doom_rtstub.log`, and any `%TEMP%\doom_spv*` folders.

Nothing was written to the Windows registry, and this package does not modify any game files.

---

## Building from source

The layer's source code is not part of this repository. The repository hosts the release package and its documentation only, so there is nothing here to build; use the release package as described above.

---

## Support my work

I'm **Ibrahim Khaled**, an independent developer working on graphics compatibility for older AMD GPUs. These projects involve graphics API investigation, shader analysis, debugging, and repeated testing on real hardware, and they are shared free of charge.

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support_Me-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/ibr3himkhaled)
[![PayPal](https://img.shields.io/badge/PayPal-Donate-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/IbrahimKhaled011)

[Browse my other game fixes on GitHub](https://github.com/ibr3himkhaled?tab=repositories)

---

## Disclaimer

This is an independent, community-developed compatibility project. It is not affiliated with, endorsed by, or sponsored by id Software, Bethesda Softworks, ZeniMax Media, AMD, Microsoft, or Valve.

DOOM and all related names, trademarks, and game assets belong to their respective owners. This repository distributes compatibility components and documentation only; it does not include the game or copyrighted game assets.

The layer is unsigned, modifies the game process at runtime, and is tested on a single hardware and software configuration. Use it at your own discretion, and keep a copy of your working game folder before installing it.

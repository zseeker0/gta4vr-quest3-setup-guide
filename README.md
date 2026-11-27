# GTA IV Complete Edition VR on Quest 3 — Fresh Install Guide

> **For educational purposes only.** This document is a personal setup guide. It does not include game files, mod binaries, or instructions for bypassing DRM. Use a legitimate copy of **Grand Theft Auto IV: The Complete Edition** and follow all game and mod license terms.

## Result

GTA IV: The Complete Edition **1.2.0.59** was configured for VR on a **Meta Quest 3** through **SteamVR/OpenXR** using **GTA4VR v0.6.0**. Log evidence confirmed a SteamVR/OpenXR scene session, 90 Hz headset refresh, 1648x1764 per-eye rendering, successful action bindings, and repeated stereo layer submissions.

This guide is written for a clean, fresh installation. The GTA4VR project states that a full VR-only playthrough has not been verified, and that Quest/Touch and VDXR support are plausible but not fully hardware-tested. Keep a keyboard or gamepad available.

## Environment

| Item | Value |
| --- | --- |
| Game | Grand Theft Auto IV: The Complete Edition |
| Game build | `1.2.0.59` |
| Headset | Meta Quest 3 |
| PC VR connection | Quest 3 connected to the PC through PC streaming |
| OpenXR runtime | SteamVR/OpenXR `2.18.4` |
| VR mod | GTA4VR `v0.6.0` |
| Graphics backend | Vulkan / DXVK `3.1.1` |
| Headset refresh observed | `90 Hz` |
| Per-eye resolution observed | `1648x1764` |
| Game folder | `<GTA IV Complete Edition folder>` |
| Executable | `<GTA IV Complete Edition folder>\GTAIV.exe` |

## Official sources and links

Use only official sources for the game, the mod, and the headset runtime.

| Source | Link |
| --- | --- |
| GTA IV official site | `https://www.rockstargames.com/gtaiv` |
| GTA IV: The Complete Edition on Steam | `https://store.steampowered.com/app/12210/Grand_Theft_Auto_IV_The_Complete_Edition/` |
| GTA4VR GitHub repository | `https://github.com/bordplate/GTA4VR` |
| GTA4VR official releases | `https://github.com/bordplate/GTA4VR/releases/latest` |
| GTA4VR v0.6.0 release | `https://github.com/bordplate/GTA4VR/releases/tag/v0.6.0` |
| FusionFix project | `https://github.com/ThirteenAG/GTAIV.EFLC.FusionFix` |
| SteamVR | `https://store.steampowered.com/app/250820/SteamVR/` |
| Virtual Desktop | `https://www.vrdesktop.net/` |
| Quest/Touch controller guide | `https://github.com/bordplate/GTA4VR/blob/master/docs/quest-controls.md` |
| OpenXR runtime compatibility notes | `https://github.com/bordplate/GTA4VR/blob/master/docs/openxr-runtime-compatibility.md` |
| OpenXR overview | `https://www.khronos.org/openxr/` |

## Verified mod downloads

Download only from the official GTA4VR release page:

`https://github.com/bordplate/GTA4VR/releases/latest`

Verified v0.6.0 release files:

| File | Version | SHA-256 |
| --- | --- | --- |
| `GTA4VR.zip` | `v0.6.0` | `5f7db2c14eeeb505f418b2f09ac9e43381534a2e136e534cee12795f89d45feb` |
| `GTAIV.EFLC.FusionFixOfflineInstaller.exe` | `v0.6.0` | `e02f8d8eaa4bd6ecf96d83ef462df377c68f848cb8b935a8cb0b6433513fc1d5` |
| `GTAIV.EFLC.FusionFixWebInstaller.exe` | `v0.6.0` | `173eaa6e35b23a813783d1db15ed28ea761bb36714f8f58ff0d4fa808ff3ee4f` |

The ZIP method is the simplest fresh-install route. The package already includes the FusionFix base, ASI loader, DXVK, OpenXR loader, and VR configuration. A separate FusionFix installation is not required.

Verify a downloaded file with PowerShell:

```powershell
Get-FileHash .\GTA4VR.zip -Algorithm SHA256
```

## Fresh install instructions

### 1. Prepare GTA IV

1. Install **Grand Theft Auto IV: The Complete Edition** from an official store.
2. Confirm `GTAIV.exe` file version is `1.2.0.59`.
3. Launch the game once without mods, reach the desktop/game world, then exit normally.
4. Use a clean game folder for GTA4VR.
5. This guide is for single-player use only.

### 2. Prepare the headset runtime

For the observed configuration, use SteamVR:

1. Install SteamVR from the official Steam page.
2. Connect the Quest 3 to the PC through your normal PC VR streaming method.
3. Open SteamVR and confirm the headset and controllers are tracked.
4. Make sure SteamVR is the active OpenXR runtime.
5. Leave SteamVR running when starting GTA IV.

Virtual Desktop / VDXR is documented by the GTA4VR project, but its hardware testing is limited. For a first attempt, SteamVR is the safer path because it is the project's reference runtime.

### 3. Install GTA4VR

1. Download `GTA4VR.zip` from the official release page.
2. Verify the SHA-256 hash shown above.
3. Extract the ZIP contents directly into the folder containing `GTAIV.exe`.
   - Steam layout is normally `<Steam library>\steamapps\common\Grand Theft Auto IV\GTAIV`.
   - Other stores: use the folder that contains `GTAIV.exe`.
4. Allow the extracted folders and files to merge into the game folder.
5. Make sure these key locations exist after extraction:
   - `<GTA IV game folder>\d3d9.dll`
   - `<GTA IV game folder>\d3d9.cfg`
   - `<GTA IV game folder>\plugins\GTAIV.EFLC.FusionFix.asi`
   - `<GTA IV game folder>\plugins\openxr_loader.dll`
   - `<GTA IV game folder>\plugins\GTAIV.EFLC.FusionFix.ini`

### 4. Start VR

1. Connect the headset and controllers.
2. Open SteamVR and confirm tracking.
3. Launch `GTAIV.exe` normally from the game folder or store library.
4. Wait for the game to load. The OpenXR loader selects the configured runtime.
5. If head/controller placement feels wrong, use the in-game VR menu to calibrate height and controller placement.
6. Keep a keyboard or gamepad nearby for menus or sections that are easier in flat screen.

### 5. Start the game later

1. Connect the headset and open SteamVR.
2. Launch GTA IV normally.
3. Use the VR menu for height, turning, aiming aid, weapon, and vehicle-panel settings.
4. If a section blocks progress in VR, see the flat-screen section below.

## Observed working configuration

The successful session used these settings:

| Setting | Value |
| --- | --- |
| `GraphicsAPI` in `GTAIV.EFLC.FusionFix.cfg` | `1` — Vulkan / DXVK |
| `API` in `d3d9.cfg` | `1` |
| `[VR] DisableOpenXR` | `0` |
| `[VR] ExperimentalStereo` | `1` |
| `[VR] ExperimentalSubmit` | `1` |
| `[VR] ExperimentalVulkanBridge` | `1` |
| Runtime reported by OpenXR log | `SteamVR/OpenXR 2.18.4` |
| OpenXR system reported | `SteamVR/OpenXR : oculus` |
| Session result | `xrCreateSession(DXVK Vulkan): XR_SUCCESS` |
| Submission result | repeated `Submitted stereo layer ... size=1648x1764` |

Do not edit these values unless you are troubleshooting. Most users should start with the defaults from the official release package.

## Session evidence

A recorded VR session was found in the GTA4VR and SteamVR logs.

| Source | Evidence |
| --- | --- |
| GTA4VR OpenXR log | `OpenXR runtime: SteamVR/OpenXR 2.18.4` |
| GTA4VR OpenXR log | `xrCreateSession(DXVK Vulkan): XR_SUCCESS (0)` |
| GTA4VR OpenXR log | `Headset display refresh rate 90.000 Hz` |
| GTA4VR OpenXR log | `Eye resolution: runtime=1648x1764 scale=1.000 allocated=1648x1764` |
| GTA4VR OpenXR log | 347 `Submitted stereo layer` entries at `1648x1764` |
| SteamVR `xrclient_GTAIV.txt` | `GTAIV 2.18.4 startup`, `arch=win32` |
| SteamVR `xrclient_GTAIV.txt` | `vrclient type=VRApplication_OpenXRInstance` |
| SteamVR `xrclient_GTAIV.txt` | app key `system.generated.openxr.gta iv vr.gtaiv.exe` |
| SteamVR `xrclient_GTAIV.txt` | `Changing app type from VRApplication_OpenXRInstance to VRApplication_OpenXRScene` |
| SteamVR `xrclient_GTAIV.txt` | `xrCreateSession: Creating session for system.generated.openxr.gta iv vr.gtaiv.exe` |
| SteamVR server log | `New Connect message from GTAIV.exe (VRApplication_OpenXRInstance)` |
| SteamVR server log | generated app info name `GTA IV VR` |

This confirms that the game opened a real OpenXR scene session and submitted stereo images to the runtime. It does not replace an in-headset visual/gameplay check for every mission or controller interaction.

## Flat-screen fallback for blocked sections

The GTA4VR documentation says some missions or minigames may require flat-screen controls.

To use flat screen temporarily:

1. Quit GTA IV.
2. Open `<GTA IV game folder>\plugins\GTAIV.EFLC.FusionFix.ini`.
3. Set:

```ini
[VR]
DisableOpenXR=1
```

4. Relaunch GTA IV and complete the blocked section.
5. Quit the game.
6. Set `DisableOpenXR=0`.
7. Relaunch GTA IV for VR again.

## Default Quest / Touch controls

These are the documented OpenXR Touch/Quest defaults. Existing custom SteamVR bindings may override them.

| Action | Control |
| --- | --- |
| Move / steer | Left stick |
| Sprint | Hold left stick click while moving |
| Turn | Right stick |
| Jump / confirm / handbrake | A |
| Enter or exit vehicle / back | B |
| Previous / next weapon on foot | X / Y |
| Fire on foot | Right trigger |
| Accelerate / brake in vehicle | Right / left trigger |
| Pause / skip eligible cutscenes | Tap left Menu |
| Phone | Hold left Menu |
| Grab object | Hold grip near it |
| Punch | Grip + trigger, then punch |
| Vehicle context interaction | Y |
| Phone or menu navigation | Right stick deflection, A to confirm, B to back |

Physical reloading is on foot only. The documented flow is: eject magazine with right grip, take fresh ammunition from the left shoulder with left grip, insert it, then rack or operate the weapon as required.

## Known limitations from the official project

- A full VR-only playthrough has not been verified.
- Minigames are not currently playable through VR controls.
- The required Michelle bowling activity has a documented workaround: enter the bowling minigame, then immediately exit it.
- **Bull in a China Shop** has a documented workaround: smash the shopkeeper's window with your fist instead of picking up the cinder block.
- Stereo issues are known for traffic-light lamps, objective markers, and water.
- Dense city views can fall below the headset refresh rate. A steady 90 FPS everywhere is not promised.
- The Lost and Damned and The Ballad of Gay Tony have not been tested by the project.
- Quest/Touch and VDXR are documented, but hardware testing is limited.
- This is a Windows PC VR mod. It is not a native standalone Quest build.
- The desktop view shows an eye view; an independent desktop camera is not implemented.

## Session notes

- OpenXR session evidence: **confirmed in GTA4VR and SteamVR logs**
- Headset visual confirmation: **TBD**
- Controller comfort / calibration notes: **TBD**
- In-game bugs observed: **TBD**
- Performance notes: **TBD**
- Cutscene / HUD behavior: **TBD**

## Verification checklist

Before reporting success, confirm:

- [ ] `GTAIV.exe` is version `1.2.0.59`.
- [ ] `GTA4VR.zip` hash matches the official release.
- [ ] GTA IV: The Complete Edition was launched once without mods.
- [ ] Quest 3 is connected to the PC and tracked.
- [ ] SteamVR is the active OpenXR runtime.
- [ ] GTA IV starts and reaches the game world.
- [ ] The OpenXR log shows `xrCreateSession` and stereo layer submissions.
- [ ] The headset shows the stereo VR view.
- [ ] Keyboard or gamepad is available for blocked sections.
- [ ] Session notes are filled in with any bugs.

## Logs to collect if something breaks

| Log/source | Path |
| --- | --- |
| OpenXR session log | `<GTA IV game folder>\plugins\GTAIV.VR.openxr.log` |
| Stereo log | `<GTA IV game folder>\plugins\GTAIV.VR.stereo.log` |
| FusionFix graphics log | `<GTA IV game folder>\plugins\GTAIV.EFLC.FusionFix.graphics.log` |
| DXVK backend log | `<GTA IV game folder>\GTAIV_d3d9.log` |
| SteamVR logs | `%PROGRAMFILES(X86)%\Steam\logs` |

When reporting an issue, include the game version, headset, controllers, OpenXR runtime, graphics backend, and reproduction steps.

## Educational use and legal notes

- For educational purposes only.
- Use a legitimate copy of GTA IV: The Complete Edition.
- Use single-player only.
- Do not use this mod with online services.
- This guide is not affiliated with Rockstar Games, Take-Two Interactive, Valve, Meta, or the GTA4VR project.
- Do not publish game files, mod binaries, or proprietary material in this repository.

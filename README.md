<div align="center">


<img width="2064" height="1152" alt="mgr" src="https://github.com/user-attachments/assets/16778351-61c3-4be2-a587-b0b13cb09eeb" />


# ⚔️ Metal Gear Rising: Revengeance VR (MGRVR)

**Play METAL GEAR RISING: REVENGEANCE (PC) in VR, on the GOTGVR / XrBridge VR framework**

<img width="9428" height="1467" alt="MGRVR_20261128_023950" src="https://github.com/user-attachments/assets/a660a606-d694-41db-ae5a-ff43b4820141" />



![version](https://img.shields.io/badge/version-0.3.1--alpha-8e44ad) ![xr](https://img.shields.io/badge/OpenXR-SteamVR%20%7C%20Pimax%20%7C%20Quest%20%7C%20VDXR%20%7C%20WMR-555)

</div>

> **Alpha.** When you report a problem, send `MGRVR\mgrvr.log` and `MGRVR\xrhost.log` from the same run.

## 📦 Install

1. Copy everything in the `mod` folder (`d3d9.dll` and the `MGRVR` folder) into the game folder.
2. Remove mods that conflict with the D3D9 injection: ASI loaders and their plugins (`dinput8.dll`, `*.asi`), other
   `d3d9.dll` wrappers / proxy DLLs, and tools or overlays that hook the game's Direct3D 9 device or camera.
3. Turn **motion smoothing off** in your VR software, start it, then start the game.

**Uninstall:** delete `d3d9.dll`, the `MGRVR` folder and `mgrvr_config.txt`.

## ✨ Features

- **Native stereo**: the game renders each eye with its own camera. No depth tricks, no reconstruction.
  - **Full stereo** (default): both eyes every headset frame, full fps per eye. This needs about twice the GPU.
  - **Synchronized AER**: both eyes from the same moment, a pair every two headset frames.
  - **AER**: one eye per headset frame.
  - **Head** (flat, head tracked) and **Screen** (flat virtual screen).
- **The headset's real field of view, resolution and shape**, with full 6DOF tracking.
- **Head aim**: with the stick idle, Raiden turns to face where you look and attacks that way. With the stick, he
  runs where you look. The camera never turns.
- **Blade Mode**: tilt your head to set the blade angle, then press `LT + RB` to cut along it.
- **First person** (optional, off by default): toggle it with `End`. His head, hair and helmet are hidden.
- **HUD** in each eye at a comfortable size and depth.
- **Theater** for pre-rendered cutscenes. Pause menus and loading screens switch to a flat screen.
- **VR panel** in the headset with every option. VR resolution changes live with Apply / Reset, no restart needed.
- Always windowed. The game's 60 fps cap is lifted in VR, and game speed stays on the real clock.
  Speed hacks (Cheat Engine's speedhack and the like) work at any speed; the headset pacing is not affected.

## 🎮 Controls

| Keyboard | Gamepad | Action |
|---|---|---|
| `Insert` | hold `L3 + R3` | VR panel |
| `F9` | – | Recentre |
| `F8` | – | Next stereo mode |
| `End` | – | First person on / off |
| – | `LT + RB` | Head slice (Blade Mode) |
| `F7` | – | HUD on / off |
| `F6` | – | Flat screen on / off |
| `Delete` | – | Screenshot (PNG in the game folder) |

You can change every key on the panel's Hotkeys tab. Settings are saved in `mgrvr_config.txt` in the game folder.

## ⚠️ Tips

- Turn the game's **Motion Blur** off (Options -> Graphics).
- OpenXR layers of other tools stay on. If one causes trouble, turn on Advanced -> **Block OpenXR layers** (this game only, from the next start).
- Don't use FOV cropping tools.
- For shadow / rendering reports: use Advanced -> **Mark an issue in the log** while looking at the problem, then zip the whole `MGRVR` folder (logs, `trace_N.txt` and the `shaders` folder).
- After a crash, send `MGRVR\mgrvr.crash.log` (the mod keeps it for you) with `xrhost.prev.log`.
- If something goes wrong, use the panel's Advanced tab -> **Mark an issue in the log**, then send both logs.

## 🛠️ For modders

`EXE_REPORT.md` lists every game address, class layout and hook the mod uses. `NOTES.md` explains how each one was
verified. `CHANGELOG.md` has the details of each fix.

## 🙏 Credits

| Who | What |
|---|---|
| **mark-mon** | The VR framework: XrBridge OpenXR host, vrkit VR panel, proxy loader |
| **GOTGVR (RefMod 0.6.97)** | The reference implementation and its framework guide |
| **Frouk3**, MGR plugin SDK | Class layouts (Pl0000, PlayerManagerImplement, Entity, cModelBase / cParts / cMesh) |
| **Indian Type Foundry / Matt McInerney** | Rajdhani and Orbitron fonts (SIL Open Font License 1.1) |
| **Tsuda Kageyu** | MinHook (BSD 2-Clause) |
| **Omar Cornut** | Dear ImGui (MIT) |
| **Khronos Group** | OpenXR SDK and loader (Apache 2.0) |

<sub>METAL GEAR RISING: REVENGEANCE is a trademark of KONAMI / PlatinumGames. This is an unofficial fan mod with no
game files included. You need your own copy of the game.</sub>

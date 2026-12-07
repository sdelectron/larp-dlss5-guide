# DLSS 5 Neural Rendering on larp (GTA VI PC layer)

Add NVIDIA DLSS 5 Neural Rendering to **larp** — the community Xbox Series → Windows D3D12 compatibility layer for GTA VI — using **dlss5oneclick**. No game files here, just setup instructions. You need your own copy of the game.

Tested on: larp v1.2.0 (FULL Windows NVIDIA), RTX 5080 (16 GB VRAM), GTA VI Xbox build 1.0.2.1, dlss5oneclick 0.14.37.

## What this does

larp ships DLSS 4 — Super Resolution, Ray Reconstruction and Frame Generation — at SDK 310.9.16. DLSS 5 adds the **neural rendering runtime** (`nvngx_dlssnr.dll`): a 3D-guided model that enriches a rendered frame with learned lighting and material detail.

`dlss5oneclick` installs it headlessly by adding ReShade + the RenoDX DLSS 5 add-on + the NR model to the larp folder. larp's own DLSS files are left untouched.

## Prerequisites

- larp v1.2.0 (FULL Windows) installed and configured, pointed at your GTA VI Xbox build (1.0.2.1). Launch with `series-x.cmd` (16 GB+ VRAM) or `series-s.cmd` (8–12 GB).
- NVIDIA **RTX 50-series GPU** — DLSS 5 is officially RTX 50-only.
- **dlss5oneclick 0.14.x** ([faisalkindi/DLSS5oneclick](https://github.com/faisalkindi/DLSS5oneclick), MIT). Download it from its GitHub releases.
- The game **closed**. Do not swap DLLs while larp is running.

## Install

1. Close the game completely and verify `larp.exe` is gone (Task Manager / `tasklist`).
2. Run dlss5oneclick headless against the **Larp folder** — not the game folder:
   ```
   dlss5oneclick.exe "C:\Games\Larp"
   ```
   Pointing it at the game folder is wrong: `game_scarlett_master.exe` is an Xbox binary that never runs natively, and it has no DLSS for the tool to detect.
3. The tool finds larp's own DLSS in `bin\dlss\` and takes the **native-DLSS path (DX12)**. It installs:
   - `bin\dxgi.dll` — ReShade 6.8.0
   - `bin\nvngx_dlssnr.dll` — the neural rendering model (~158 MB)
   - `bin\renodx-dlss5.addon64` — the RenoDX DLSS 5 add-on
   - `bin\ReShade.ini` — `NRHookPoint=1`, `NRPasses=1`, `NRDetailStability=2`
   - `*.dlss5oneclick` marker sidecars (used for clean removal later)
4. Verify `bin\` contains those four files, and that `bin\dlss\` is untouched (still `nvngx_dlss.dll`, `nvngx_dlssd.dll`, `nvngx_dlssg.dll`, all 310.9.16.0).

## In game

- Launch `series-x.cmd` as usual. ReShade loads from `bin\dxgi.dll`.
- Press **Home** → Add-ons → **DLSS 5 Neural Rendering** → enable it.
- **F6** toggles NR on/off. **F5** saves a screenshot. Keep MSAA/SSAA off.

## Notes and caveats

- **The NR model dlss5oneclick fetches is the 310.8.SF community build** — leaked, unsigned, not the official NVIDIA-signed 310.9.16.0 that shipped with NBA 2K27. To use the official build, replace `nvngx_dlssnr.dll` manually.
- **Pipeline cache is unaffected.** Adding DLSS 5 is a DLL drop-in; your compiled pipelines stay cached. Closing the game to install only pauses compilation — it resumes on the next launch.
- **Ray Reconstruction watch-out:** games that drive DLSS from several threads with Ray Reconstruction on can make the RenoDX add-on re-create its feature constantly (documented with Cyberpunk 2077 — FPS drops, picture unchanged). larp drives DLSS SR + RR + FG, so if you see that, the documented alternative is the OptiScaler engine (`--engine=opti`).
- **Frame cost:** neural rendering at native 4K adds several ms per frame. With v-sync on at 60 Hz that can read as a hard drop to 30 fps. V-sync off (or a lower NR working scale) is the documented mitigation.
- Neural rendering is a visual-quality feature, not a frame-rate fix. The translation layer itself is the bottleneck at this stage of the project.

## Removal

```
dlss5oneclick.exe --remove "C:\Games\Larp"
```

Or delete `bin\dxgi.dll`, `bin\nvngx_dlssnr.dll`, `bin\renodx-dlss5.addon64`, `bin\ReShade.ini` and the `*.dlss5oneclick` markers by hand. Your saves and pipeline cache are untouched either way.

## Disclaimer

This guide contains no game files and no larp source code. You need your own copy of the game. Not affiliated with or endorsed by Rockstar Games, Take-Two Interactive, NVIDIA, larp, or dlss5oneclick.

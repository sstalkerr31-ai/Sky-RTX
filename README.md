**English** | [Русский](README.ru.md)

# 🌌 SkyRT — Hardware Ray Tracing for *Sky: Children of the Light*

> **Status:** 🛠️ experimental, actively developed. PC only · Vulkan · NVIDIA RTX (hardware `ray_query`). Tested on one PC only (RTX 5070 Ti).
>
> **This is not full path tracing yet.** Rays now know the colour of off-screen surfaces and light them with one bounce, see [Path tracing: where we really are](#-path-tracing-where-we-really-are).

SkyRT is an **implicit Vulkan layer** that adds real hardware ray tracing to *Sky: Children of the Light* **without modifying any game file**. It rebuilds the scene as acceleration structures every frame, traces rays against the real geometry and composites the result into the game's HDR image before post-processing. It comes with a small **control panel** (one-click install, live settings, game launcher).

### 🎥 Preview

**The Feast village: the ice mirrors the tree and the houses** (RTX OFF / RTX ON)

<img width="1000" alt="SkyRT: RTX OFF / RTX ON — ice reflections in the Feast village" src="docs/preview/ice_village_rtx_off_on.jpg" />

**Night sea: water reflections**

<img width="1000" alt="SkyRT: RTX OFF / RTX ON — night water reflections" src="docs/preview/night_water_rtx_off_on.jpg" />

---

## Contents
1. [Features](#-features)
2. [Why it is different](#-why-skyrt-is-different)
3. [Quick start (3 steps)](#-quick-start)
4. [The control panel](#-the-control-panel)
5. [Settings reference](#-settings-reference)
6. [In-game hotkeys](#-in-game-hotkeys)
7. [Troubleshooting & FAQ](#-troubleshooting--faq)
8. [Build from source](#-build-from-source)
9. [Path tracing: where we really are](#-path-tracing-where-we-really-are)
10. [Architecture](#-architecture)
11. [Roadmap & limitations](#-roadmap--limitations)
12. [Disclaimer & license](#-disclaimer--license)

## ✨ Features

| Feature | State |
|---|---|
| Soft **ray-traced sun shadows** (penumbra from a finite sun size) | ✅ |
| **Characters cast smooth, correct shadows** (skinned meshes get their own BLAS every frame) | ✅ |
| Ray-traced **ambient occlusion** + one-bounce **GI** with colour bleeding | ✅ |
| **Denoising**: bilateral blur + temporal accumulation (reprojection, depth rejection, variance clipping) | ✅ |
| Sun direction read from the game, with outlier rejection between scenes | ✅ |
| Forced **anisotropic filtering** (16x) and optional LOD bias | ✅ |
| One-click installer + live control panel | ✅ |
| **Water reflections** (`waterfx`, off by default, needs a game restart): sky, shores, characters | ✅ |
| **Ice reflections** (`icefx`, on by default): level ground with the ice material — the rink, the frozen pond, ice blocks, walls and frozen falls. Flat and steep ice reflect by the smooth vertex normals; ice under lid slabs reflects through the slabs | ✅ |
| **Surface reflections on models** (`surfrefl`, on by default): rock, wood, metal — by the game's own roughness, metalness and normal map | ✅ |
| **Snow sparkles** (`sparkle`, on by default): crystals flash in the sun and fade in dim light | ✅ |
| **The whole level's ground from the game files** (`levelgeo`, on by default): shadows and reflections from slopes off the screen | ✅ |
| Light from fires, candles and lamps with ray-traced shadows | ✅ (being tuned) |
| Multi-bounce GI, `gimulti` | ✅ (being tuned) |
| **Screenshot mode** (`pathtrace`, Ctrl+Backspace): 4× rays, long accumulation | ✅ |
| **Deep bounce mode** (`deep`, Ctrl+]): up to 8 bounces per ray with real hit normals | ✅ needs a GPU with ray tracing position fetch (RTX 30xx and newer) |
| A few instanced props in the acceleration structure | 🧪 experimental, small effect |
| Grass in the acceleration structure (shadows, AO) | 🧪 experimental |
| **Materials for rays**: geometry is linked to its colour (textures or per-draw colour) | 🧪 `matalbedo=1` before the game starts |
| **Lighting at the ray hit**: off-screen hits get sun, N·L, a shadow ray and shade | 🧪 works together with materials |
| **Level models from the files** (`levelmodels`): buildings and rocks of the whole level in the ray scene | 🧪 experimental, off by default |

## 🥇 Why SkyRT is different

As of October 2026 we know of **no other public project that brings hardware ray tracing to Sky** (searched GitHub, Nexus Mods and the web). What exists today is post-processing:

| | ReShade / "RTGI" presets | **SkyRT** |
|---|---|---|
| Rays are traced against | the depth buffer (screen space) | **real scene geometry (BLAS/TLAS)** |
| Shadow of something off-screen or behind a wall | ❌ | ✅ |
| Shadows of moving characters | ❌ | ✅ |
| Uses RTX hardware (`ray_query`) | ❌ | ✅ |
| Game files modified | no | no |

NVIDIA RTX Remix does not apply: it targets DirectX 8/9 fixed-function games. If you know of another hardware-RT project for Sky, please open an issue.

## 🚀 Quick start

**Requirements:** Windows 10/11 · an NVIDIA RTX GPU with up-to-date drivers (tested only on an RTX 5070 Ti; any GPU exposing `VK_KHR_ray_query` + `VK_KHR_acceleration_structure` should work in theory) · *Sky: Children of the Light* for PC.

1. **Download `SkyRT_Setup.exe`** from the [latest build](../../releases/tag/latest). It is one file: installer, settings and launcher.
2. **Run it** and let Лучик, the little helper, install the rays. The layer goes to `%LOCALAPPDATA%\SkyRT` and is registered for your Windows user only; no admin rights. A desktop shortcut is made.
3. **Press "Играть с лучами"** (Play with rays). If the game is not found, point the installer to `Sky.exe` once.

That's it. In game press **Ctrl+Home** to compare with/without rays.

**Updates come by themselves.** Every change pushed to this repository is built by GitHub and published to the [latest build](../../releases/tag/latest). When you open the installer it checks once; if there is something new, Лучик offers it (Update / Later / Don't remind me about this one). It never insists, installs only a file whose SHA-256 matches, and never touches your settings (`SkyRT.cfg`). No internet, no problem: it just keeps what you have.

> The layer loads only for the game started with "Play with rays" (it sets `SKYRT_ENABLE=1` for that process). Other Vulkan programs are not affected.
> To start through Steam, the installer copies a launch option for you: Sky → Properties → Launch options.

**Settings** are in the installer ("Настройки"); every change is applied live while the game runs.
**Uninstall:** open the installer → "Удалить".

## 🎛️ The control panel

| Tab | What it does |
|---|---|
| **Game** | Status of the files / layer / game path · *Install* / *Uninstall* · path to `Sky.exe` · **Play with rays** · Play without rays · language switch (RU/EN) |
| **Graphics** | Presets (Low / Medium / High / Ultra / Custom) and sliders for every setting. Every change is written to `SkyRT.cfg` and applied **live** while the game runs |
| **Log** | The newest `SkyRT_*.log` with auto-refresh and *Open folder*. Attach this file to bug reports |

Presets: **Low** 1 shadow ray / 2 AO rays, no GI · **Medium** 2 / 4 (default) · **High** 4 / 6, GI range 40 · **Ultra** 8 / 8, 24 accumulated frames, GI range 60.

## ⚙️ Settings reference

Everything the panel changes lives in `%LOCALAPPDATA%\SkyRT\SkyRT.cfg` (plain `key=value` lines, re-read about once a second). You can edit it by hand.

> **About the defaults.** The default values were set by the developer to match their own taste, screen and PC. They are a starting point, not a rule: change any of them to whatever looks best to you (the panel sliders, or the file by hand). The mod is still in active development and the settings may change between versions.

| Key | Range | Meaning |
|---|---|---|
| `enabled` | 0/1 | Ray tracing on/off (0 = original picture) |
| `shadows` · `strength` · `sunsize` · `shrays` | 0/1 · 0–1 · 0–10° · 1–8 | Shadows: on/off, darkness, penumbra size, rays per pixel |
| `ao` · `aostrength` · `aoradius` · `aorays` | 0/1 · 0–1 · 0.05–20 · 1–8 | Ambient occlusion: on/off, strength, reach (world units), rays per pixel |
| `gi` · `gistrength` · `girange` | 0/1 · 0–2 · 1–200 | Bounce light: on/off, strength, how far rays look |
| `taa` · `taan` | 0/1 · 1–64 | Temporal accumulation on/off, max accumulated frames (lower = less ghosting, more noise) |
| `dyngeo` | 0/1 | Characters / animated meshes cast ray-traced shadows |
| `instgeo` | 0/1 | Small instanced props in the acceleration structure (experimental) |
| `deep` | 0/1 | **Deep bounce mode**: every ray path bounces several times, with exact surface normals of what it hits. Needs a GPU with ray tracing position fetch (RTX 30xx and newer; the log says if it is missing). Very heavy, the GPU heats up on purpose. Hotkey Ctrl+] |
| `bounces` | 1..8 | Bounces per path in deep mode (default 3). Cost grows with it. Hotkeys Ctrl+Up / Ctrl+Down |
| `pathtrace` | 0/1 | Screenshot mode: 4x rays per pixel, up to 256 frames of accumulation, deeper bounces. Despite the key name it adds no materials by itself. Hotkey Ctrl+Backspace |
| `ptadapt` | 0/1 | 1 = screenshot mode runs at full quality only while the camera stands still; 0 (default) = always full |
| `grass` | 0/1 | Grass in the acceleration structure: casts shadows and takes part in AO (experimental) |
| `gimulti` | 0–0.9 | Multi-bounce GI: light bounces more than once (every frame adds a bounce, needs `taa=1`); 0 = single bounce |
| `light` | 0/1 | Light from fire, candles and lamps: very bright pixels of the frame become light sources that light and shadow their surroundings |
| `lightstrength` · `lightrange` | 0–200 (default 2) · 1–60 | How strong the light is, how far (world units) one source reaches |
| `lightmax` | 0.05–5 | Soft ceiling of the light added to one pixel (lower = never blown out) |
| `lightthr` · `lightrays` · `lightdebug` | 0.3–50 · 1–4 · 0/1 | Brightness above which a pixel counts as a source (the log prints the brightest pixel it saw), shadow rays per pixel, paint detected sources magenta |
| `matalbedo` | 0/1 | **Materials and lighting at the ray hit.** Must be 1 in the file **before the game starts** (textures are tracked from the first frame); after that Ctrl+F9 toggles it live. Available in the panel |
| `matgain` | 0–8 | Brightness of light from a hit surface (default 1) |
| `matbaked` | 0/1 | Read baked light from vertices at the ray hit (default 1, works only with materials on). Set 0 if the game crashes with `DEVICE_LOST` while materials are on |
| `texprobe` | 0/1 | Log only: which textures every shader pair samples. Set before the game starts |
| `waterfx` · `waterrefl` · `glint` | 0/1 · strength · 0/1 | Water reflections: on/off (off by default, needs a game restart), reflection strength, sun glints |
| `waterf0` | 0..1 | How mirror-like the water is looking straight down (real water 0.02, default 0.25) |
| `waterdebug` | 0/1/2 | Only the reflection without the water (1), or painted by where the reflection came from (2) |
| `icefx` · `icerefl` · `icef0` · `icemats` | 0/1 · strength · 0..1 · ids | Ice reflections (on by default): level ground whose terrain material is ice (`icemats`, 22 — the Valley rink, the frozen pond in Home, the ice blocks, walls and frozen falls of the Feast village). Flat ice reflects with the up normal, steep ice (blocks, walls, falls) by the smooth vertex normals; under flat lid slabs (their list comes from the level files) the ice reflects through the slab too |
| `icelid` · `icelidwidth` | metres · metres | How far below a lid the ice ground may lie (default 14) and how level the lid must be around a pixel (default 1.2, 0 = off). Large `icelidwidth` values cut the rims of real slabs |
| `iceofflevels` | level list | Comma list of levels where ice reflections are off (default empty - Home's pond reflects) |
| `icedebug` | 0/1 | Paint pixels by the ice pass's decision and by where its reflection ray hit (legend in the log and in the capture report). Ctrl+F7 toggles it live |
| `sparkle` · `sparkdens` · `snowmats` | 0–8 · 0–1 · ids | Snow sparkles: strength (default 3, 0 = off), share of crystals that can flash, and the terrain snow material ids (35) |
| `surfrefl` · `surfrough` | 0–4 · 0.05–1 | Reflections on `MeshSh` models: strength (default 1, 0 = off) and the roughest surface that still reflects (default 0.85; rougher keeps the game's own blurred reflection) |
| `surfrays` · `surftex` | 1–8 · 0/1 | Quality of the blur of the model reflections (default 4; higher = smoother, a bit heavier) and reading the game's normal/roughness maps (default 1) |
| `hidefs` | name list | What stays out of the ray scene by shader name: `NoShadows`, clouds, light shafts, sky (default `NoShadows,Cloud,DirectionalLighting,Constellation,MoteAnim`) |
| `castprobe` | 0/1 | Diagnostic in the log: what the shadow rays run into and what is in the middle of the screen (level ground with materials, or a mesh) |
| `guard` · `bounds` · `menuswitch` · `modelsall` | 0/1 | Service (default 1, except `modelsall`): drop a mesh the rays meet in front of the drawn picture; measure every mesh on the GPU before it enters the ray scene; the ray tracing switch in the game menu; also take meshes the level switches on later (default 0) |
| `dumpshaders` · `instscale` | 0/1 · number | Service: dump the game's SPIR-V shaders to `SkyRT_shaders` (default 1); size multiplier for instanced props |
| `aniso` · `lodbias` | 0–16 · −2…1 | Anisotropic filtering, texture sharpness shift (**applied on the next game start**) |
| `autosun` · `az` · `el` | 0/1 · 0–360° · 1–89° | Take the sun from the game, or set it manually |
| `view` | 0–13 | Debug views. 0 = normal, 5 = bounce light only, 8 = material colour of every pixel (black = no material), 9 = bounce light with every ray that uses a material painted red, 10 = baked light read from the vertices (black = no vertex data), 11/12/13 = roughness / normal map / metalness and AO as the rays read them on models |

More rays = less noise, more GPU work. Sky is usually CPU-bound, so the GPU normally has plenty of headroom.

## ⌨️ In-game hotkeys

| Keys | Action |
|---|---|
| **Ctrl+Home** | Ray tracing on/off (compare with the original picture) |
| **Ctrl+F** | FPS counter on/off (top left; also `fps=1` in the cfg or the installer) |
| **Ctrl+End** | Debug: shader census. Press once to start recording the main pass, press again to print every shader pair with draw counts to the log (used to find the water / ice shaders). The old debug views are selected with `view=N` in the cfg |
| **Ctrl+]** | Deep bounce mode on/off (very heavy) |
| **Ctrl+Up / Ctrl+Down** | Bounces +1 / -1 (1..8) in deep mode |
| **Ctrl+Backspace** | Screenshot mode on/off: 4x rays, long accumulation. Stand still for a clean picture |
| **Ctrl+F9** | Materials on/off. Needs `matalbedo=1` when the game starts. The effect can be subtle: stand still and compare two screenshots |
| **Ctrl+F7** | Ice debug view: every pixel coloured by the ice pass's decision and by where its reflection ray hit (also `icedebug=1`) |
| **Ctrl+F10** | Ice capture: one press saves `*_frame.png` (the frame), `*_classes.png` (decision map) and `*_report.txt` (every ice surface in the frame: mesh, material, where the pass rejected the pixel, where the reflection ray hit) into `captures` next to the log |

If the picture looks strange, set `view=0`.

## 🧯 Troubleshooting & FAQ

**Nothing changes / looks like the original.**
Check the panel: *Vulkan layer* must say *installed*, and the game must be started with **Play with rays**. Open the **Log** tab: a fresh `SkyRT_*.log` should appear when the game starts. No log = the layer did not load (wrong launcher, `SKYRT_ENABLE` not set).

**The game does not start from the panel.** The panel starts `Sky.exe` directly. If your setup needs Steam/another launcher, start the game there with `SKYRT_ENABLE=1` set in the environment. In Steam launch options use `cmd /c "set SKYRT_ENABLE=1&& %command%"`, with no space before `&&` (the space would become part of the value).

**Weird colours / black world.** Set `view=0`. If it persists, set `enabled=0` and send the log.

**Low FPS.** Use the *Low* preset, or lower `shrays` / `aorays`; try `taa=1`. Disable `instgeo` and `dyngeo` to test.

**Ghost trails behind characters / fast camera.** Lower `taan` (try 6).

**Fire light is missing, or ordinary surfaces glow.** Set `lightdebug=1`: pixels treated as light sources turn magenta. If nothing is magenta at a fire, lower `lightthr`; if sunlit ground is magenta, raise it. `SkyRT_*.log` prints the brightest pixel value every few seconds (`rt: emissive lights: ...`).

**Ctrl+F9 changes nothing visible.** Check the log for `rt: KEY Ctrl+F9` and `rt: material coverage`. Then set `view=9`: if the world turns red, materials reach the rays and the effect is simply small in this scene. It shows most where the off-screen surroundings differ in colour from what you see.

**Shadows jump when the scene changes.** The sun direction is smoothed; a real scene change takes about a second to blend.

**Crash or freeze.** Please open an issue with the newest `SkyRT_*.log` (Log tab → *Open folder*). A missing "clean shutdown" line at the end of the log means the game crashed.

**Windows SmartScreen / antivirus warns about `SkyRT_Panel.exe` / `SkyRT.dll`.** The files are not code-signed, and DLLs that hook graphics APIs are often flagged by heuristics. You can build everything yourself from this repository.

**Is it safe for my account?** The layer does not touch game files or memory and sends nothing anywhere, but it is an unofficial modification of a client of an online game. Use at your own risk.

**Does it work on AMD / Intel?** Untested. In theory any GPU with `VK_KHR_ray_query` and `VK_KHR_acceleration_structure` can run it.

## 🛠️ Build from source

Requirements: Visual Studio (C++ x64). The Vulkan headers are in `third_party/vulkan`, so the Vulkan SDK is only needed to recompile shaders.

```bat
:: open "x64 Native Tools Command Prompt for VS", then:
installer\build.bat             :: -> installer\build\SkyRT.dll and SkyRT_Setup.exe (the layer is inside the exe)
```

`set SKYRT_CHANNEL=test` before building makes the installer look at the `test` release for updates (default `latest`).
GitHub does the same on every push (`.github/workflows/build.yml`): `main` → release **latest**, `installer` → pre-release **test**, each with `SkyRT.dll`, `SkyRT_Setup.exe` and `update.json` (SHA-256 of both). No hand-made releases.
Builds are reproducible (`/Brepro`), so the installer can tell whether an install is current.
Installer test switches: `--root <dir> --selftest` (install/check/remove in a test folder), `--updtest` (ask GitHub, write the answer to `updtest.txt`), `--demo`.
Manual install without the installer: `layer\install.ps1` registers the layer (`-Uninstall` removes it). The old Python panel (`panel/`) still works but is no longer developed.

After editing a `.comp` shader: `glslangValidator -V --target-env vulkan1.2 layer\rt_fx.comp -o rtfx.spv`, then `python tools\spv2h.py rtfx.spv layer\rtfx_spv.h kRtFxSpv rt_fx.comp`.

| Source | Header | Array | Notes |
|---|---|---|---|
| `rt.comp` | `rt_spv.h` | `kRtSpv` | trace pass for GPUs without position fetch |
| `rt.comp` with `-DPOSFETCH` | `rtpf_spv.h` | `kRtPfSpv` | the same pass with real hit normals |
| `rt_mat.comp` | `rtmat_spv.h` | `kRtMatSpv` | average colour of a material |
| `rt_deep.comp` | `rtdeep_spv.h` | `kRtDeepSpv` | deep bounce variant |
| `rt_fx.comp` | `rtfx_spv.h` | `kRtFxSpv` | denoise and composite |
| `rt_light.comp` | `rtlight_spv.h` | `kRtLightSpv` | emissive light search |
| `rt_lmerge.comp` | `rtlmerge_spv.h` | `kRtLMergeSpv` | persistent light list |
| `rt_water.comp` | `rtwater_spv.h` | `kRtWaterSpv` | water reflections (in the game's water command buffer) |
| `rt_water.comp` with `-DICE` | `rtice_spv.h` | `kRtIceSpv` | ice and snow sparkles (main frame) |
| `rt_water.comp` with `-DSURF` | `rtsurf_spv.h` | `kRtSurfSpv` | reflections on `MeshSh` models |
| `rt_bounds.comp` | `rtbounds_spv.h` | `kRtBoundsSpv` | GPU measurement of a mesh before it enters the ray scene |

Regenerate **both** `rt_spv.h` and `rtpf_spv.h` after editing `rt.comp`. After editing `rt_water.comp` regenerate **all three**: `rtice_spv.h` (`-DICE`), `rtsurf_spv.h` (`-DSURF`) and `rtwater_spv.h` (no flags). Use the sources in this repository: a shader must match its header before you regenerate it.

## 🧭 Path tracing: where we really are

SkyRT does not replace the game's renderer. It traces rays against the real scene and adds light to the game's own image.

| Stage | State |
|---|---|
| Rays against real geometry | ✅ |
| Hit on screen: colour read from the frame | ✅ |
| Hit off screen: the surface's real colour | 🧪 one average colour per material or draw, no UV lookup |
| Light at the hit: sun, N·L, shadow ray | 🧪 one bounce, in `rt.comp` |
| Light at the hit: ambient | 🧪 baked vertex light for `RockFaceShMesh`, one shade colour for everything else |
| Materials in the deep bounce mode | ❌ `rt_deep.comp` still uses the old fallback |
| Characters and animated meshes as bounce surfaces | ❌ no material yet |
| Replacing the game's own lighting | ❌ not planned yet |

With materials on, ground next to blue rock clearly picks up its colour: about 1.25× bluer in the first measurement, and 1.6–2.3× in a brighter scene at `gistrength=1`, which is too strong. The default `gistrength=0.3` looks natural. About 55–60% of cached triangles had a material in the tested scenes.

## 🧩 Architecture

- The layer enables `VK_KHR_acceleration_structure`, `VK_KHR_ray_query`, `VK_KHR_deferred_host_operations` and buffer device address on the game's device.
- Draw calls of the main pass are recorded (vertex/index buffers, pipeline, indirect arguments). Static geometry is cached in a ring of BLAS slots; geometry in CPU-written vertex buffers (skinned characters) and a few instanced props are rebuilt every frame into a dynamic BLAS. Both go into one TLAS. Instance masks: `0x01` — cached and dynamic meshes, `0x02` — the level ground, `0x04` — level models from the files. Rays that want everything use `0xFF`; the camera ray of the ice pass uses only `0x02`, so it sees the ground and nothing else.
- After the main render pass the compute passes run: `rt_light.comp` (finds bright, emissive pixels per screen tile), `rt_lmerge.comp` (merges them into a small persistent list of light sources that fade in and out, so the light does not flicker), `rt.comp` (shadow, AO and bounce rays through `ray_query`) and `rt_fx.comp` (bilateral blur, temporal accumulation, composite into the colour image). Then, on the finished picture, `rt_water.comp -DICE` (ice and snow sparkles) and `-DSURF` (reflections on models) run, while `rt_water.comp` without flags is inserted into the game's water command buffer right after its water pass. `rt_deep.comp` replaces `rt.comp` in deep mode, `rt_mat.comp` averages a texture pair of a material once, `rt_bounds.comp` measures a mesh on the GPU before it enters the ray scene.
- **Level ground** (`level_terrain.h`): read from `BstBaked.meshes` (GEO0 section, meshoptimizer compression). A vertex is 36 bytes: position, smooth normal, material ids and weights (the per-triangle ice/snow table is built from them). It gets its own BLAS (mask `0x02`); in the GPU vertex buffer the vertices are 24 bytes each (position + normal), and the ice shader reads the smooth normal at the hit from it.
- **Level models** (`level_models.h`): `Objects.level.bin` (TGCL) and `.mesh` (LZ4) — every placed solid mesh of the world, its own BLAS (mask `0x04`). Off by default (`levelmodels=0`), but always read: the list of flat lid slabs for ice comes from them.
- **Guards:** `rt_bounds.comp` measures bounds and edges of every cached mesh on the GPU (a garbage buffer the game reused never enters the scene); the guard drops a mesh until the next level when the rays meet it in front of the drawn picture.
- **Reflections** (`rt_water.comp`, three builds): water — in the game's water command buffer, at its half resolution; ice (`-DICE`) — on the main frame for ground with the `icemats` material (a flat triangle reflects with the up normal, a steep one with the smooth vertex normal) and under lid slabs whose list comes from the level files; surfaces (`-DSURF`) — on `MeshSh` models with the game's own shading: smooth normal + tangents from UV + `u_normTex` (descriptor indexing, binding 17), roughness = `a_color.x × normTex.w`, metalness = `a_color.y`, one mirror ray, and the blur taken from the frame/sky as a cone by roughness.
- **Trace pipeline choice:** with `VK_KHR_ray_tracing_position_fetch` the trace pass uses `rtpf_spv.h` and gets real triangle normals at the hit; without it the pass uses `rt_spv.h` and assumes N·L = 0.5. The second path has never been run.
- **Material tracking** (only with `matalbedo=1` at start): the layer records which descriptor sets and dynamic offsets each draw binds. Each cached geometry gets a material id, found in one of two ways:
  - *Texture materials* (`MeshSh`, `MeshShSl`, `MeshSlDarkvine`, table `kMatFs`): colour = texture `s1.b8` × `s1.b9`. `rt_mat.comp` averages the pair once, in the frame that drew it, so the image views are alive.
  - *Per-draw colour* (`RockFace*`, `GrassSh`, `SandSh`, table `kMatVs`): these shaders have no colour texture. The colour is a `vec3` in the per-draw block (set 0, binding 0), read from mapped memory at record time. Rock and grass are confirmed from the decompiled vertex shaders; the two sand offsets are not traced to the final colour yet.
- **Geometry → material table:** an SSBO with one section per AS slot, indexed by `slot × 30000 + geometry index`. It is written when a slot is rebuilt, and that slot is not in flight. Colours live in a second SSBO with a 256-byte stride.
- **Vertex access at the hit:** the trace shader reads the game's index and attribute buffers directly through buffer device addresses (`GL_EXT_buffer_reference`, table `GeoV` at binding 13). It finds the hit triangle, reads its three vertices and interpolates them by the barycentrics. Attribute buffers are kept alive like the BLAS inputs; when any cached buffer goes away, vertex reads stay off until the next rebuild. Only `RockFaceShMesh` is decoded so far. `matbaked=0` turns this off.
- **Ambient at the hit:** the game's real ambient is baked into vertices (`loc2`, `loc3`) plus a global term (frame UBO +1184, +1296 on 0.35.5+). The cubemap only adds per-pixel detail, so it is not used here.
- **Lighting at the hit** (`rt.comp`): on-screen hits keep the frame colour. An off-screen hit with a material gets `albedo × (sun colour × N·L × shadow ray + ambient) × matgain`, using the game's own frame UBO values (sun colour at +912, shade at +944). Ambient is the baked vertex light where it can be read, otherwise the shade colour. The rock shader's own formula has the same shape, so the scale matches the frame.
- **Without a material** the old fallback stays: half of the current pixel's colour.
- **Composite** (`rt_fx.comp`): `colour += surface tint × bounce`, before the game's tone mapping and bloom.
- Game facts the layer relies on: reverse-Z depth, y-up, a 1584-byte frame UBO (1696 on 0.35.5/0.35.6, sky colour at +1296), view-projection, camera, light direction, sun colour. Shaders are identified by FNV-1a hashes of their SPIR-V, and those changed by 0.35.5 (`MeshSh` family, water, grass, sun) also by their file names in `Data/Shaders/Bin`; the old hashes are kept, so older game versions are still supported.

## 🚧 Roadmap & limitations

- [x] Vulkan layer, HDR/depth access, matrix extraction
- [x] BLAS/TLAS, `ray_query` shadows, dynamic geometry (characters)
- [x] AO + bounce GI, denoiser, temporal accumulation
- [x] One-click installer + control panel
- [x] Multi-bounce GI, light from fires and emissive objects (first version, being tuned)
- [x] Locate the water and ice shaders, first reflection code
- [x] Reflections on water, ice (including steep ice by smooth vertex normals and ice under lid slabs) and on models — confirmed in game
- [x] Snow sparkles
- [x] The whole level's ground from the game files, level models from the files (experimental, off by default)
- [x] Adaptation to the 0.35.5/0.35.6 game update (shaders by file names, new frame UBO size)
- [x] Grass in the acceleration structure (experimental)
- [x] Link geometry to materials, light off-screen hits (first version)
- [x] Read vertices at the ray hit, baked ambient for `RockFaceShMesh`
- [ ] Baked ambient for the other shaders
- [ ] UV lookup at the hit instead of one colour per material
- [ ] More shaders in the material tables, per-draw tint for `MeshShSl` / `MeshSlDarkvine`
- [ ] Materials in the deep bounce mode
- [ ] Real light sources from the game instead of bright pixels (a possible clustered light list is under investigation)

Known limitations: static geometry is assumed not to move; GPU-animated objects (wind, waves) are not reflected in shadows; effects are inserted before the game's tone mapping and bloom; transparency (clouds, water, particles) is not solved; a game update can change shader hashes.

`DEVICE_LOST` on Alt+Enter has a written but unconfirmed fix.

## ⚠️ Disclaimer & license

Unofficial fan project, not affiliated with thatgamecompany. It only hooks the graphics API on your PC and modifies no game files. Use at your own risk. Source code under the [MIT license](LICENSE).

*Created by [Stalker 31]*

# Euro Truck Simulator 2 on Apple Vision Pro

This project runs the Windows PC version of **Euro Truck Simulator 2** (`eurotrucks2.exe` v1.62.2.1, DX11 + OpenVR) directly on an Apple Vision Pro. Nothing is streamed from a gaming PC, and no Mac has to stay connected while you play. A Mac does the one-time preparation and installs the app. After that, the headset runs the game by itself.

You need your own copy of Euro Truck Simulator 2. This repository holds only the runtime, translation tooling, and build scripts. It contains no game files, and it can't be used to play without owning the game.

## Does it work?

**Yes, and it plays well.** Career menus, settings, driving in-cab, Route Advisor, saves, sound (`FMOD`), head tracking, and PlayStation VR2 Sense controllers all work natively on the headset.

- **Plays great on Ultra at 100% resolution.** With ahead-of-time ARM64 split-access fixes and cab mirror passes turned off, in-cab driving runs smoothly on **Ultra** graphics settings at **100%** in-game resolution scale. The game renders at 75% (`VXRT_RENDER_SCALE=0.75`) of the headset's resolution, Apple's **MetalFX** upscales it to full sharpness, and a separate 90 Hz compositor redraws the view from your latest head position so looking around feels crisp and responsive.
- **Side windows / cab mirrors are disabled (`r_mirror_group "0"`).** All side, close, and front/kerb truck mirrors show placeholder textures in exchange for large GPU headroom—a very worthwhile tradeoff so Ultra + 100% resolution stays smooth without tracking lag or black edge bars. (Setting `r_mirror_group "1"` re-enables main left/right side mirrors only; `"3"` renders all mirrors at a steep GPU cost.)
- **No Steam popups & crisp VR UI.** `SteamInput`, `SteamController`, `ISteamInventory`, and `ISteamUGC` (`-noworkshop`) are stubbed cleanly so startup goes straight to Career Selection, and the VR UI layer renders at eye level at `2.0×` buffer scale (`r_manual_stereo_ui_buffer_scale "2.0"`).

It's an experimental hobby port, so expect the odd rough edge, but it's very much a game you can sit down and play.

## How it works

Euro Truck Simulator 2 is a Windows program. It's built for Intel/AMD processors, draws with Microsoft's Direct3D 11 and talks to VR headsets through Valve's SteamVR (`OpenVR`). The Vision Pro has none of those: it has an Apple chip, Apple's Metal graphics and Apple's own way of drawing into the headset. Four pieces translate between the two worlds.

1. **Recompiling the game ahead of time.** The game's machine code is translated from x86-64 (Intel/AMD) to ARM64 (Apple silicon) on the Mac, before the app is installed. visionOS doesn't allow apps to generate code while they run, so every piece of code the game and its companion DLLs (`fmod.dll`, `fmodstudio.dll`, `dstorage*.dll`, `hidapi.dll`, `thrustmaster_bridge_x64.dll`, `tobii_gameintegration_x64.dll`) execute is compiled ahead of time into signed Apple frameworks (`VXA_*.framework`). Pinned `splits` profiles (`tools/ets2_profiles/`) rewrite unaligned 16-byte-crossing memory accesses to eliminate `SIGBUS` kernel traps.

2. **Windows compatibility (VXRuntime).** The game expects Windows: its files, memory, threads, and system libraries. `VXRuntime` provides those on Apple's operating system, including filesystem overlay mapping and `steam_api64.dll` interface stubs (`SteamInput`, `SteamController`, `ISteamInventory`, `ISteamUGC`).

3. **Direct3D 11.1 → Metal.** `VXRuntime`'s renderer translates ETS2's Direct3D 11.1 drawing commands (`CopySubresourceRegion1`, `VSSetConstantBuffers1`/`PSSetConstantBuffers1`, deferred contexts) into Metal, backed by pre-compiled `.metallib` shaders cached on your Mac (`shadercache_fill.sh`) and Apple's **MetalFX** spatial upscaling.

4. **SteamVR → visionOS (xrizer and OpenXR).** ETS2 talks to OpenVR (`FnTable:IVRSystem_021`, `IVRCompositor_026`, `IVRRenderModels_006`). **[xrizer](https://github.com/Supreeeme/xrizer)** translates those OpenVR calls using OpenXR onto a visionOS OpenXR provider adapted from **Klepton**, handling seated-origin tracking (`ResetSeatedZeroPose`), PSVR2 Sense → XInput controller input, adaptive pose-horizon recovery, and 90 Hz compositor presentation.

## What you need

- **Your own Windows copy of Euro Truck Simulator 2** (verified with v1.62.2.1 DX11). Nothing from it is ever committed or shared.
- **A paid Apple Developer account** ($99/year). The app needs extra memory and a larger virtual address space entitlements, and Apple grants those only to paid accounts.
- **An Apple-silicon Mac** with Xcode 26 and the visionOS platform installed, and about 50 GB of free space. Keep this repository checkout in a path **without spaces** (e.g. `~/Developer/Euro-Truck-Simulator-2-Vision-Pro-Native`), as `xcodebuild` flags in `VXRuntime/Makefile` split on whitespace.
- **A Vision Pro** in Developer Mode, paired with Xcode, and **PlayStation VR2 Sense controllers** (or supported gamepad) paired to it.

### Installing the tools

Install Xcode from the App Store, then add the visionOS platform in Xcode's settings. Then install the rest with [Homebrew](https://brew.sh):

```sh
brew install xcodegen python mingw-w64
```

- **xcodegen** and **python** are needed to generate and build the visionOS project.
- **mingw-w64** is a Windows C compiler, only needed to run the runtime test suite (`make check`).

## Setting it up

There's a step-by-step install guide in [AVP-INSTALL.md](AVP-INSTALL.md) and technical reference notes in [agents.txt](agents.txt).

### 1. Tell it about your account, headset and game

```sh
mkdir -p local && cp local.example.sh local/env.sh
open -e local/env.sh
```

Fill in the values. The `local/` folder is never committed.

```sh
export XROS_TEAM_ID="YOUR_TEAM_ID"                    # your Apple team ID (developer.apple.com → Membership)
export XROS_BUNDLE_PREFIX="com.yourname.ets2vr"       # reverse-domain prefix; app becomes <prefix>.ETS2VR
export XROS_ALLOW_PROVISIONING=1                      # lets Xcode register the App ID on first build
export VXRT_DEVICE_ID="YOUR_VISION_PRO_UDID"          # from: xcrun devicectl list devices
export ETS2_ASSET_ROOT="/path/to/Euro Truck Simulator 2"
export SKYRIM_ASSET_ROOT="$ETS2_ASSET_ROOT"
```

### 2. Recompile, build shaders, and install

Prepare your local `eurotrucks2.exe` and companion DLL inputs under `build/private/ets2/inputs/` matching `tools/ets2_aot.json` (paired with the pinned hex-address split/root profiles shipped in `tools/ets2_profiles/`), then build and install:

```sh
set -a && source local/env.sh && set +a

rm -rf build/private/ets2/aot-xros-next
python3 tools/skyrim_aot_pipeline.py \
  --config tools/ets2_aot.json \
  --out build/private/ets2/aot-xros-next \
  --target xros --build
mv build/private/ets2/aot-xros build/private/ets2/aot-xros-prev 2>/dev/null || true
mv build/private/ets2/aot-xros-next build/private/ets2/aot-xros
rm -rf build/private/ets2/aot-xros-prev
ln -sfn "$PWD/build/private/ets2/aot-xros/game_fw" VXRuntime/build/xros-xrizer-fixture/game_fw

sh tools/shadercache_fill.sh build/private/ets2/shadercache xros

make -C VXRuntime xros-app \
  XROS_XRIZER_GAME=1 \
  XROS_START_WINDOW=0 \
  XROS_SDK=xros \
  XROS_ALLOW_PROVISIONING=1 \
  XROS_GAME_FW="$PWD/build/private/ets2/aot-xros/game_fw" \
  XROS_SHADER_SET="$PWD/build/private/ets2/shadercache" \
  XROS_FIXTURE_BUNDLE_ID="${XROS_BUNDLE_PREFIX}.ETS2VR" \
  XROS_DISPLAY_NAME="Euro Truck Simulator 2" \
  XROS_DEFAULT_LAUNCH="-game ets2 -xrizer -immersive"

xcrun devicectl device install app \
  --device "$VXRT_DEVICE_ID" \
  VXRuntime/build/xros-xrizer-fixture/derived/Build/Products/Debug-xros/VXRuntimeHost.app
```

### 3. Stage game files, `.navcache`, and VR config

Copy your `$ETS2_ASSET_ROOT` folder into `Documents/root/ETS2` inside `${XROS_BUNDLE_PREFIX}.ETS2VR`'s app container via `xcrun devicectl device copy to` (**never** pass `--remove-existing-content true`, as it wipes the entire container).

Good to know:

- **Pre-build your `.navcache` tip:** Computing the full Europe + DLCs navigation cache from scratch under AOT emulation takes >10 minutes. Launch the same ETS2 1.62 build once on Mac via CrossOver (~49s cache build) and copy `profiles/<HEX_ID>/` + `cache/<HEX_ID>.navcache` into `Documents/root/drive_c/users/vxrt/Documents/Euro Truck Simulator 2/` on the Vision Pro.
- **Recommended `config.cfg` values** (inside `Documents/root/drive_c/users/vxrt/Documents/Euro Truck Simulator 2/config.cfg`):
  - Keep side/cab mirror passes disabled for smooth Ultra + 100% resolution gameplay: `uset r_mirror_group "0"`, `uset r_manual_stereo_mirror_mode "0"`.
  - Keep eye-level, crisp UI: `uset r_manual_stereo_ui_y "0.0"`, `uset r_manual_stereo_ui_pitch "0.0"`, `uset r_manual_stereo_ui_dist "1.5"`, `uset r_manual_stereo_ui_fov "55"`, `uset r_manual_stereo_ui_buffer_scale "2.0"`, and `uset g_hmd_no_3d_background "1"` in your profile's `config.cfg`.

Then open **Euro Truck Simulator 2** from the Vision Pro's Home view.

## What's in this repository

| Folder | What's in it |
| --- | --- |
| `VXRuntime/` | The recompiler, the Windows compatibility layer, the Direct3D 11.1 → Metal renderer, and the visionOS app |
| `third_party/xrizer/` | xrizer (SteamVR/OpenVR → OpenXR), with the changes for Apple platforms |
| `third_party/klepton_openxr/` | The OpenXR provider for visionOS, adapted from Klepton |
| `tools/` | AOT pipeline, `ets2_aot.json`, `ets2_profiles/` (hex-address split/root lists), shader tools, and utilities |
| `tests/` | Automated tests |
| `plans/`, `research/`, `history/` | Upstream architecture notes, measurements, and decision log |

### For developers

- **Install & developer guides.** Start with [AVP-INSTALL.md](AVP-INSTALL.md) and [agents.txt](agents.txt), plus upstream background notes in [plans/2026-11-08-skyrim-vr-native-darwin-aot.md](plans/2026-11-08-skyrim-vr-native-darwin-aot.md).
- **Tests:**

```sh
make -C VXRuntime check                                  # needs mingw-w64
make -C VXRuntime native-vr-unit-check native-vr-gpu-check
bash VXRuntime/tests/test_xrizer_xros_optics_golden.sh
make -C VXRuntime xros-app XROS_CODE_SIGNING=NO          # builds the app without signing
```

## Credits and licensing

This project is based on **[Skyrim VR on Apple Vision Pro](https://github.com/gseddon/Skyrim-VR-Vision-Pro)** (`gseddon/Skyrim-VR-Vision-Pro`), which itself grew out of **[VeRantyx](https://github.com/Ag3497120/VeRantyx)** (its original README is kept in [docs/VERANTYX_UPSTREAM_README.md](docs/VERANTYX_UPSTREAM_README.md)), whose x86-64 → ARM64 recompiler and Windows compatibility layer it builds on. The original MIT notice is kept in [LICENSE](LICENSE).

It also uses, with their own licences:

- **xrizer** (GPL-3.0-or-later);
- **Klepton**'s OpenXR and controller code (MIT);
- parts adapted from **Wine** and **FFmpeg** (LGPL-2.1-or-later);
- **AMD FidelityFX CAS** (MIT);
- the Khronos OpenXR and Valve OpenVR headers.

See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for the full list and each component's licence.

Euro Truck Simulator 2 is © SCS Software. Skyrim VR is © Bethesda Softworks. Steam, SteamVR, and OpenVR are Valve's. This project isn't affiliated with SCS Software, Bethesda, Valve, or Apple. Game files, Valve and Microsoft libraries, and the recompiled game code all stay on your own machine and headset. Never redistribute them.

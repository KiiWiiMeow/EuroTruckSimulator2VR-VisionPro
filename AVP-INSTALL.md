# Installing Euro Truck Simulator 2 on Apple Vision Pro

This project runs the Windows PC version of **Euro Truck Simulator 2** (`eurotrucks2.exe` v1.62.2.1, DX11 + OpenVR) natively and standalone on Apple Vision Pro itself: your Mac compiles your own copy of the game ahead-of-time for Apple silicon and installs the app once, and the headset then plays it with no PC, no SteamVR, and no streaming.

With side/cab mirror passes disabled (`r_mirror_group "0"`), ETS2 plays smoothly on **Ultra** graphics settings at **100%** in-game resolution scale (`VXRT_RENDER_SCALE=0.75` with MetalFX spatial upscaling).

See [README.md](README.md) for architecture/status and [agents.txt](agents.txt) for full developer notes, AOT split profiles, and troubleshooting.

---

## Requirements

- **Apple-silicon Mac** with Xcode 26 and the visionOS SDK installed (plus ~50 GB+ free for staging); keep the repository checkout in a path **without spaces** (e.g. `~/Developer/Euro-Truck-Simulator-2-Vision-Pro-Native`) because `xcodebuild` flags in `VXRuntime/Makefile` split on whitespace
- **Apple Vision Pro** in Developer Mode, paired with Xcode (awake/unlocked when transferring container files)
- A **paid** Apple Developer account (required for the Increased Memory Limit and Extended Virtual Addressing entitlements on visionOS)
- **PlayStation VR2 Sense controllers** (two controllers paired and switched on) or a supported gamepad
- **Your own Windows install of *Euro Truck Simulator 2*** (verified with v1.62.2.1 DX11 — this repository includes zero game assets or Valve/Microsoft binaries)
- Homebrew packages:
  ```sh
  brew install xcodegen python mingw-w64
  ```

---

## 1. Configure `local/env.sh`

Copy the template and fill in your Apple Developer Team ID, bundle prefix, Vision Pro UDID (`xcrun devicectl list devices`), and your Windows ETS2 folder (the folder containing `bin/win_x64/eurotrucks2.exe`):

```sh
mkdir -p local && cp local.example.sh local/env.sh
```

Ensure `local/env.sh` exports:

```sh
export XROS_TEAM_ID="YOUR_TEAM_ID"
export XROS_BUNDLE_PREFIX="com.yourname.ets2vr"
export XROS_ALLOW_PROVISIONING=1
export VXRT_DEVICE_ID="YOUR_VISION_PRO_UDID"
export ETS2_ASSET_ROOT="/path/to/Euro Truck Simulator 2"
export SKYRIM_ASSET_ROOT="$ETS2_ASSET_ROOT"
```

---

## 2. Build AOT Frameworks & Pre-compile Metal Shaders

Prepare your local inputs under `build/private/ets2/inputs/` (`eurotrucks2.exe` + companion DLLs listed in `tools/ets2_aot.json`, paired with the pinned split/root profiles in `tools/ets2_profiles/`), then compile the signed visionOS AOT frameworks (`VXA_*.framework`) and Metal shaders:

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
```

*(Whenever ETS2 discovers new shaders at runtime, copy `Documents/shadercache/pending` from the device into `build/private/ets2/shadercache/`, move `.metal`/`.flags` into `pending/`, re-run `shadercache_fill.sh`, and rebuild/install the app.)*

---

## 3. Build and Install `VXRuntimeHost.app`

```sh
set -a && source local/env.sh && set +a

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

---

## 4. Stage Game Files, Profile & `.navcache` to the Headset

> **CRITICAL CONTAINER RULE:**
> **NEVER pass `--remove-existing-content true` to `xcrun devicectl device copy to`.** It wipes the entire `Documents/` / `Documents/root/` app container (including the ~38 GB `ETS2` install and saves). Always copy individual files or subdirectories without `--remove-existing-content true`. *(Keep the Vision Pro awake/unlocked while copying container files.)*

1. **Copy your Windows ETS2 install** (`$ETS2_ASSET_ROOT`) into `Documents/root/ETS2` in the `${XROS_BUNDLE_PREFIX}.ETS2VR` app container:
   ```sh
   xcrun devicectl device copy to \
     --device "$VXRT_DEVICE_ID" \
     --domain-type appDataContainer \
     --domain-identifier "${XROS_BUNDLE_PREFIX}.ETS2VR" \
     --source "$ETS2_ASSET_ROOT" \
     --destination "Documents/root/ETS2"
   ```

2. **Pre-build the navigation cache (`.navcache`, strongly recommended):**
   Building the full Europe + DLCs navigation cache from scratch under AOT emulation takes 10+ minutes. Instead, launch the same ETS2 1.62 build once on Mac via CrossOver (~49s nav cache build), exit cleanly, and copy both `profiles/<HEX_ID>/` and `cache/<HEX_ID>.navcache` from `~/Documents/Euro Truck Simulator 2/` into:
   `Documents/root/drive_c/users/vxrt/Documents/Euro Truck Simulator 2/`

---

## 5. Recommended Graphics, Mirror & VR UI Settings (`config.cfg`)

In `Documents/root/drive_c/users/vxrt/Documents/Euro Truck Simulator 2/config.cfg`:

- **Ultra + 100% resolution with side/cab mirrors disabled (recommended):**
  ETS2 runs smoothly on **Ultra** graphics settings at **100%** in-game resolution when all physical side/cab mirror passes are disabled (leaving placeholders in the mirrors in exchange for very smooth head tracking and frame times):
  ```cfg
  uset r_mirror_group "0"
  uset r_manual_stereo_mirror_mode "0"
  ```
  *(Use `r_mirror_group "1"` to enable main left/right side mirrors only, or `"3"` for all cab mirrors at a significant GPU cost.)*
- **Crisp, eye-level VR menus & Route Advisor:**
  ```cfg
  uset r_manual_stereo_ui_y "0.0"
  uset r_manual_stereo_ui_pitch "0.0"
  uset r_manual_stereo_ui_dist "1.5"
  uset r_manual_stereo_ui_fov "55"
  uset r_manual_stereo_ui_buffer_scale "2.0"
  ```
- In your active profile's `config.cfg`, keep `uset g_hmd_no_3d_background "1"`.

Open **Euro Truck Simulator 2** from the visionOS Home View (or via `xcrun devicectl device process launch --device "$VXRT_DEVICE_ID" --terminate-existing "${XROS_BUNDLE_PREFIX}.ETS2VR"`).

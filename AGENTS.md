# EuroTruck2AVP (ETS2VR) — Working on the Native Darwin / Apple Vision Pro Port

## Start here

Read [agents.txt](agents.txt) first for the active **Euro Truck Simulator 2 (`eurotrucks2.exe` v1.62.2.1 DX11/OpenVR)** Apple Vision Pro (`xros`, `${XROS_BUNDLE_PREFIX}.ETS2VR`) port guide, AOT split profiles, Metal shader cache workflow, `.navcache` staging, and device deployment commands.

Background reference docs (from the underlying VXRuntime / Skyrim VR architecture) live in [plans/2026-11-08-skyrim-vr-native-darwin-aot.md](plans/2026-11-08-skyrim-vr-native-darwin-aot.md), [research/2026-11-08-avp-play-xrizer.md](research/2026-11-08-avp-play-xrizer.md), `third_party/xrizer/README.md`, and `SOURCE.md`. Always verify actual source, `tools/ets2_aot.json`, and target runtime behavior directly before relying on legacy docs.

> **CRITICAL CONTAINER RULE:**
> **NEVER pass `--remove-existing-content true` to `xcrun devicectl device copy to`.** It wipes the entire `Documents/` / `Documents/root/` app container (including the ~38 GB `Documents/root/ETS2` install, saves, and `.navcache` files). Always copy individual files or subdirectories without `--remove-existing-content true`.

## Direction and useful context

- **Final target:** Standalone Apple Vision Pro execution (`RealityDevice14,1`, configured via `VXRT_DEVICE_ID` and `${XROS_BUNDLE_PREFIX}.ETS2VR` in `local/env.sh`). A Mac prepares AOT frameworks (`build/private/ets2/aot-xros/game_fw`), compiles `.metallib` shaders (`build/private/ets2/shadercache/`), and installs `VXRuntimeHost.app`; headset gameplay runs natively with zero PC/Mac streaming and zero external SteamVR.
- **CPU Recompilation & Split Profiles:** Use `VXRuntime`'s x86-64-to-ARM64 AOT compiler (`tools/skyrim_aot_pipeline.py --config tools/ets2_aot.json --out <new-dir> --target xros --build`). Both the game `.exe` and companion DLLs (`fmod.dll`, `fmodstudio.dll`, `tobii_gameintegration_x64.dll`) require pinned `splits` profiles (`tools/ets2_profiles/*_splits.txt`) so unaligned accesses crossing 16-byte boundaries emit `DMB ISH; LDR/STR; DMB ISH` instead of faulting (`SIGBUS` / `xa_fix_split`). Keep `ets2_roots.txt` (`0x14053fe6a`) and `fmod_roots.txt` pinned in `tools/ets2_aot.json`.
- **Graphics & VR Bridge:** Keep the D3D11.1-to-Metal renderer (`VXRuntime/src/d3d11*.m`, `dxbc.c`, `dxgi.m`), `xrizer` OpenVR→OpenXR layer (`VXRuntime/src/xrizer_guest_bridge.c`, `xrizer_openvr_exports.c`, `xrizer_guest_d3d.m`, `xrizer_xros_host.m`), `native_vr_present.m`, and the OpenXR PSVR2 Sense → XInput bridge (`xrizer_xros_controllers.c`, `input.m`).
- **Steam & Launch Flags (`VXRuntime/xros/app/Sources/main.m`, `VXRuntime/src/loader.c`):** `ets2_start()` launches `eurotrucks2.exe` with `-experimental_vr -openvr -rdevice dx11 -nodstorage -noworkshop` (using the default `VXRT_RENDER_SCALE=0.75` in `xrizer_xros_fixture.m`). `loader.c` provides `VXRT_STEAM_STUB=1` interface stubs (`steam_zero_iface()` for `SteamInput`/`SteamController`, `steam_inventory_iface()` for `STEAMINVENTORY_INTERFACE`, `steam_ugc_iface()` for `STEAMUGC_INTERFACE`).
- **Provenance & Licensing:** GPL/LGPL reuse (including `xrizer` and AVP Play / Klepton changes) is authorized while preserving source/license notices and `THIRD_PARTY_NOTICES.md`. Keep Wine (`LGPL-2.1-or-later`) and FFmpeg (`LGPL-2.1-or-later`, no GPL parts) strictly scoped to their existing files and documented notices. Never copy ReactOS code, never fake ownership, never redistribute game files, `.scs` assets, Microsoft/Valve libraries, or AOT-compiled binaries. Game inputs live only under git-ignored `build/private/`.

## How to work

- Keep `VXRuntime/` changes clean, bounded, and tested. No JIT, debugger-assisted execution, or runtime CPU code generation on visionOS (`VXRT_AOT_STRICT=0` only handles external DLL/root coverage limits, zero fallback to translator).
- Native C/Objective-C callbacks exposed to Windows x86-64 guest code must use `WINAPI` (`__attribute__((ms_abi))`) and verified vtable layouts (`FnTable:IVRCompositor_026`, `ISteamInventory003`, `ISteamUGC017`, `ID3D11DeviceContext1`).
- Keep `local/env.sh`, `build/private/`, saves, and user profiles private and untouched unless explicitly backing up or fixing specific config keys (`r_mirror_group "0"`, `r_manual_stereo_mirror_mode "0"`, `r_manual_stereo_ui_buffer_scale "2.0"`, `g_hmd_no_3d_background "1"`). With side/cab mirrors disabled (`r_mirror_group "0"`), ETS2 plays great on Ultra settings at 100% in-game resolution; keep mirror passes off by default for smooth performance.
- Do not install or launch onto a physical headset while the user is actively playing without checking or coordinating, and never commit `build/private/` artifacts.

## Verification and reporting

Run the runtime and visionOS checks relevant to your changes:

```sh
make -C VXRuntime check
make -C VXRuntime native-vr-unit-check native-vr-gpu-check native-vr-check
bash VXRuntime/tests/test_xrizer_xros_optics_golden.sh
make -C VXRuntime xros-app XROS_CODE_SIGNING=NO
make -C VXRuntime XROS_SDK=xrsimulator xros-lib xros-aot-tests
```

For full signed device builds (`VXRuntimeHost.app` for `${XROS_BUNDLE_PREFIX}.ETS2VR`), source `local/env.sh` and build with `XROS_XRIZER_GAME=1 XROS_START_WINDOW=0 XROS_GAME_FW=... XROS_SHADER_SET=...` as documented in [agents.txt](agents.txt).

Always distinguish static checks, unit tests, simulator probes, and physical headset verification in your reporting, and report only directly observed commands, symbols, and outputs.

`AGENTS.md` is the instruction source. After editing it, run `python3 tools/vxrt_agents.py sync` and `python3 tools/vxrt_agents.py check`; do not hand-edit generated agent rules.

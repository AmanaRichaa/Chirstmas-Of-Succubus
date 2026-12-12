# Christmas of Succubus (v1.0) — English Translation Patch

Non-destructive English translation patch for **Christmas of Succubus** (v1.0, Unity 6000.3.12f1 Mono) powered by BepInEx `5.4.23.3` and the `ChristmasOfSuccubusEN` runtime plugin.

## Coverage
- **Text:** 5,248 / 5,248 player-facing units translated and reviewed (story & H scenes, menus, management screens, upgrades, tutorials, Field Guide, gallery, tooltips, and popups).
- **Images:** 17 / 17 player-facing Japanese textures replaced at runtime (including title logo, epilogue card, and all tutorial/Field Guide illustrations).
- **Layout:** 42 deterministic UI layout rules (`117` ops) fitted and visually verified in-engine at `1920x1080` reference resolution.
- **Original game files:** Untouched.

## Install
1. Use a clean copy of **Christmas of Succubus v1.0** (the folder containing `Christmas of Succubus.exe`).
2. Extract the release patch archive into that folder so that `winhttp.dll`, `doorstop_config.ini`, `.doorstop_version`, and the `BepInEx/` folder sit next to `Christmas of Succubus.exe`.
3. Launch the game normally.

## Uninstall
Delete `winhttp.dll`, `doorstop_config.ini`, `.doorstop_version`, `Christmas of Succubus English README.txt`, and the `BepInEx/` folder.

## Notes
- To temporarily disable the translation without uninstalling, edit `BepInEx/config/dazedtl.christmasofsuccubus.english.cfg` (generated on first run) and set `Enabled = false`.
- Saves and settings stay in `%USERPROFILE%\AppData\LocalLow\Raku_Rai\Christmas of Succubus` and are not modified by the patch.
- For troubleshooting, set `[Logging.Disk] Enabled = true` in `BepInEx/config/BepInEx.cfg`, reproduce the issue, and inspect `BepInEx/LogOutput.log`.

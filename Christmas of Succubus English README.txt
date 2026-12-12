Christmas of Succubus (v1.0) — English patch
=============================================

What it does
- Translates the whole game into English while it runs: story and H scenes, menus, management screens,
  upgrades, tutorials and help pages (including their screenshots), gallery titles and the title screen.
- No game file is modified. The patch adds BepInEx 5.4.23.3 (a mod loader) and the plugin
  BepInEx/plugins/ChristmasOfSuccubusEN/.

Install
1. Use the game folder of version v1.0 (the one containing "Christmas of Succubus.exe").
2. Extract this archive into that folder so that winhttp.dll and the BepInEx folder sit next to the exe.
3. Start the game as usual.

Uninstall
- Delete winhttp.dll, doorstop_config.ini, .doorstop_version and the BepInEx folder.

Notes
- Switch the translation off without uninstalling: BepInEx/config/dazedtl.christmasofsuccubus.english.cfg
  (created after the first start) -> Enabled = false.
- Saves and settings are not touched (they stay in AppData\LocalLow\Raku_Rai).
- Saves made with the Japanese game keep any text the game stored in them (for example route names you
  typed or the last transport notice) in Japanese.
- If something shows up in Japanese or a story script does not load, set [Logging.Disk] Enabled = true in
  BepInEx/config/BepInEx.cfg, reproduce it and send BepInEx/LogOutput.log with your report.
- Hidden command from the original Readme (unlock all CGs): on the title screen press
  Up, Up, Down, Down, Left, Right, Left, Right, B, A on the keyboard.

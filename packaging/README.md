# Shared Loot

Install the same version on every PC. Seamless Co-op is required.

1. Close Elden Ring. Put the `shared-loot` folder beside `modengine2_launcher.exe`, replacing the previous Shared Loot files if updating.
2. Add `"shared-loot/SharedLoot.dll"` to `external_dlls` in `config_eldenring.toml`, keeping your existing DLL entries. For Seamless at the launcher root, the list is

```toml
external_dlls = ["ersc.dll", "shared-loot/SharedLoot.dll"]
```

3. Launch through your usual `launchmod_eldenring.bat` and join through Seamless.

Eligible world loot and shop purchases are shared with connected players. Incoming gifts wait through death, loading and open menus. Marked player-dropped items are excluded from sharing.

Edit `SharedLoot.ini` and restart to change settings. Shop sharing is on and logging is off by default. Randomizer players should use matching generated files.

Downloads and feedback are available on [GitHub](https://github.com/Adriaan-dH/elden-ring-shared-loot).

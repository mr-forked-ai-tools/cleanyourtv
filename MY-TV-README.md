# My TV: what was done

Mi TV MiTV-AXSO0 (`dangal`, Android TV 9, firmware PI.6036), set up on 2026-12-05 with
CleanYourTV at commit `4f357655`. Nothing was uninstalled or rooted; packages were only
disabled with `pm disable-user --user 0`.

## What changed

- **Home screen:** the CleanYourTV launcher (`com.gathin.tvhome`) replaced the stock one
  (`com.google.android.tvlauncher`, now disabled).
- **Dock (7 slots):** Netflix, Prime Video, JioHotstar, SonyLIV, ZEE5, Apple TV, Amazon Music.
  Set in `launcher\app\src\main\res\values\config.xml`, the only repo file edited.
- **Theme:** `ruska`, pushed on 2026-12-06 from `my-ruska` (same settings, wallpaper
  resized to the TV's 1280×720, plus `wallpaper_true_color` to stop banding in the sky; take
  that key out and push again if Home ever feels slow). (`family` was tried
  first, as a copy with `columns` set to 7.) Remove it with
  `powershell -ExecutionPolicy Bypass -File tools\theme.ps1 -TvHost <tv-ip> -Reset`.
- **Debloat list:** `my-axso0.txt` (the repo's `examples\xiaomi-mitv-axso0\debloat.txt` with my
  changes). 20 packages on the TV were disabled by it.
- **Added to the list:** ShemarooMe, Partner setup, Partner auto-install (`amelie`).

## What was kept on

Voice search (Katniss, Pumpkin), Mi Cast / Miracast (MiLink, SmartShare, WFD sink), firmware
updates, Mi Gallery, Mi Music, the Play Store, Play Services, Gboard, the TV app and all inputs.

Chromecast built-in (`com.google.android.apps.mediashell`) is **disabled**: casting from a phone
will not work until it is enabled again.

## Already disabled before this setup (left alone)

`com.android.camera2`, `com.android.gallery3d`, `com.google.android.videos`,
`com.google.android.youtube.tv`, `com.google.android.play.games`.

The Play Store (`com.android.vending`) was also disabled before; it was enabled again on
2026-12-05. To switch it: `pm disable-user --user 0 com.android.vending` or
`pm enable --user 0 com.android.vending`, or TV Settings → Apps → Show system apps.

## Commands

Run from this folder in PowerShell. USB debugging must be on at the TV first
(Settings → Device Preferences → Developer options) and `<tv-ip>` below is the TV's address on the home network.

```powershell
$env:TV_HOST = "<tv-ip>"   # the TV's address on the home network

# Check: is the TV reachable, what is disabled
tools\venv\Scripts\python.exe -I tools\tv.py --probe
tools\venv\Scripts\python.exe -I tools\tv.py "pm list packages -d"

# Undo everything: stock launcher back, the 20 packages enabled again
powershell -ExecutionPolicy Bypass -File tools\restore.ps1 -TvHost $env:TV_HOST my-axso0.txt

# Enable one package again (example: Chromecast built-in)
tools\venv\Scripts\python.exe -I tools\tv.py "pm enable --user 0 com.google.android.apps.mediashell"

# Rebuild and reinstall the launcher after changing the dock
$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"
$env:ANDROID_HOME = "$env:LOCALAPPDATA\Android\Sdk"
powershell -ExecutionPolicy Bypass -File launcher\build-and-install.ps1 -TvHost $env:TV_HOST

# Confirm ADB is closed (only "closed", exit 0, counts)
tools\venv\Scripts\python.exe -I tools\adb-closed.py $env:TV_HOST
```

Without a PC: TV Settings → Apps → Show system apps → pick the app → Enable.

## Keep these

- `C:\Users\<me>\.cleanyourtv\recovery-<tv-ip>-<id>.json`: the undo record, the only copy.
- `backup\2026-12-05_2037\`: package lists, settings and the stock home screenshot from before.
- `tools\adbkey\`: the key the TV trusts. Never share or commit it, nor `backup\`, `shots\`, `work\`.

## Reminders

- **Turn USB debugging off when done** (Developer options → USB debugging off, Revoke USB
  debugging authorisations, then restart the TV). While it is on, anything on the Wi-Fi can
  control the TV.
- After a firmware update, some disabled packages may come back; run the check command and
  compare. `com.google.android.leanbacklauncher` reappearing is expected.
- The launcher's key-helper services are off (they can break holding the volume button). The
  Mi TV button fix in `docs\devices\xiaomi-mitv-axso1-mi-button.md` was not applied.
- Private DNS was not set.

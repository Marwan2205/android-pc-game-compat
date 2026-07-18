# ADB Environment

Device: OPPO Reno14 F, ColorOS, Android 16, non-rooted

## Tools
- LADB / aShell You (wireless ADB, no PC required)

## Working Commands
- `settings put global/system/secure`
- `wm density` / `wm size`
- `am force-stop`
- `pm disable-user`

## Blocked Commands
- `pm install`
- `pm grant`
- `setprop persist.sys.*`

## Elevated Permissions
- Shizuku recommended as the path for elevated permissions without full root
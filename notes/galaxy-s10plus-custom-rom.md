---
name: galaxy-s10plus-custom-rom
description: User's Galaxy S10+ runs a ColorOS port; how it was flashed and fixes that worked
type: user
---

User has a Samsung Galaxy S10+ `SM-G975F` with an unlocked bootloader (Knox tripped).
On 2026-12-14 they flashed `ColorOS17.0.1_S10plus_TEST_20261213` with ExtremeROM Nexus TWRP (Odin, then adb sideload). It booted.

- This ROM bootlooped after TWRP "Format Data"; its install script requires the separate FormatData zip instead. Sideloading `S10plus_ColorOS_FormatData2.zip` fixed it.
- Play Store was fixed by installing the APKMirror `.apkm` with `adb install-multiple`.
- Stock `G975F` firmware had not been confirmed downloaded as a rescue.

2027-01-01: PC can control this phone over USB: adb (winget Google.PlatformTools) plus the mobile-mcp server in Claude Code user config. adb reports model PJZ110 because of the port.

Phone alarms: run `phone-alarms [on|off] [FROM] [TO]` (default on 06:00 06:25; script C:\Users\azzce\Scripts\phone_alarms.py). Run it directly, no screenshots needed. The user unlocks the phone first.

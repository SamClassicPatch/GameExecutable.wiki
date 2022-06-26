## Custom Serious Sam Executable

This custom Serious Sam Classic executable file includes a number of modern enhancements that aren't present in the original code, nor in the official Steam patch.

Original source code of the executable is taken from the `SeriousSam` project from [Serious Engine 1.10](https://github.com/Croteam-official/Serious-Engine).

This project is based on **Serious Engine 1 SDK** (v1.05 or v1.07), meaning that it's perfectly compatible with vanilla classics.

## Key features
- `[Steam]` Aspect ratio button, separating resolutions into different lists.
- `[Steam*]` More screen resolutions. Includes 4:3, 16:9, 16:10 and 21:9 resolutions as well as other resolutions of similar formats in those lists, such as 5:4 (under 4:3) and 3:2 (under 16:10).
- Borderless window mode. "Fullscreen" switch has been replaced with the "Window Mode" that includes "Window", "Borderless" and "Fullscreen" options.
- Game render in the menu background (`sam_bBackgroundGameRender` command).
- Custom FOV command that works in all gamemodes (`sam_fCustomFOV` command). Limited to the 60-110 range.
- `[Steam]` FOV patching based on aspect ratio (`sam_bUseVerticalFOV` command). Works on top of custom FOV.
- Toggleable red screen on damage (`sam_bRedScreenOnDamage` command).
- Levels from other games on Serious Engine 1 (such as Nitro Family or Serious Sam Revolution) can now be safely stored in the game folder without crashing the game on start but they cannot be played.
- Up to 255 characters for editing player names and teams in-game.
- Menu elements now scale according to the window height instead of width (which previously made everything look too big with very little gaps).
- `[Steam*]` Working server list via new query manager. Supports 3 different protocols: Legacy, DarkPlaces, GameAgent (`ms_iProtocol` command).
- Command for checking what FOV is currently set (`sam_bCheckFOV` command).
- Removed "Waiting for server to continue" message from demos after changing levels.
- `[Steam*]` Fixed mip distances on wider resolutions that caused things to disappear sooner on the same vertical FOV (`sam_bFixMipDistance` command).
- Reworked "Wide screen" (`sam_bWideScreen`) functionality and replaced the command with `sam_bAdjustForAspectRatio` (enabled by default).
- `[Steam*]` Weapon viewmodel FOV is now adjusted according to the aspect ratio (`sam_bFixViewmodelFOV` command).

```
[Steam] - included in the official Steam patch.
[Steam*] - partial inclusion in the official patch.
 - Lack of 21:9 and other resolutions.
 - Only one master server protocol.
 - Mip distance adjustments are broken.
 - Weapon viewmodel positions are being changed instead of the FOV.
```

Values of commands from this custom executable are stored in `Scrips/CustomSymbols.ini` config file but only if they've been changed at least once.
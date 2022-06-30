## Patched Serious Sam Executable

This custom Serious Sam Classic patch includes a number of modern enhancements that aren't present in the original code, nor the official Steam patches.

Original source code of the executable is taken from the `SeriousSam` project from [Serious Engine 1.10](https://github.com/Croteam-official/Serious-Engine).

This project is based on **Serious Engine 1 SDK**, meaning that it's perfectly compatible with vanilla classic games.

### Supported games
- Serious Sam: The First Encounter v1.05
- Serious Sam: The Second Encounter v1.05
- Serious Sam: The Second Encounter v1.07

[Download the latest release here.](https://github.com/DreamyCecil/SamExePatch/releases/latest)

## Features
- `Steam` Aspect ratio button, separating resolutions into different lists.
- `Steam*` More screen resolutions. Includes 4:3, 16:9, 16:10 and 21:9 resolutions as well as other resolutions of similar formats in those lists, such as 5:4 (under 4:3) and 3:2 (under 16:10).
- Borderless window mode. "Fullscreen" switch has been replaced with the "Window Mode" that includes "Window", "Borderless" and "Fullscreen" options.
- Game render in the menu background.
- Custom FOV command that works in all gamemodes. Limited to the 60-110 range.
- `Steam` FOV patching based on aspect ratio. Works on top of custom FOV.
- Toggleable red screen on damage.
- Levels from other games on Serious Engine 1 (such as Nitro Family or Serious Sam Revolution) can now be safely stored in the game folder without crashing the game on start but they cannot be played.
- Up to 255 characters for editing player names and teams in-game.
- Menu elements now scale according to the window height instead of width (which previously made everything look too big with very little gaps).
- `Steam*` Working server list via new query manager. Supports 3 different protocols: Legacy, DarkPlaces, GameAgent.
- Command for checking what FOV is currently set.
- Removed "Waiting for server to continue" message from demos after changing levels.
- `Steam*` Fixed mip distances on wider resolutions that caused things to disappear sooner on the same vertical FOV.
- Reworked "Wide screen" functionality that fixes HUD display on wider resolutions (enabled by default).
- `Steam*` Weapon viewmodel FOV is now adjusted according to the aspect ratio.
- Separation of config options (such as `Game Options` or configs in `Advanced Options`) into groups under different option tabs for easier navigation.

```
Steam - included in the official Steam patch.
Steam* - partial inclusion in the official patch.
 - Lack of 21:9 and other resolutions.
 - Only one master server protocol.
 - Mip distance adjustments are broken.
 - Weapon viewmodel positions are being changed instead of the FOV.
```

## Custom console commands
This Serious Sam executable patch includes a number of its own commands for manipulating new features or just disabling them.

- `PatchInfo()` - Display information about the patched executable. Includes release version number.
- `sam_bBackgroundGameRender` - Keep rendering the game while in menu instead of the menu background (enabled by default).
- `sam_bAdjustForAspectRatio` - Set screen's wide adjustment according to the aspect ratio of the game window; fixes HUD display on wide resolutions (enabled by default; replaces `sam_bWideScreen`).
- `sam_bOptionTabs` - Toggle config option separation by tabs on the left (enabled by default).
- `sam_bUseVerticalFOV` - Adjust player view FOV according to the aspect ratio of the game window (enabled by default).
- `sam_fCustomFOV` - Set custom FOV for the player view regarding of gamemode in the 60-110 range (set to `-1` by default).
- `sam_fThirdPersonFOV` - Set custom FOV specifically for the player's third person view in the 60-110 range (set to `-1` by default).
- `sam_bFixMipDistance` - Adjust mip distances according to the aspect ratio of the game window (enabled by default).
- `sam_bFixViewmodelFOV` - Adjust FOV of weapon viewmodels according to the aspect ratio of the game window (enabled by default).
- `sam_bCheckFOV` - Display currently set horizontal and vertical FOV.
- `sam_bRedScreenOnDamage` - Toggle screen reddening upon taking damage (enabled by default).
- `ms_strGameAgentMS` - Master server IP to use for GameAgent (`master.333network.com` by default).
- `ms_strMSLegacy` - Master server IP to use for Legacy master server (`master.333network.com` by default).
- `ms_strDarkPlacesMS` - Master server IP to use for DarkPlaces (`192.168.1.4` by default).
- `ms_bDebugOutput` - Display debug information while interacting with the master server (disabled by default).
- `ms_iProtocol` - Which master server protocol to use (set to `MS_LEGACY` by default).
  - `0` / `MS_LEGACY` - Legacy master server protocol (GameSpy replacement).
  - `1` / `MS_DARKPLACES` - DarkPlaces protocol.
  - `2` / `MS_GAMEAGENT` - GameAgent protocol (from SE1.10).

Values of commands from this patched executable are stored in `Scripts/CustomSymbols.ini` config file but only if they've been changed at least once.

## Notes
- If you wish to change player view FOV, it's advised to use `sam_fCustomFOV` command from now on instead of `plr_fFOV` unless you want closer zoom in Cooperative gamemode. In which case it's advised to disable `sam_bUseVerticalFOV` and set `sam_fCustomFOV` to `-1`.
- If HUD seems too big and overlaps with other elements (especially while using `sam_bAdjustForAspectRatio`), consider scaling the HUD down using `hud_fScaling`. The value of `0.75` seems good enough even for 21:9.
- `sam_bFullscreen` command has been removed and `sam_iWindowMode` took its place, which is being saved in `Scripts/PersistentSymbols.ini` instead of `Scripts/CustomSymbols.ini` in order to properly set window mode upon game start.
- If you get an error *"Cannot set function patch..."*, make sure that you've installed the executable for the right game version. Otherwise try restarting your PC.

## Special thanks
- [**ZCaliptium**](https://github.com/zcaliptium) - tips and ideas 
- **Supersniper98** - testing
## Patched Serious Sam Executable

This custom Serious Sam Classic patch includes a number of modern enhancements that aren't present in the original code, nor the official Steam patches.

Original source code of the executable is taken from the `SeriousSam` project from [Serious Engine 1.10](https://github.com/Croteam-official/Serious-Engine).

This project is based on **Serious Engine 1 SDK**, meaning that it's perfectly compatible with vanilla classic games.

### Supported games
- Serious Sam: The First Encounter v1.05
- Serious Sam: The Second Encounter v1.05
- Serious Sam: The Second Encounter v1.07

[Download the latest release here.](https://github.com/DreamyCecil/SamExePatch/releases/latest)

- [List of features](https://github.com/DreamyCecil/SamExePatch/wiki/List-of-features)
- [Console commands](https://github.com/DreamyCecil/SamExePatch/wiki/Console-commands)

## Notes
- If you wish to change player view FOV, it's advised to use `sam_fCustomFOV` command from now on instead of `plr_fFOV` unless you want closer zoom in Cooperative gamemode. In which case it's advised to disable `sam_bUseVerticalFOV` and set `sam_fCustomFOV` to `-1`.
- If HUD seems too big and overlaps with other elements (especially while using `sam_bAdjustForAspectRatio`), consider scaling the HUD down using `hud_fScaling`. The value of `0.75` seems good enough even for 21:9.
- `sam_bFullscreen` command has been removed and `sam_iWindowMode` took its place, which is being saved in `Scripts/PersistentSymbols.ini` instead of `Scripts/CustomSymbols.ini` in order to properly set window mode upon game start.
- If you get an error *"Cannot set function patch..."*, make sure that you've installed the executable for the right game version. Otherwise try restarting your PC.

## Special thanks
- [**ZCaliptium**](https://github.com/zcaliptium) - tips and ideas 
- **Supersniper98** - testing
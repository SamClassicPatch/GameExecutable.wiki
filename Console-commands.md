This Serious Sam patch includes a number of its own commands for manipulating new features or just disabling them.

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
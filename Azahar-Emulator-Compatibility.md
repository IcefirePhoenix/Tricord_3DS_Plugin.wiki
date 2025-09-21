<p align="center">
<img src="https://github.com/user-attachments/assets/7286043a-9c3d-441f-85e3-cab092bc8883">
</p>

Tricord works by manipulating RAM data, and since the memory layout found on emulators (Azahar, Citra, Lime3DS, etc.) may not be 1:1 with the mapping found on original hardware memory, we can't always guarantee compatibility. Our testing is done on the [latest release](https://azahar-emu.org/pages/download/) of Azahar. Your mileage may vary on older builds or other emulators.

In addition, it has been found that having mods installed on Citra / Azahar will cause the majority of Tricord's entries to have no effect. It is recommended to disable mods before using Tricord. To do this, right-click on Tri Force Heroes in the emulator's title list. On Azahar, hover on "Open" and select "Mods Location". On Citra, simply click on "Open Mods Location".

From there, you can backup and delete the `romfs` folder. Or, alternatively, rename the `romfs` folder to something else, for example, `romfs-disabled`. This will prevent the mods from being applied—making Tricord more usable—while keeping the mod's files in the same location. This way, the mods can be easily reinstalled whenever you want by renaming the folder back to `romfs`.

***

This page functions as a directory for Azahar Emulator compatibility. On this page, you'll find a list of every menu entry in Tricord's Code Collection, as well as Freecam, Game Modes, and the QOL patch, and you will find a note indicating whether it is confirmed to be compatible on emulator, incompatible, or inconclusive. In some cases where menu entry lists are long and verbose, they are grouped up with similar entries.

> [!IMPORTANT]
> This page is not frequently updated by the Tricord Team, as we do not have the time to budget into testing all of our features on emulator at each new release. Instead, this page is open to crowd-sourced data. If you are running the **latest version of Azahar,** and you notice something that doesn't align with the data here, or find conclusive data for entries marked "inconclusive", please let us know about it! You can get in contact with us via the [TFH Modding Discord server](https://tinyurl.com/TFHmodding).

**Legend:**
- Compatible: ✓
- Incompatible: X
- Inconclusive: ? 

***

# Compatibility by Menu Entry

<table><thead>
  <tr>
    <th>Menu</th>
    <th>Major Folder</th>
    <th>Subfolder 1</th>
    <th>Subfolder 2</th>
    <th>Menu Entry</th>
    <th>Compatibility</th>
  </tr></thead>
<tbody>
  <tr>
    <td rowspan="92">Code Collection</td>
    <td rowspan="10">Costumes</td>
    <td colspan="3">Change Player Costume</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="3">Prevent Doppel costume resets (in the lobby)</td>
    <td>X</td>
  </tr>
  <tr>
    <td rowspan="2">Cosmetic Costumes</td>
    <td colspan="2">Enable / Set Cosmetic Costumes</td>
    <td>X</td>
  </tr>
  <tr>
    <td colspan="2">Set custom sword model(s)</td>
    <td>?</td>
  </tr>
  <tr>
    <td rowspan="3">Costume Effects</td>
    <td colspan="2">Individual Costume Effects</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">All-Player Costume Effects</td>
    <td>X</td>
  </tr>
  <tr>
    <td colspan="2">Bonus Costume Effects</td>
    <td>?</td>
  </tr>
  <tr>
    <td colspan="3">Costume Randomizers</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="3">Force Bear Minimum / Maximum</td>
    <td>X</td>
  </tr>
  <tr>
    <td colspan="3">Restore Great Fairy Costume</td>
    <td>?</td>
  </tr>
  <tr>
    <td rowspan="2">Emotes</td>
    <td colspan="3">Drablands Emote Swapper</td>
    <td>X</td>
  </tr>
  <tr>
    <td colspan="3">Lobby Emote Swapper</td>
    <td>X</td>
  </tr>
  <tr>
    <td rowspan="11">Player</td>
    <td rowspan="7">Player Status Toggles</td>
    <td colspan="2">Collision</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Animation storage</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Spawn</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Jinxed</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Visibility</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Invincibility</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">PvP</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="3">Bypass Doppel Master dialogue cutscene</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="3">Position save / load touchscreen toggle</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="3">Bring Doppels to your position via hotkey</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="3">Set custom player model size</td>
    <td>✓</td>
  </tr>
  <tr>
    <td rowspan="24">Gameplay</td>
    <td rowspan="5">Instant Warp</td>
    <td colspan="2">Bookmarked Locations</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Warp to any location</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Warp to any stage in current Drablands level</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Return to last warp</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Reset the current area via hotkey</td>
    <td>✓</td>
  </tr>
  <tr>
    <td rowspan="3">Health &amp; Fairies</td>
    <td colspan="2">Set maximum heart containers</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Infinite health</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Infinite fairies</td>
    <td>✓</td>
  </tr>
  <tr>
    <td rowspan="5">Energy</td>
    <td colspan="2">Infinite energy</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Set maximum energy</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Set energy consumption multiplier</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Set energy consumption by item / action</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Use large energy gauge graphic</td>
    <td>X</td>
  </tr>
  <tr>
    <td rowspan="7">Movement</td>
    <td colspan="2">Ground Physics</td>
    <td>✓</td>
  </tr>
  <tr>
    <td rowspan="4">Moon Jump &amp; Flight</td>
    <td>Moon Jump</td>
    <td>✓</td>
  </tr>
  <tr>
    <td>Flight</td>
    <td>✓</td>
  </tr>
  <tr>
    <td>Auto-hover</td>
    <td>✓</td>
  </tr>
  <tr>
    <td>Adjust speeds</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Control all players</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Set custom movement speed</td>
    <td>✓</td>
  </tr>
  <tr>
    <td rowspan="3">Enemies</td>
    <td colspan="2">Insta-kill</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Invincible</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Disable Coliseum Wallmaster</td>
    <td>?</td>
  </tr>
  <tr>
    <td>Challenges</td>
    <td colspan="2">Infinite time</td>
    <td>✓</td>
  </tr>
  <tr>
    <td rowspan="7">Items</td>
    <td rowspan="4">Player Items</td>
    <td colspan="2">Set current item</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Set strafing speeds</td>
    <td>X</td>
  </tr>
  <tr>
    <td colspan="2">Remove current items</td>
    <td>X</td>
  </tr>
  <tr>
    <td colspan="2">Freeze current items</td>
    <td>✓</td>
  </tr>
  <tr>
    <td rowspan="3">Shadow Link Items</td>
    <td colspan="2">Disable Shadow Link item usage</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Set Shadow Link item</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Reset Shadow Link items</td>
    <td>✓</td>
  </tr>
  <tr>
    <td rowspan="14">Rendering</td>
    <td rowspan="7">Overlays</td>
    <td rowspan="3">Status Messages</td>
    <td>Edit name colors</td>
    <td>✓</td>
  </tr>
  <tr>
    <td>Restore default name colors</td>
    <td>✓</td>
  </tr>
  <tr>
    <td>Disable status messages</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Hide HUD</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Display current respawn location</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Force visibility of Treasure Chest contents</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Swap single player loading screen</td>
    <td>✓</td>
  </tr>
  <tr>
    <td rowspan="3">Textures</td>
    <td colspan="2">Swap Link textures</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Force visibility of Cheer Outfit pom poms</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Hide Doppel masks</td>
    <td>✓</td>
  </tr>
  <tr>
    <td rowspan="4">Environment &amp; Other</td>
    <td colspan="2">Disable fog effects</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Force costume aura visibility</td>
    <td>X</td>
  </tr>
  <tr>
    <td colspan="2">Force Sword Suit blue sword particles</td>
    <td>X</td>
  </tr>
  <tr>
    <td colspan="2">Disable player light sources in dark stages</td>
    <td>✓</td>
  </tr>
  <tr>
    <td rowspan="6">Save Data Editors</td>
    <td>Player Voice</td>
    <td colspan="2">Set Main Voice / Use Voiceless</td>
    <td>✓</td>
  </tr>
  <tr>
    <td>Level Progression</td>
    <td colspan="2">Edit Level Completion</td>
    <td>✓</td>
  </tr>
  <tr>
    <td rowspan="2">Street Merchant</td>
    <td colspan="2">Restock Street Merchant stall</td>
    <td>X</td>
  </tr>
  <tr>
    <td colspan="2">Set / Reset Street Merchant materials</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="3">Set Hero Point count</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="3">Set Coliseum Win count</td>
    <td>✓</td>
  </tr>
  <tr>
    <td rowspan="6">BGM &amp; SFX</td>
    <td rowspan="2">Volume</td>
    <td colspan="2">Master volume</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">BGM volume</td>
    <td>✓</td>
  </tr>
  <tr>
    <td rowspan="2">Sound Effects</td>
    <td colspan="2">Disable Timeless Tunic voice filter</td>
    <td>X</td>
  </tr>
  <tr>
    <td colspan="2">Force 8-bit sword SFX</td>
    <td>X</td>
  </tr>
  <tr>
    <td>Lobby Ball</td>
    <td colspan="2">Choose Lobby Ball song</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="3">Force normal or 8-bit BGM</td>
    <td>X</td>
  </tr>
  <tr>
    <td rowspan="12">Miscellaneous</td>
    <td colspan="3">Button Spammer</td>
    <td>✓</td>
  </tr>
  <tr>
    <td rowspan="3">Screenshot</td>
    <td colspan="2">Toggle camera on X button</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Disable camera shutter</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="2">Use photo viewer touchscreen toggle</td>
    <td>✓</td>
  </tr>
  <tr>
    <td rowspan="7">Speedrun Timer</td>
    <td colspan="2">Enable + Split display options</td>
    <td>✓</td>
  </tr>
  <tr>
    <td rowspan="6">Speedrun Timer Options</td>
    <td>Cutscenes</td>
    <td>✓</td>
  </tr>
  <tr>
    <td>Loading screens</td>
    <td>✓</td>
  </tr>
  <tr>
    <td>Treasure room</td>
    <td>✓</td>
  </tr>
  <tr>
    <td>Pause menu</td>
    <td>✓</td>
  </tr>
  <tr>
    <td>Restart at new level</td>
    <td>✓</td>
  </tr>
  <tr>
    <td>Auto-split at new area</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="3">Force instant text boxes</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="5">Freecam</td>
    <td>✓</td>
  </tr>
  <tr>
    <td>Game Modes</td>
    <td colspan="4">Turbo Mode</td>
    <td>✓</td>
  </tr>
  <tr>
    <td rowspan="2">QOL Patch</td>
    <td colspan="4">Disable 5-degree Rotation Offset</td>
    <td>✓</td>
  </tr>
  <tr>
    <td colspan="4">Disable Doppel Costume Resets Between Stages</td>
    <td>X</td>
  </tr>
</tbody></table>
<p align="center">
<img src="https://github.com/user-attachments/assets/dc8d78bd-e47a-4eda-a270-474320a2df9b">
</p>

This page covers all options found under Tricord Settings, some of which are directly from the CTRPF blank template, or are modified. Remaining options here are added with Tricord. These settings improve quality of life for the plugin itself, or improve your experience with Tri Force Heroes. **All settings changes made here persist between reboots.**

***

# Change Tricord menu hotkeys

This allows you to edit the button(s) used to open and close the Tricord plugin menu. By default, this hotkey is <kbd>Select</kbd>.

***

# Startup Options

## Automatically re-enable currently active cheats

If this setting is enabled, upon closing the game, any cheats left on will be saved to the settings. These cheats will be re-enabled the next time the plugin launches. This can be useful if there are certain codes you would like to have turned on whenever you play the game.

Notes:
- This only applies to menu entries that do not require user input to activate. i.e. Checkbox entries, and gearbox entries that don't take any input.
  - For instance, `Change Player Costume` can't be affected by this.
  - Remember that a few menu entries that require user input have their own persistent settings, such as the Status Message name color editor. These settings are separate from this entry, so you don't need to enable this entry to keep those configurations.
- This does not apply to Action Replay cheat codes. It only applies to the plugin's code collection.

## Automatically enable Favorites

This setting works very similarly to the one directly above, except that it considers your Favorites list instead of the cheats you left on when you last closed the game. The same limitations apply; it only applies to menu entries that don't take user input, and doesn't work on AR cheats.

***

# Screenshot Options

This menu contains configurations for the plugin's built-in screenshot tool. It allows you to take full-resolution screenshots of the top and bottom screen in bitmap format, storing the files on your SD card.

These "screenshots" are not to be confused with the similarly named [Screenshot](https://github.com/IcefirePhoenix/Tricord_3DS_Plugin/wiki/Miscellaneous#screenshots---photo-bros-camera) folder from the Miscellaneous code folder. Those codes are related to the in-game Photo Bro's Camera which was meant for Miiverse.

`Enable screenshot tool` will activate the tool, making it wait for you to press the hotkey(s). You cannot capture screenshots while the plugin menu itself is still open; close the plugin menu and take screenshots while playing the game.

`Change captured screens` lets you configure whether you want just the top screen, just the bottom screen, or both screens, to be captured. Note that even if you capture both screens at the same time when taking a screenshot, there will still be two .bmp files generated, one for the top screen and one for the bottom screen.

`Change hotkeys` lets you adjust the button combination used to take a screenshot. By default, it's <kbd>Start</kbd>. Recommended alternatives include:
- The <kbd>X</kbd> button, with the Photo Bro's Camera disabled using [Toggle camera on X button](https://github.com/IcefirePhoenix/Tricord_3DS_Plugin/wiki/Miscellaneous#screenshots---photo-bros-camera)
- <kbd>L</kbd>+<kbd>R</kbd>

Be sure to check and ensure you don't have hotkey conflicts with other enabled entries.

`Set timer` lets you set a duration of time over which to continually take screenshots after pressing the hotkeys. This may be useful to help you get a specific frame of an action or situation caught in a screenshot if it happens very fast. Note that it may slow down your game. The game runs at 60 fps, so that's 60 screenshots per second. Be careful not to set the setting too high if you don't want to wait for all those screenshots to finish getting captured.

`Edit filename` lets you change the prefix of the filename of the .bmp screenshot files that get generated. By default, this is simply "Screenshot". The full filename format is `[Filename] - XXX`. The number XXX starts at 000 and increases by 1 to count your screenshots upward. So, for example, your first screenshot will be `Screenshot - 000.bmp`, your second will be `Screenshot - 001.bmp`, and so on.

`Edit directory` lets you change the output location on your SD card. By default, it's `[root]/Tricord/Screenshots/[Region]/`. Note that on emulators, this would be `[Emulator folder]/sdmc/Tricord/Screenshots/[Region]/`.

***

# Action Replay Backups

Some users may experience their AR cheat file being lost in the event of a crash. This risk is particularly high if the console crashes while the cheat file is being saved. For this reason, it is highly recommended to wait for the file to be saved before unpausing the game / taking any risky actions immediately after closing the plugin menu. Look for the ![pink feather](https://github.com/user-attachments/assets/714d1ea5-31cd-4f5b-93ba-c2e4fcd197be) icon, located in the upper right corner of the top screen after closing the plugin menu. This indicates that the plugin is working in the background to save plugin/cheat data and activate cheats. Once it disappears, all saving succeeded.

Tricord automatically creates a new backup of your AR cheat file on each fresh boot of the game, overwriting the existing autosave. This backup can be found under `[root]/Tricord/AR_Backups/auto/[Region]/` on the SD card. However, if Tricord detects an empty cheat file, it will not create a backup of it, and instead will alert you that it detected a blank cheat file. It will prompt you to restore from a backup.

In this menu, you can find the options to manually create a new backup of your AR cheat file, which will be stored under `[root]/Tricord/AR_Backups/manual/[Region]/`, or to restore a backup.

Remember, on emulator, the root of the emulated SD card is the `sdmc` folder.

***

# Enable QoL patches

This entry bundles all TFH-specific quality of life patches. This entry is enabled by default upon installing Tricord for the first time, but it can be manually disabled.

> [!CAUTION]
> This entry is enabled by default for a reason. It ensures online compatibility with other Tricord users. Disabling this entry can and will cause online compatibility problems.

Currently, this entry includes the following patches:

## Disable 5-degree Rotation Offset

The game normally offsets all movement input by 5 degrees counter-clockwise. This is especially noticeable on emulator when using the keyboard to control Link's movement. This patch will disable this offset, allowing your inputs to perfectly match the direction Link moves.

## Disable Doppel Costume Resets Between Stages

The game normally resets the two Doppels' costumes to the Hero's Tunic at every loading zone while in the Drablands. This patch will disable this forced reset. This has no impact on casual gameplay, offline or online. However, the benefit is that you can freely edit the Doppels' costumes using `Costumes/Change Player Costume` without them changing back to the Hero's Tunic at the next loading zone in the Drablands. Note that the costumes will still reset upon loading into the single player lobby, unless you also enable `Costumes/Prevent Doppel Costume resets`. For more information, see the [Costumes](https://github.com/IcefirePhoenix/Tricord_3DS_Plugin/wiki/Costumes#change-player-costume) page.

\
In addition to the above two patches, a third patch is planned. For now, it has been put on hold due to the regression of the Pretendo TFH servers. After a certain maintenance period in February 2025, the TFH servers became completely unstable and offline for months. The Pretendo Team was able to fix it, but unintentionally reintroduced region lock on the matchmaking servers. Once the Pretendo Team resolves this issue again, we will be able to continue development on this patch. The details of this planned patch are as follows:

## Pretendo Online Region-Free Patch

While the Pretendo servers (will again, in the future) allow region-free matchmaking, there are known desync issues on levels where you encounter a cutscene with Lady Maud. These desyncs are caused by mismatched dialogue timings between different regions/languages. This patch syncs the timings back up, preventing disconnections.

Credit goes to Dimitri (dimitripilot3) for creating the [original .msbt patch files](https://gamebanana.com/wips/87180) this code is based on.

***

# Disable HID Memory Allocation

If you want to run other background software, such as wumiibo, which also uses a HID handle, you may run into crashing issues. This occurs when too many UIs are trying to load on the bottom screen, causing an "Out of resource" exception. The full error screen will look similar to this:

![Photo of HID ErrDisp on 3DS console](https://github.com/user-attachments/assets/b86b935a-3f44-4a43-906d-4811277011cb)

```
An error occurred (ErrDisp)

Error type:       generic

Process ID:       16
Process name:     hid
Process title ID: 0004013000001d02

Address:          0x00108af0
Error code:       0xd8601837

Press any button to reboot.
```

This ErrDisp error message typically appears on the bottom screen when the following happens:
* Talking to Sir Combsly and asking to change your name
* Receiving a network disconnection message
* Trying to add a new friend's friend code in the Friend List app while the game is suspended

In essence, anything that opens a keyboard on the touchscreen or pops up a system message, can cause this crash.

However, these crashes may be prevented by toggling `Disable HID Memory Allocation` on. When you do toggle it on, you must restart your console for the changes to take effect. It makes the plugin use the game HID memory allocation instead, preventing the overlap that causes the crash.

Do note that this toggle may have its own limitations. It has not been extensively tested. An alternate solution would be to disable or uninstall wumiibo, or whatever other process that is using the HID handle.

***

# Disable on-screen notification messages

Enabling this will hide all notification messages that appear on the top screen when using certain entries' hotkeys. This includes but is not limited to:
- Freecam
- Photo viewer toggle
- Position save/load

Removing these distractions can be handy if you're already familiar with the entry and don't need constant reminders that the buttons you're pressing are being registered. Additionally, it is known that displaying these messages on emulators will reduce the resolution temporarily.

If you find yourself struggling to use these entries with the notifications disabled, you can easily turn them back on here.

***

# Shutdown Tricord

This option will immediately shutdown the plugin. No more cheats will run, and you won't be able to open the plugin menu again until you relaunch the game.
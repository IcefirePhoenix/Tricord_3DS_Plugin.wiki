<p align="center">
<img src="https://github.com/user-attachments/assets/dc8d78bd-e47a-4eda-a270-474320a2df9b">
</p>

This page covers all options found under Tricord Settings, some of which are directly from the CTRPF blank template, or are modified. Remaining options here are added with Tricord. These settings improve quality of life for the plugin itself, or improve your experience with Tri Force Heroes. **All changes made here persist between reboots.**

***

# Change Tricord menu hotkeys

This allows you to edit the button(s) used to open and close the Tricord plugin menu. By default, this hotkey is <kbd>Select</kbd>.

***

# Set backlight (Experimental)

An experimental tool to adjust your 3DS console's backlight. As the name suggests, it is an experimental feature. This feature is directly from CTRPF, unmodified.

***

# Enable QoL patches

This entry bundles all TFH-specific quality of life patches. This entry is enabled by default upon installing Tricord for the first time, but it can be manually disabled.

> [!CAUTION]
> This entry is enabled by default for a reason. It ensures online compatibility with other Tricord users. Disabling this entry can and will cause online compatibility problems.

Currently, this entry includes the following patches:

## Pretendo Online Region-Free Patch

While the Pretendo servers already allow region-free matchmaking, there are known desync issues on levels where you encounter a cutscene with Lady Maud. These desyncs are caused by mismatched dialogue timings between different regions/languages. This patch syncs the timings back up, preventing disconnections.

Credit goes to Dimitri (dimitripilot3) for creating the [original .msbt patch files](https://gamebanana.com/wips/87180) this code is based on.

## Disable 5-degree Rotation Offset

The game normally offsets all movement input by 5 degrees counter-clockwise. This is especially noticeable on Citra when using the keyboard to control Link's movement. This patch will disable this offset, allowing your inputs to perfectly match the direction Link moves.

[gif]

## Disable Doppel Costume Resets Between Stages

The game normally resets the two Doppels' costumes to the Hero's Tunic at every loading zone while in the Drablands. This patch will disable this forced reset. This has no impact on casual gameplay, offline or online. However, the benefit is that you can freely edit the Doppels' costumes using `Costumes/Change Player Costume` without them changing back to the Hero's Tunic at the next loading zone in the Drablands. Note that the costumes will still reset upon loading into the single player lobby, unless you also enable `Costumes/Prevent Doppel Costume resets`. For more information, see the [Costumes](https://github.com/IcefirePhoenix/Tricord_3DS_Plugin/wiki/Costumes#change-player-costume) page.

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

Removing these distractions can be handy if you're already familiar with the entry and don't need constant reminders that the buttons you're pressing are being registered. Additionally, it is known that displaying these messages on Citra will reduce the resolution temporarily.

If you find yourself struggling to use these entries with the notifications disabled, you can easily turn them back on here.

[gif]

***

# Automatically re-enable currently active cheats on launch

If this setting is enabled, upon closing the game, any cheats left on will be saved to the settings. These cheats will be re-enabled the next time the plugin launches. This can be useful if there are certain codes you would like to have turned on whenever you play the game.

Two notes:
- This only applies to **checkbox** entries. Gearbox entries are unaffected by this.
- This does not apply to Action Replay cheat codes. It only applies to the plugin's code collection.

***

# Action Replay Cheat File Backup System

Some users may experience their AR cheat file being lost in the event of a crash. This risk is particularly high if the console crashes while the cheat file is being saved. For this reason, it is highly recommended to wait for the file to be saved before unpausing the game / taking any risky actions immediately after closing the plugin menu. Look for the ![blue floppy disk](https://github.com/user-attachments/assets/f597cb0d-afa6-4e4a-88ca-503c22682ca1) icon, located in the upper left corner of the top screen after closing the plugin menu. This indicates that the plugin is working in the background to save plugin/cheat data and activate cheats. Once it disappears, all saving succeeded.

Tricord automatically creates a new backup of your AR cheat file on each fresh boot of the game, overwriting the existing autosave. This backup can be found under `cheats/TricordBackup/auto/` on the SD card. However, if Tricord detects an empty cheat file, it will not create a backup of it, and instead will alert you that it detected a blank cheat file. It will prompt you to restore from a backup.

[gif]

In Tricord Settings, you can find the options to manually create a new backup of your AR cheat file, which will be stored under `cheats/TricordBackup/manual/`, or to restore a backup.

[gif]
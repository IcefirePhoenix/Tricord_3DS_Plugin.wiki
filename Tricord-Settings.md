<p align="center">
<img src="https://github.com/user-attachments/assets/dc8d78bd-e47a-4eda-a270-474320a2df9b">
</p>

This page covers some settings added to Tricord that are not present in the CTRPF blank template. These settings improve quality of life for the plugin itself, and in the future, may also include other settings that improve your experience with Tri Force Heroes.

***

# Action Replay Cheat File Backup System

Some users may experience their AR cheat file being lost in the event of a crash. This risk is particularly high if the console crashes while the cheat file is being saved. For this reason, it is highly recommended to wait for the file to be saved before unpausing the game / taking any risky actions immediately after closing the plugin menu. Look for the ![blue floppy disk](https://github.com/user-attachments/assets/f597cb0d-afa6-4e4a-88ca-503c22682ca1) icon, located in the upper left corner of the top screen after closing the plugin menu. This indicates that the plugin is working in the background to save plugin/cheat data and activate cheats. Once it disappears, all saving succeeded.

Tricord automatically creates a new backup of your AR cheat file on each fresh boot of the game, overwriting the existing autosave. This backup can be found under `cheats/TricordBackup/auto/` on the SD card. However, if Tricord detects an empty cheat file, it will not create a backup of it, and instead will alert you that it detected a blank cheat file. It will prompt you to restore from a backup.

In Tricord, under Tools > Settings, you can find the options to manually create a new backup of your AR cheat file, which will be stored under `cheats/TricordBackup/manual/`, or to restore a backup.

**Demonstration:**

[video/gif]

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

Do note that this toggle may have its own limitations. It has not been extensively tested.
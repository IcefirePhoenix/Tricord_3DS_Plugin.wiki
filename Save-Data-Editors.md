<p align="center">
<img src="https://github.com/user-attachments/assets/9424a867-7798-4f17-af86-7bacb5cccadd"/>
</p>

The Save Data Editors folder contains codes that will edit values found in your save file.

> [!IMPORTANT]
> After activating any codes in this folder, you must **save your game normally** (by using the save statue in the center of town, or having the game auto-save at the end of a level), in order for the changes made to be permanent. These codes only manipulate save data found in the save file loaded in RAM; only an in-game save sequence will write the contents back to the save file on the cartridge / SD card.

***

# Player Voice

In Tri Force Heroes, upon creating a new save file, you will be randomly generated one of four voices:
* A Link Between Worlds (Mitsuki Saiga)
* Wind Waker (Sachi Matsumoto)
* Ocarina of Time (Fujiko Takimoto)
* Spirit Tracks (Yūki Kodaira)

However, there is no normal way to ever change this yourself without completely resetting your save file and rolling the dice again. But with this code, you can change your voice assigned to your save file at will! This will produce changes audible to anyone connecting online with you, as well.

Use `Set Main Voice` to switch between the four voice actors.

`Use Voiceless` will set your voice value to `4`, which is one index beyond the Spirit Tracks voice. These values are not recognized by the game, and will result in no voice SFX being produced. Use this if you'd rather be a true silent protagonist.

Because Voiceless uses a voice ID in the same save file address as the others, it will overwrite your main voice choice. So if you want to swap to Voiceless, you need to reselect your main voice again afterwards to undo it.

<table><tr><td>Can be used in single player OR multiplayer. This entry is observable across all connected clients.</td></tr></table>

***

# Level Progression

<p align="center">
<img width="1570" alt="LevelComp" src="https://github.com/user-attachments/assets/82ae98aa-1ad1-4c07-8446-44146c6c4d56" />
</p>

`Edit Level Completion` does exactly what it says. It includes every level and every challenge. You can edit both single player and multiplayer completion.

To use this entry, you first select one of the eight worlds. Next, select your game mode: Single player, multiplayer, or both at once. Then, on the bottom screen, you will be able to check ![ClearMarkBright](https://github.com/user-attachments/assets/8a3485fb-a2b4-4ef7-86b0-41c77bddfd5a) or uncheck ![ClearMark](https://github.com/user-attachments/assets/a4d1f0f3-354f-41c3-b947-04ffd8fef005) Triforces corresponding to the levels and associated challenges. This interface is designed to match the level completion boards found in the multiplayer or single player lobby.

`Unlock all DoT zones` is straightforward as well. This entry activates all eight Triforce gates found in the Den of Trials Warp Room, allowing you to access Forest Zone all the way to Baneful Zone without previously clearing prerequisite zones. 

If DoT is not accessible in the Level Select Menu, this entry will not unlock it. You must first complete nine different levels/challenges and talk to Great Tripini in Hytopia. (Though of course, Tricord lets you warp directly to any DoT area without doing any of this!)

<table><tr><td>Can be used in single player OR multiplayer. This entry is observable across all connected clients.</td></tr></table>

***

# Street Merchant

<p align="center">
<img width="1802" alt="Merchant" src="https://github.com/user-attachments/assets/13073038-2393-4532-93ca-05aed71a4345" />
</p>

These codes will affect the Street Merchant's stall. Entries related to the Street Merchant's stock are found under the Current Inventory subfolder. You can `Restock Street Merchant stall` to generate a new set of materials, as if a day had passed. You can also individually set each of the 5 material slots. Note that slot 1 and slot 5 are only available if SpotPass is enabled, or if `Enable SpotPass-exclusive material slots` is active. Requires a loading zone to load the new materials in. You can use `Reset Street Merchant materials` to clear the customizations made to each slot.

If `Enable SpotPass-exclusive material slots` is disabled, Tricord will attempt to reset the number of available slots back to three. However, this **will** be overrided by your current SpotPass settings; if SpotPass is already on, five slots will remain as per usual.

By speaking directly with the Merchant, you can gain extra rupees by selling materials you own. By enabling `Force Merchant to buy at double price`, you can double the amount you normally earn. Usually, the Merchant only becomes this generous after he sees either a "blue bird" or a "black ghost", which is actually just an RNG-based event that has a 20% chance of occurring each day. Disabling this entry restores RNG-based behavior, though the stall needs to be reset to observe changes. This can be done via the reset entry above OR by letting the system clock advance to the next day.

<table><tr><td>Can only be used in single player.</td></tr></table>

***

# Daily Riches

These entries affect the Daily Riches minigame, where you open one treasure chest daily for a chance to win a material. `Allow all treasure chests to be opened` disables the daily restriction, allowing you to open as many chests as you like without waiting. The area also does not need to be reloaded in-between openings.

`Place prize in leftmost treasure chest` is straightforward. All three remaining chests will contain Freebies.

`Edit prize item` lets you set a certain material as the prize, including story materials and Friendly Tokens. The prize description on the bottom screen will also be updated. If you use this entry, be sure to reload the area for changes to take effect. 

If normal RNG-based behavior is restored, the current prize round must be completed (you must win!) before the game can assign a new prize. 

<table><tr><td>Can only be used in single player.</td></tr></table>

***

# Set Hero Point Count

Hero Points are normally earned by completing levels in multiplayer that you did not vote for (including by selecting "I can't decide!"). Your Hero Point count influences a few things:
- Whether your Bear Minimum costume is upgraded or not (Requires 30+)
- Rewards from the Street Merchant
- Mr. Tudor's dialogue
- Dialogue interaction with the forgotten Doppel in Hytopia
- The number of cicada shells in the tree in the southeast corner of Hytopia (directly matches your number of Hero Points)

This is a simple code that edits the number of Hero Points you have. You can select a value from 0 to 999. (The counter keeps going beyond 999, but during dialogue it will only ever display a maximum of 999.) Can be safely used before going online.

<table><tr><td>Can be used in single player OR multiplayer. This entry is observable across all connected clients.</td></tr></table>

***

# Set Coliseum Win Count

Your number of Coliseum Wins is tracked and can be checked by talking to the NPC in the middle of the Coliseum hallway in the castle. Your win count has no influence on any gameplay, but it can be edited here anyway. Like the Hero Point count, you can select a value from 0 to 999.

<table><tr><td>Can only be used in single player.</td></tr></table>
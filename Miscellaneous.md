<p align="center">
<img src="https://github.com/user-attachments/assets/e4f802c1-ec20-481e-b6b1-aa6c7734e612"/>
</p>

The Miscellaneous folder holds a small collection of codes that don't quite fit into any other major folder.

***

# Button Spammer

<img width="400" align="right" alt="Spam" src="https://github.com/user-attachments/assets/ac8b3c3a-026d-4918-9e21-298f6201abde" />

This entry allows you to configure a button spammer with customizable keys to spam and spamming speed.

<table><tr><td>Can only be used in single player.</td></tr></table>

Use `Enable button spam` to activate the button spammer. Hold down the desired button(s), and your input will be manipulated such that it spams the button(s) instead.

`Set custom timer interval` will adjust the speed at which a button is spammed. The button will be pressed every X ms. This means that larger values slow down the rate (by increasing the amount of time between subsequent presses). Your options are 10 ms (fastest), 50 ms, 100 ms, and 150 ms (slowest).

`Set button spammer keys` will allow you to choose which buttons on your controller you want to be spammable, and which will remain unaffected by the button spammer code.

# Screenshots - Photo Bro's Camera

This refers to the 'camera' you can use to take photos in the Drablands by pressing <kbd>X</kbd>. Normally, these photos are saved to an album holding up to 100 photos, and were used for Miiverse functionality in the Miiverse Gallery building found in Hytopia.

These menu entries can manipulate some things about this camera.

<table><tr><td>Can be used in single player OR multiplayer. This entry is only observable client-side.</td></tr></table>

`Toggle camera on X button` toggles your ability to use the camera by pressing <kbd>X</kbd>. Can be useful if you don't like accidentally taking photos. Or, perhaps you are developing a button-triggered cheat code and want it to be usable with the <kbd>X</kbd> button, similarly to [Moon Jump](https://github.com/IcefirePhoenix/Tricord_3DS_Plugin/wiki/Gameplay#moon-jump--flight).

\
`Disable camera shutter` will prevent the shutter from briefly covering the screen as it usually does when the <kbd>X</kbd> button is pressed to take a photo (assuming taking photos is not disabled with the code above). Can be handy if you do like taking photos, but don't like the shutter getting in the way.


https://github.com/user-attachments/assets/8fa6b5b8-9d61-4461-b47d-1259ac99acff


\
`Use photo viewer touchscreen toggle` allows you to display the currently stored photo on the top screen at will. You must press <kbd>X</kbd> at least once to take a photo before you can display it. Use the ![camera](https://github.com/user-attachments/assets/df839b54-7b87-48d8-b7a1-7a9d220c72a6) icon on the touch screen to toggle viewing your photo. While viewing your photo, you won't be able to move, though the game will not be paused. Be sure to use it in a safe place.

***

# Speedrun Timer

This entry will spawn a timer that will count upwards to record elapsed time. This timer will appear onscreen at all times, except when the plugin menu is open, or while the plugin is saving immediately after closing.

<table><tr><td>Can be used in single player OR multiplayer. This entry is only observable client-side.</td></tr></table>

> [!IMPORTANT]
> This code is *not* affiliated with nor approved by the moderators at speedrun.com as an official means of recording the duration of a speedrun. It is designed only as an aid, making it easier to measure your personal best times without the use of an external stopwatch.

> [!NOTE]
> Usage of other menu entries that display notifications on the top screen will cause the speedrun timer's display to flicker or disappear while the notification messages are visible. If this is an annoyance, consider disabling the notifications via the associated [Tricord Settings option](https://github.com/IcefirePhoenix/Tricord_3DS_Plugin/wiki/Tricord-Settings#disable-on-screen-notification-messages).

Use `Enable On-screen Speedrun Timer` to start displaying the speedrun timer. The timer will always start from 0 when this entry is freshly activated.

While active, you can manually reset the timer by pressing <kbd>L</kbd>+<kbd>R</kbd>.

You can display a split right above the timer by pressing <kbd>X</kbd>. Creating a split will take a snapshot of the elapsed time at the moment the hotkey was pressed and display that time for 5 seconds. Up to 4 of the most recent splits can display above the running timer. If 5 seconds is too long or too short, you can adjust that time with `Set splits display duration`. Or, if you want splits to stay visible forever, you can select `Always show splits on-screen`.

This entry does *not* disable the <kbd>X</kbd> button camera, in case you want to take screenshots with the Photo Bro's camera during a speedrun. Feel free to change the hotkeys to your liking, and/or manually disable the <kbd>X</kbd> button camera.

The timer comes with some configurable settings that determine when the timer can perform automatic functions:
- **Pause timer during cutscenes** - Cutscenes that pan the camera around the stage to show points of interest or spawning enemies, the cutscene for picking up items, solving puzzles, boss intros/outros, The Lady's dialogue cutscenes, etc. will all pause the timer until the cutscene is over.
- **Pause timer during loading screens** - Loading screens will pause the timer. The timer will resume once you have control of your player again.
- **End timer upon entering treasure room** - The timer will stay paused after entering a treasure room. Can be useful if you only consider the first four stages of a level for timing purposes, and want to see your time at the end of a level more easily.
- **Pause timer while game is paused** - Pauses the timer whenever you are in the in-game Pause Menu. Note that if your hotkey to open the plugin menu is <kbd>Select</kbd> or <kbd>Start</kbd>, the timer will not pause upon pressing the hotkey that opens the plugin if the game is currently unpaused. Therefore, you will want to pause the game first and *then* open the plugin menu if you want the timer to be paused while you navigate the plugin menu.
- **Restart timer upon entering a new level** - The timer will reset to a time of 0 the moment a loading screen begins to take you to a level that is different from the level you were in previously. Useful for timing on a per-level basis.
- **Auto-split upon entering a new area** - Every loading screen for a new area triggers an automatic split to be generated and display on-screen.

Whenever the timer is paused, it will continue to display onscreen with the frozen time value. It will continue from where it left off when it resumes.

***

# Force Instant Text Boxes

This entry will adjust the speed at which text displays in dialogue boxes. It increases the speed as high as possible without inducing graphical glitches. This speed is high enough to make dialogue appear to be instant. This makes navigating through NPC dialogue a breeze.

<table><tr><td>Can be used in single player OR multiplayer. This entry is only observable client-side.</td></tr></table>
<p align="center">
<img src="https://github.com/user-attachments/assets/9745e549-d403-461a-9f23-512d650e8788"/>
</p>

The Player folder is where you will find toggles of various kinds, enabling or disabling common player properties used by the game. It also contains a few other codes that revolve around the player Links.

***

# Player Status Toggles

These codes focus on toggling player properties on and off. Each toggle allows you to select which of the three players you want to enable the property for.

<table><tr><td>Can be used in single player OR multiplayer if all players apply the same selection(s). This entry is observable across all connected clients.</td></tr></table>

The following properties are available to toggle:
- **Collision** - The player's collision with terrain. Disabling terrain collision allows the player to walk through walls and other terrain. This effect is experimental; it may be problematic to use.
- **Animation storage** - Whether the player has the "jumping out of water" animation stored or not. Effectively allows you to activate the Water Storage glitch at will.
- **Player spawn** - Whether the player is spawned into the stage or not. An unspawned player cannot be seen, controlled, nor interacted with. Note: Some strange behaviour may occur when despawning players that are part of a totem.
- **Jinxed model** - The player's dark model used when cursed by a dark enemy from the Den of Trials, or hit by Arrghus' ink attack. The sword and items can still be used, but the energy gauge will not refill on its own.
- **Player visibility** - Whether the player is visible or invisible. Invisible players can still be controlled and interacted with as normal.
- **Player invincibility** - Whether the player can take damage from touching / being attacked by enemies. Allows players to pass straight through enemies unharmed.
- **PvP damage** - Normally active in the Coliseum. Determines whether players can harm other players. Note: Some strange behaviour may occur while trying to use items on another player while this effect is toggled.

***

# Bypass Doppel Master Dialogue Cutscene

<img width="400" align="right" alt="BypassDoppelCutscene" src="https://github.com/user-attachments/assets/1d48b7a0-e1ac-4c1d-9a47-61dca8f86b26" />

Normally, whenever you want to play in single player, you have to sit and wait through a dialogue cutscene where the Doppel Master activates the Doppels. It's tedious and unnecessary, given that there are no options to configure by talking to the NPC, unlike in multiplayer where you can choose between Local and Online, between Friends and Unknown Heroes, etc. Therefore, it is beneficial to skip talking to the Doppel Master completely. This code does this for you.

<table><tr><td>Can only be used in single player.</td></tr></table>

By activating this entry outside of the single player lobby, you can then enter the single player lobby to find that the Doppels have already been activated and are sitting on the Triforce portal waiting for you. All you have to do is step onto the portal yourself when you're ready to set off into the Drablands.

***

# Enable Position Save/Load Touchscreen Toggle

This menu entry allows you to save and load the XYZ coordinate position of your player using small buttons added to the touchscreen. First, you must save a position using the ![location marker](https://github.com/user-attachments/assets/d8048ac5-1f38-4cfc-bd9b-af7880119493) icon. It stores the coordinates of the currently controlled player. You will know if it succeeded, as the plugin will display a success message on the top screen confirming when a position has been saved. Then, at any time, you can update the saved position with ![the location marker](https://github.com/user-attachments/assets/d8048ac5-1f38-4cfc-bd9b-af7880119493), or, you can load the saved position with the ![refresh](https://github.com/user-attachments/assets/c4d69303-3bfd-4c02-bd21-ef60155735c1) icon. Loading the saved position will instantly teleport the currently controlled player to the saved coordinates for that player, along with displaying a confirmation message on the top screen.

Note that the functionality is *not* shared among all three players. Each player Link will have his own saved coordinates.

Also note that a player that is currently being carried by another player cannot be teleported. A player on the bottom of a totem can, however, and will take the player(s) he is carrying with him.

<table><tr><td>Can only be used in single player.</td></tr></table>

***

# Bring Doppels to Your Position

<img width="400" align="right" alt="DoppelSummon" src="https://github.com/user-attachments/assets/08decae8-62f5-46a9-9ff7-8d1e825070e4" />

This menu entry activates a button combination you can use to instantly teleport whichever two players are currently not controlled, to the one you are currently controlling. This can be useful if you wish to freely explore a stage, without having to drag the Doppels with you everywhere you go just to be able to solve puzzles requiring them.

<table><tr><td>Can only be used in single player.</td></tr></table>

The button combination is <kbd>X</kbd> + <kbd>D-pad Down</kbd>.

<br clear="all" />

***

# Set Custom Player Model Size

<p align="center">
<img width="901" alt="CustomSize" src="https://github.com/user-attachments/assets/ee49c59d-bd18-4e8c-89dc-2bdcced2da0e" />
</p>

This code allows you to adjust the model size of the player Links. It adjusts the size for all three at once. Ever wanted to know what it's like to be a giant? Or how about a Minish? Now you can fulfill that dream!

<table><tr><td>Can be used in single player OR multiplayer if all players apply the same value. This entry is observable across all connected clients.</td></tr></table>

> [!WARNING]
> It is quite possible that changing player sizes will prevent you from being able to solve certain puzzles requiring the Links to be at certain heights. You may end up softlocking yourself. If this happens online: Break totem formation, have every player stand still and reset their model size quickly. Ensure the reset is finished on each player's client before anyone moves/acts again, to minimize the risk of a desync.
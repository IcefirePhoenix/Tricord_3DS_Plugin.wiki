<p align="center">
<img src="https://github.com/user-attachments/assets/fa4de0e4-63f8-40f3-9df5-4acc114d62f6"/>
</p>

This folder contains codes pertaining to the game's items: The Bow, Bombs, Water Rod, Boomerang, Fire Gloves, Gust Jar, Gripshot and Hammer.

***

# Player Items

## Current Items

There are three menu entries related to your current items. These codes are designed to be used while exploring / testing in single player.
Online compatibility would require all three players to add/remove the same items for each player on their end, ensuring all edits are synced before pressing <kbd>Y</kbd> again. This would also have to be done fast enough before the network connection is lost from having the plugin menu open for too long.

`Set current item` allows you to manually override the current item (or lack of item) one of your player Links has. If using in multiplayer matches, all players must refrain from using/equipping items until the entry has been successfully activated by all players.

<table><tr><td>Can be used in single player OR multiplayer if all players apply the same selection(s). This entry is observable across all connected clients.</td></tr></table>

> [!WARNING]
> In Stage 1 of any Drablands level, the Triforce Gateway to the next stage only activates once all item pedestals disappear. This requires a player to pick up each item while empty-handed. If you have an item before interacting with a pedestal, it places your current item on the pedestal while you take the new one. This can result in a softlock, if you are unable to make all item pedestals despawn. This can be resolved by removing your items with the very next code.

\
`Remove current items` will take away your items, making the Y button do nothing. If using in multiplayer matches, all players must refrain from using/equipping items until the entry has been successfully activated by all players.

<table><tr><td>Can be used in single player OR multiplayer if all players enable this entry. This entry is observable across all connected clients.</td></tr></table>

\
`Freeze current items` will prevent your current items from changing when interacting with an item pedestal or having them removed through warps or cutscenes.

<table><tr><td>Can be used in single player OR multiplayer if all players enable this entry. This entry is observable across all connected clients.</td></tr></table>

***

## Set Strafing Speeds

This code lets you edit the strafing speeds for each individual item. The strafing speed refers to the speed that you walk while prepping the item; i.e. while holding <kbd>Y</kbd>, before releasing to fire the item. Normally, this strafing speed is slower than your usual walking speed. With this entry, you can make this speed as fast or slow as you want!

Only two items do not have strafing speeds: Bombs, and the Boomerang. This leaves the Bow, Fire Gloves, Water Rod, Gust Jar, Gripshot and Hammer with editable strafing speeds.

<table><tr><td>Can be used in single player OR multiplayer if all players apply the same selection(s) and value(s). This entry is observable across all connected clients.</td></tr></table>

***

# Shadow Link Items

<p align="center">
<img width="901"  alt="ShadowItem" src="https://github.com/user-attachments/assets/5bc836c9-3586-4826-a4ef-3fc12dd31251" />
</p>

These codes allow you to set the items wielded by the Shadow Links in the fourth stage of the Baneful Zone. Challenge yourself by going up against Shadow Links with a custom item set selected by you! Or maybe you just want to observe their behaviour with a certain item...

The first entry is `Disable Shadow Link item usage`, which causes Shadow Links to only attack with their sword and never use items. This overrides selections made with the other entries (however, activating other entries will automatically disable this entry). It must be used *before* entering Baneful Zone Stage 4.

`Set Shadow Link item` allows you to customize the items used by each Shadow Link. Among the eight item choices, you can also choose to randomize the items used *each time the Shadow Link attacks with an item.* This entry can only be used after spawning into Baneful Zone Stage 4, in order for the plugin to be able to manipulate the Shadow Links' data after initialization. The stage must be reset before changes are observed.

Lastly, you can `Reset Shadow Link items` to revert custom selections made with `Set Shadow Link item`. The Shadow Links will be generated a new random set of three non-repeating items. Like the above entry, this can only be used after spawning into Baneful Zone Stage 4.

<table><tr><td>Can be used in single player OR multiplayer if all players apply the same selection(s). This entry is observable across all connected clients.</td></tr></table>
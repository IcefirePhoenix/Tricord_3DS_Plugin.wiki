<p align="center">
<img src="https://github.com/user-attachments/assets/2eb08e55-4ce0-4537-a77a-ecff51f4dec1"/>
</p>

The Rendering folder is where you will find everything focused on graphics displayed on the screens. This may include the UI, parts of models, textures, or particle effects.

***

# Overlays

## Top Screen Scrolling Messages

`Edit top screen scrolling text colors` allows you to edit the colors used by the top screen scrolling text messages. This refers to text such as "Totem time!", "[Player] took damage." etc. These messages use colors whenever text refers to one of the three players - Green, Blue and Red by default. You can input a hex color code and it will be applied to the text used for the selected player. Use any online color picker to get the hex code you want. This code can be very useful when you have a custom Link color modpack installed on your game. [TODO: Changes are preserved between reboots.]

<table><tr><td>Can be used in single player OR multiplayer. This entry is only observable client-side.</td></tr></table>

[gif]

\
`Disable top screen scrolling text` allows you to hide the top screen scrolling text messages. It does this by setting their opacity to zero. This can be useful if the messages bother you, or you want to take screenshots without them getting in the way.

<table><tr><td>Can be used in single player OR multiplayer. This entry is only observable client-side.</td></tr></table>

[gif]

## Hide HUD

This code will hide the top screen's UI elements, including your health bar, energy gauge, rupee counter, and player location indicators. It does *not* hide the timer used in timed challenges.

<table><tr><td>Can be used in single player OR multiplayer. This entry is only observable client-side.</td></tr></table>

[gif]

## Display Current Respawn Location

This code will spawn graphics onto the top screen that will indicate the current respawn position of each player. The graphic used is identical to the arrows that appear above a player when loading into a stage or when your totem formation changes, showing the user which Link they are controlling. As such, there is a green arrow for Green Link, blue for Blue Link, and red for Red Link.

<table><tr><td>Can be used in single player OR multiplayer. This entry is only observable client-side.</td></tr></table>

> [!NOTE]
> There are a couple of mechanics to note here. First, while out of a totem, the game constantly updates each player's respawn location so long as they are touching solid ground and not standing near an edge. When you stand along the edge of terrain, or step on platforms/objects that are moving, or otherwise unsafe for respawning on (e.g. ground where wind can blow), you leave your respawn point behind. Second, when one player totems another player, the totemed player will have their respawn point automatically updated to match that of the player carrying them, *even if it is not at that player's feet at the time.* With these two notes in mind, it is possible to manipulate/exploit respawn mechanics to get players to places they are normally not able to reach.

[gif including a simple example of respawn point manipulation]

## Force Visibility of Treasure Chest Contents

This code will give you the Linebeck Uniform's effect of showing the contents of treasure chests, at all times. You can freely select the chest with the material you want at the end of any Drablands level, without having to put on Linebeck's Uniform! However, just like the costume's effect, the one place it does not work is in the Daily Riches minigame.

<table><tr><td>Can be used in single player OR multiplayer. This entry is only observable client-side.</td></tr></table>

[gif]

## Swap Single Player Loading Screen

This entry can swap which loading screen graphic is used in single player, Drablands, no challenge levels. The options are as follows:
* Default (Single player, Drablands, no challenge - Green Link, Blue and Red Doppels)
* Multiplayer (Drablands, no challenge - Green, Blue and Red Links)
* Coliseum (3-player - Green, Blue and Red Coliseum panels)

This code is helpful when testing out mods that change the loading screen Link/Doppel sprites, without having to play in multiplayer.

<table><tr><td>Can only be used in single player.</td></tr></table>

[gif]

***

# Textures

## Swap Link Textures

This entry allows you to edit which texture each player Link uses. There are four states / textures for Link:
1. Hytopia (Blond)
2. Green
3. Blue
4. Red

For each state, you can swap the texture used with that of another state. For instance, you can make Green Link use Blue Link's texture. Or, you can make every Link use Red Link's texture. Be careful, though. Texture alone doesn't determine stage-specific mechanics, such as which Links can harm colored Poes or stand on colored platforms. That is based on your true state.

<table><tr><td>Can be used in single player OR multiplayer. This entry is only observable client-side.</td></tr></table>

[gif]

## Force Visibility of Cheer Outfit Pom Poms

Normally, the Cheer Outfit's pom poms are only visible while inside Madame Couture's. This code makes them visible anywhere. If you love the pom poms, now you can bring them to the Drablands!

<table><tr><td>Can be used in single player OR multiplayer. This entry is only observable client-side.</td></tr></table>

[gif + close screenshot of pom poms]

## Hide Doppel Masks

This entry hides the grey masks worn by Doppels in single player. I always thought they were kind of creepy, anyway... but more importantly, it can be helpful for mimicking the look of multiplayer for screenshot potential. This entry won't stop the Doppels from standing in a Gyroid-like pose when idle, though, so you'll want to control them or put them in a totem.

<table><tr><td>Can only be used in single player.</td></tr></table>

[gif]

***

# Environment & Other

## Disable Fog Effects

This code will disable the rendering of fog in stages. Fog makes distant objects/terrain more faint. It's helpful to disable when trying to get a good, wide view of a stage with the camera zoomed out (especially with [Freecam](https://github.com/IcefirePhoenix/Tricord_3DS_Plugin/wiki/Freecam)).

<table><tr><td>Can be used in single player OR multiplayer. This entry is only observable client-side.</td></tr></table>

[gif]

## Force Visibility of a Costume Aura

This entry can be used to force one of the three existing costume auras to be visible on all players. Only one aura can be enabled at a time. The options are:
* Bear Maximum - Colorful sparkles
* Showstopper - Bright shine
* Fierce Deity Armor - Blue flaming glow

<table><tr><td>Can be used in single player OR multiplayer. This entry is only observable client-side.</td></tr></table>

[gifs + close screenshots of each aura]

## Force Sword Suit Blue Sword Particles

The Sword Suit and Sword Master Suit both change the sword's trails and particles to a blue color, in contrast to the usual white. This code will force all sword particles to render as the blue version. This includes normal sword swipes and spin attacks.

> [!NOTE]
> The game has a different set of particle effects for every unique sword model. However, most differences go unnoticed. The main difference noticeable between all of the different sword models that use white trails, is the shape of the glow around the sword while charging a spin attack. This shape always matches the shape of the sword model. By forcing the Sword Suit's particles, some graphics may not match up / look good on some of these sword models.

<table><tr><td>Can be used in single player OR multiplayer. This entry is only observable client-side.</td></tr></table>

[gifs and screenshots of charge glow]

## Disable Player Light Sources in Dark Stages

In dark stages, such as a few in The Ruins, or any level with the "Adventure in the dark!" challenge active, each player has a small light source illuminating the area immediately around them. And, if you're wearing the Light Armor, this light source is a lot bigger.

This code will disable the light sources so it stays pitch black even directly around your characters. It requires a loading zone to take effect.

<table><tr><td>Can be used in single player OR multiplayer. This entry is only observable client-side.</td></tr></table>

[gif]
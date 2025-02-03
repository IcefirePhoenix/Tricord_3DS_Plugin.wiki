[banner]

The Gameplay folder contains codes for manipulating main game data such as your location, or your health and energy, as well as enabling some minor custom gameplay effects.

***

# Instant Warp

These codes offer you the ability to activate a warp sequence and travel to any location in the game. Hytopia, Drablands, Den of Trials, Coliseum, you name it! This makes getting around super easy. It can be especially helpful when you want to explore a level for research or testing purposes.

These warp codes are incompatible with online.

`Warp to any location` will take you through a lengthy menu where you can select the following:

<details><summary>Hytopia</summary>

  - Hytopia (Main town area)
  - <details><summary>Hytopia Shops</summary>

    - Miiverse Gallery
    - Madame Couture's
    - Daily Riches

    </details>

  - <details><summary>Hytopia Castle</summary>

    - Entrance
    - Single Player Lobby
    - Multiplayer Lobby
    - Throne Room
    - Coliseum Hallway
    - Coliseum Lobby

    </details>

</details>

<details><summary>Coliseum</summary>

  - Woodlands Arena
  - Riverside Arena
  - Volcano Arena
  - Ice Cavern Arena
  - Fortress Arena
  - Dunes Arena
  - Ruins Arena
  - Sky Realm Arena

</details>

<details><summary>Drablands</summary>

- <details><summary>Woodlands</summary>

  - Deku Forest
  - Buzz Blob Cave
  - Moblin Base
  - Forest Temple

  </details>

- <details><summary>Riverside</summary>

  - Secret Fortress
  - Abyss of Agony
  - Cove of Transition
  - Water Temple

  </details>

- <details><summary>Volcano</summary>

  - Blazing Trail
  - Hinox Mine
  - Den of Flames
  - Fire Temple

  </details>

- <details><summary>Ice Cavern</summary>

  - Frozen Plateau
  - Snowball Ravine
  - Silver Shrine
  - Ice Temple

  </details>

- <details><summary>Fortress</summary>

  - Sealed Gateway
  - Bomb Storage
  - Training Ground
  - The Lady's Lair

  </details>

- <details><summary>The Dunes</summary>

  - Infinity Dunes
  - Stone Corridors
  - Gibdo Mausoleum
  - Desert Temple

  </details>

- <details><summary>The Ruins</summary>

  - Illusory Mansion
  - Palace Noir
  - Lone Labyrinth
  - Grim Temple

  </details>

- <details><summary>Sky Realm</summary>

  - Floating Garden
  - Deception Castle
  - Dragon Citadel
  - Sky Temple

  </details>

For each level, you can further select the desired stage.

- <details><summary>Stages</summary>

  - Stage 1
  - Stage 2
  - Stage 3
  - Stage 4
  - Treasure Room

  </details>

For each stage, you can further select the desired challenge.

- <details><summary>Challenges</summary>

  - No challenge
  - Challenge 1
  - Challenge 2
  - Challenge 3

  </details>

</details>

<details><summary>Den of Trials</summary>

- DoT Warp Room
- Forest Zone
- Flooded Zone
- Scorching Zone
- Frozen Zone
- Fortified Zone
- Desert Zone
- Shadow Zone
- Baneful Zone

For the above eight DoT zones, you can further select the desired stage.

- <details><summary>Stages</summary>

  - Stage 1
  - Stage 2
  - Stage 3
  - Stage 4
  - Treasure Room

  </details>

</details>

After making your selection and closing the plugin menu, the game will immediately enter a warp sequence, taking you to the new location, at a default spawn point.

> [!NOTE]
> The game does not initialize Player 2 and Player 3 as Doppels until you enter the single player lobby. When it is your first warp since booting the game, you will be asked whether you'd like your Doppels to be initialized with Hero's Tunics. If you decline, and warp into the Drablands straight from Hytopia without initializing the Doppels, they will spawn in wearing the Bear Minimum costume.

`Warp to any stage in current Drablands level` provides an identical warping effect to the first menu entry, however, it is simpler to use when all you want to do is travel between stages of the same level. Instead of navigating through `Warp to any location`'s deep lists, you can immediately pick your desired stage and warp there. This code will not work if you are not in a Drablands level that has stages.

`Return to previous warp` will store the location you selected in your most recent warp, allowing you to travel back there at will without having to navigate any location lists.

`Reset the current area (trigger via hotkey)` allows you to activate a warp sequence that re-warps you into the same location you are already in, effectively reloading/resetting the area. This is triggered with L+R. This code can be useful when testing things in a particular stage that can only be done once before needing to reload it.

***

# Health & Fairies

These codes manipulate your health and fairy count. These codes can't be used online on your own. If everyone in the room uses the same code/selections, it may be functional, but is still unsafe.

`Set maximum heart containers` will override your current heart container max to the value you desire, within the game's limitations of the integer size (allowing up to 64 hearts) and graphic display (allowing up to 18 visible hearts).

> [!NOTE]
> The game works in quarter-heart values. In essence, each "heart" you see displayed in the UI is counted as the number 4 in the game's code. This system is likely an artifact from A Link Between Worlds' engine, which was able to display half- and quarter-heart graphics, despite this not being present in Tri Force Heroes, as you only take damage in whole heart multiples (the only exception being the Wallmaster's 12.5 heart damage). In TFH, the display rounds down, so having 2 health would display 0 hearts, or having 6 health would display 1 heart, etc. However, in this menu entry, the conversion to the game's way of reading health is handled for you, and your input is treated as the # whole hearts you desire.

[gif]

`Infinite health` is a simple code that constantly sets your current health to match your maximum health value, ensuring you never die and that your sword beams always work, too.

[gif]

`Infinite fairies` is another simple code that constantly sets the number of fairies you have to 9, which is the highest number that can be displayed on the UI, as it only fits a single digit.

[gif]

***

# Energy

Energy refers to the energy gauge, also known as the magic meter. It fuels your items, as well as your ability to boost while swimming. 

`Infinite energy` constantly sets your current energy to its maximum value, letting you spam items as much as you'd like. This code is incompatible with online, as it only edits Player 1 (Green)'s energy gauge, which is shared with the Doppels in single player. (It is unlikely a version made for multiplayer could work, either.)

WIP
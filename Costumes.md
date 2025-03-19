<p align="center">
<img src="https://github.com/user-attachments/assets/9299f5a9-7876-499d-8942-ca6d767c0d11"/>
</p>

The Costumes folder has all kinds of codes for manipulating Link's costume model, costume abilities, and more.

***

# Change Player Costume

This menu entry is as simple and straightforward as it sounds. Select one of the three Links and change his costume. The change will occur internally immediately, however, you will need to pass through a loading zone (reset the area or enter a new area) in order for the model to change.

<table><tr><td>Can only be used in single player.</td></tr></table>

> [!NOTE]
> In single player, the game is programmed to reset the two Doppels' costumes to the Hero's Tunic for two independent conditions. First, they are reset at *every* loading zone while in the Drablands. This can be bypassed by enabling an entry found in the Tricord Settings page: [Enable QoL patches](https://github.com/IcefirePhoenix/Tricord_3DS_Plugin/wiki/Tricord-Settings#enable-qol-patches). Second, they are reset upon loading into the single player lobby. This can also be disabled using the extra menu entry found in this very folder, `Prevent Doppel Costume resets`. These two entries are separated since having only the QoL patch enabled has no impact on casual gameplay, offline or online. However, enabling `Prevent Doppel Costume resets` *can* impact casual gameplay.

[video/gif]

***

# Cosmetic Costumes

These codes allow you to set a costume model, along with other associated visuals (sword, aura, etc.) to load on your player(s) on your client only. Your real, effective costume is hidden, but still provides you with its usual ability.

<table><tr><td>Can be used in single player OR multiplayer. This entry is only observable client-side.</td></tr></table>

With `Set Cosmetic Costume`, you can select a player and select a cosmetic costume for that player. These settings will be saved until reset, or until the game is closed. You can then toggle the cosmetic costumes on and off using the `Enable Cosmetic Costumes` entry.

> [!NOTE]
> While it is possible to enable auras (Bear Maximum's sparkles, Showstopper's shine, or Fierce Deity Armor's blue glow) via cosmetic costumes, it is not possible to turn them off when they come from an effective costume. Therefore, if your effective costume is one with an aura, you may be stuck with that aura even if you set a cosmetic costume that does not have an aura.

\
Additionally, you can manually set a specific sword model for each player, using the `Set Custom Sword Model(s)` menu entry. Your options are as follows:
- Default sword
- Spin Attack Attire's katana
- Ninja Gi's ninjato
- Sword Suit's gladius
- Sword Master Suit's gladius
- Dapper Spinner's rapier
- Lady's parasol
- Tri Suit's cinquedea
- Timeless Tunic's retro sword
- Linebeck's telescope
- Fierce Deity's blade
- Hide and disable sword
- Fire Glove - Dev/debug

Note that setting a custom sword model cannot bypass "No sword" challenges, but it can allow you to use the sword inside Hytopia Shops.

> [!CAUTION]
> Setting the Sword Master Suit's sword model while you aren't wearing the costume *will* give you increased sword range, and can risk a desync online if other players haven't enabled the same settings to sync players up. (Other sword model swaps that don't affect your sword range should be safe.)

[TODO: Check above.]

[video/gif]

***

# Costume Effects

These menu entries offer toggles for almost every costume ability in the game.

<table><tr><td>Can be used in single player OR multiplayer if all players apply the same selection(s) or value(s). This entry is observable across all connected clients.</td></tr></table>

It is important to note that the game handles costume effects in two different ways.

Some of them are easily manipulable status bits that each Link has. These codes are offered in three subfolders, allowing you to enable and disable effects for each individual player/Link. These are found in the `Costume Effects - Player # (<Color>)` subfolders. The first entry, `Apply costume effects`, is a toggle to turn the remaining settings on or off. The settings stay saved in this menu until the game is closed.

<details><summary>List of Menu Entries - Individual Costume Effects</summary>

* Apply costume effects
* Bear / Cursed - Double damage taken
* Lucky Dodge
* Zora Costume - Enhanced swimming
* Goron Garb - Burn immunity & lava swim
* Cozy Parka - Freeze & ice slip immunity
* Dunewalker Duds - Quicksand immunity
* Legendary Dress - Increased heart drops
* Rupee Regalia - Increased rupee drops
* Serpent's Toga - Invincible when still
* Cacto Clothes - Damage foes on contact
* Dapper Spinner - 3x(B) to spin attack
* Ninja Gi - Instant triple damage dash
* Spin Attack Attire - Great Spin Attack
* Sword Master Suit - Big sword beam

</details>

The rest of the costume effects are hard-coded into the executable, with functions that explicitly check the Link's costume ID. The only way to force these on requires editing the executable. Doing so forces the effect on all three Links at once. These are found in the `All-Player Costume Effects` subfolder. Unlike the individual costume effects subfolder, each menu entry in this subfolder applies changes immediately.

<details><summary>List of Menu Entries - All-Player Costume Effects</summary>

* Kokiri Clothes - Bow upgrade
* Big Bomb Outfit - Bomb upgrade
* Torrent Robe - Water Rod upgrade
* Boomeranger - Boomerang upgrade
* Fire Blazer - Fire Gloves upgrade
* Gust Garb - Gust Jar upgrade
* Robowear - Gripshot upgrade
* Hammerwear - Hammer upgrade
* Goron Garb - Full fire/lava immunity
* Light Armor - Glow & burn foes
* Linebeck's Uniform - Time bonuses
* Cheetah Costume - Faster walk speed
* Sword Suits - Sword damage boost
* Sword Suits - Set sword beam
* Fierce Deity Armor - Knockback immunity

</details>

Lastly, there are some costume effects that can be customized in new ways that cannot normally be achieved in the game. These codes are located in the `Bonus Effects` subfolder. These effects typically involve customizing number-format variables associated with costume abilities, such as the number of Tingle balloons, the Cheetah Costume's speed multiplier, and more. Changes are applied immediately after selecting the change you wish to make.

<details><summary>List of Menu Entries - Bonus Effects</summary>

* Tingle Tights - Set number of balloons
* Dapper Spinner - Reduce # swings to spin
* Cheetah Costume - Set speed mult.
* Cacto Clothes - Set damage
* Set boosted sword & hammer dmg mult.
* Enable sword beams at any health
* Toggle sword beam cooldown

</details>

[video/gif]

***

# Costume Randomizers

This menu entry allows you to enable/disable costume randomizers for one or more player Links.

<table><tr><td>Effective costume randomizers can only be used in single player. Cosmetic costume randomizers can be used in single player OR multiplayer, but changes are only observable client-side.</td></tr></table>

While enabled, the randomizer is triggered every loading zone. During the loading zone, each player Link for which the randomizer is enabled, will be randomly generated a new costume, and it will be set accordingly. This means that having the randomizer enabled for multiple players will, in most cases, result in *different* generated costumes for each player.

Costume randomizers are available for both effective and cosmetic costumes. You could activate only an effective randomizer, only a cosmetic randomizer, *or* both randomizers at once, and you can make this choice for each player. Ensure you turn on `Enable Cosmetic Costumes` if you would like to randomize cosmetic costumes.

`Preserve costumes upon defeat` will modify the logic so that the randomizer does not trigger when you lose all your hearts / lose a fairy in the Drablands and need to retry the stage. Enable this entry if you would rather commit to a certain set of randomized costumes on a per-stage basis. Keep this disabled if you like having a new set of costumes to retry the stage with.

[video/gif]

***

# Force Bear Minimum / Maximum

The Bear Minimum refers to the regular version of the costume, where you take double damage and have -1 heart container. The Bear Maximum refers to the upgraded version of the same costume, where you still take double damage, but have a 75% dodge chance, +2 heart containers, a small crown on the bear's head on the shirt's design, and a sparkly aura.

Normally, your version of this costume is determined by the number of Hero Points you have; 30 or more Hero Points changes the costume to the upgraded version. However, with this menu entry, you can force the game to load one version or the other. This can be useful for testing a modded version of the costume, without having to edit your Hero Point count.

<table><tr><td>Can be used in single player OR multiplayer if all players apply the same selection. This entry is observable across all connected clients.</td></tr></table>

[video/gif]


***

# Custom Costumes

Tricord is able to manage custom costumes you have installed to your game. You may find custom costumes / character models as part of a mod from Gamebanana, for instance, or perhaps you have created a custom costume yourself! Note that these costumes will not have any ability like other costumes do, they are just for cosmetic purposes.

<table><tr><td>Can be used in single player OR multiplayer. This entry is only observable client-side.</td></tr></table>

**How to Install Custom Costumes on Console:**
1. Rename your custom costume file(s) according to the naming convention. Tricord configures the game to read up to four custom costumes with the following specific file names:
    * `costume_customA.bch`
    * `costume_customB.bch`
    * `costume_customC.bch`
    * `costume_customD.bch`
2. Place the .bch file(s) under `luma/titles/<Title ID>/romfs/Common/Costume/` on your SD card. The title ID depends on your region of Tri Force Heroes:
    * 0004000000176F00 - North America
    * 0004000000177000 - Europe / Australia
    * 0004000000176E00 - Japan
3. In the Luma configuration menu, ensure "Enable game patching" is checked on.

**How to Install Custom Costumes on Citra:**
1. Rename your custom costume file(s) according to the naming convention (read step 1 for consoles).
2. Right-click on Tri Force Heroes and select "Open Mods Location". In the window that opens, place the .bch file(s) under `romfs/Common/Costume/`, creating missing folders as needed.

Using the `Open Custom Costume Slots` menu entry, you can configure one of the game's four unused DLC costume slots to use your custom costume. (Alternatively, you can duplicate one of the game's original costumes into a custom slot.) After doing so, you can access the costume in the dressing room in Madame Couture's.

The North American, European and Japanese versions of Tri Force Heroes also all come with an unused .bch file, the Great Fairy Costume. Tricord allows you to restore this costume with the `Restore Great Fairy Costume` entry, putting it into Custom Costume Slot A.

These custom costumes are safe to use online, however, the custom costumes are only visible on your client. Other connected clients will see the custom costumes as unnamed costumes using the Hero's Tunic model.

[video/gif]
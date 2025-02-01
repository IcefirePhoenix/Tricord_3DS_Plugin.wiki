[banner]

The Costumes folder has all kinds of codes for manipulating Link's costume model, costume abilities, and more.

# Custom Costumes

Tricord is able to manage custom costumes you have installed to your game. You may find custom costumes / character models as part of a mod from Gamebanana, for instance, or perhaps you have created a custom costume yourself! Note that these costumes will not have any ability like other costumes do, they are just for cosmetic purposes.

**How To Install Custom Costumes:**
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

Using the **Open Custom Costume Slots** menu entry, you can configure one of the game's four unused DLC costume slots to use your custom costume. (Alternatively, you can duplicate one of the game's original costumes into a custom slot.) After doing so, you can access the costume in the dressing room in Madame Couture's.

The North American, European and Japanese versions of Tri Force Heroes also all come with an unused .bch file, the Great Fairy Costume. Tricord allows you to restore this costume, putting it into Custom Costume Slot A.

These custom costumes are safe to use online, however, the custom costumes are only visible on your client. Other connected clients will see the custom costumes as unnamed costumes using the Hero's Tunic model.

**Demonstration:**
[video/gif]

***

# Change Player Costume

This menu entry is as simple and straightforward as it sounds. Select one of the three Links and change his costume. The change will occur internally immediately, however, you will need to pass through a loading zone (reset the area or enter a new area) in order for the model to change.

Note: In single player, the game is programmed to reset the two Doppels' costumes to the Hero's Tunic at *every* loading zone. On boot, Tricord overwrites these instructions with no-op instructions. This does not impact casual gameplay, offline or online. However, there is *another* time where Doppels are reset to the Hero's Tunic. This occurs whenever you load into the single player lobby. This can also be disabled using the extra menu entry, **Preserve Doppel costume edits in single player lobby.** Enabling this entry will make it so the game never overwrites the Doppels' costumes. Since this only impacts single player, it is safe to have enabled before playing online.

**Demonstration:**
[video/gif]

***

# Cosmetic Costumes

WIP

* Enable Cosmetic Costumes
* Set Cosmetic Costume
* Set Custom Sword Model(s)

**Demonstration:**
[video/gif]

***

# Costume Effects

WIP

* Costume Effects
  * <details><summary>Costume Effects - Player 1 (Green) | Player 2 (Blue) | Player 3 (Red) (3 subfolders)</summary>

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
  * <details><summary>All-Player Costume Effects</summary>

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
  * <details><summary>Bonus Effects</summary>

	* Tingle Tights - Set number of balloons
	* Dapper Spinner - Reduce # swings to spin
	* Cheetah Costume - Set speed mult.
	* Cacto Clothes - Set damage
	* Set boosted sword & hammer dmg mult.
	* Enable sword beams at any health
	* Toggle sword beam cooldown

    </details>

**Demonstration:**
[video/gif]

***

# Costume Randomizers

WIP

**Demonstration:**
[video/gif]

***

# Force Bear Minimum / Maximum

The Bear Minimum refers to the regular version of the costume, where you take double damage and have -1 heart container. The Bear Maximum refers to the upgraded version of the same costume, where you still take double damage, but have a 75% dodge chance, +2 heart containers, a small crown on the bear's head on the shirt's design, and a sparkly aura.

Normally, your version of this costume is determined by the number of Hero Points you have. However, with this menu entry, you can force the game to load one version or the other. Note that this is client-side only. It is unsafe to use online if you force a version that conflicts with your Hero Point count.

**Demonstration:**
[video/gif]
<p align="center">
<img src="https://github.com/user-attachments/assets/db44af51-e09c-48b5-b4be-12bf91a90db2"/>
</p>

# Demonstration Video

[![Freecam YouTube Video](https://img.youtube.com/vi/cGjGwb8Mr8o/0.jpg)](https://www.youtube.com/watch?v=cGjGwb8Mr8o)

Freecam allows the user to manipulate the camera. Change its XYZ position, its angle, and its zoom. Either orthographic zoom or perspective zoom can be manipulated.

Freecam, when engaged, locks player movement so you can use all the buttons of the 3DS to manipulate the camera as desired without having to worry about where your character is going. You can then disengage Freecam when you’ve got the camera where you want it, restoring your ability to move while the camera is still locked in place.

Activating Freecam will disable the <kbd>X</kbd> button camera to avoid conflicts with the hotkeys.

<table><tr><td>Can be used in single player OR multiplayer. This entry is only observable client-side.</td></tr></table>

***

# Detailed Usage Instructions

**Enabling and Disabling Freecam**

Press <kbd>L</kbd> to engage and disengage Freecam. It must be enabled for you to use the ABXY, D-pad and Circle Pad camera manipulators. Doing so will also lock your player Link's movement.

\
**Locking the Camera / Re-attaching it to the Player**

While Freecam is disengaged, press <kbd>Start</kbd> to toggle whether the camera is locked in place or actively following the player Link you're controlling. Note that by default, if you just moved the camera around and then disengaged Freecam, the camera will already be locked in place, and pressing <kbd>Start</kbd> will then re-attach it to the player.

\
**Resetting the Camera**

Press <kbd>R</kbd> to reset the camera. This puts the camera at the standard position & angle above your player's head. This can be used both while Freecam is engaged or disengaged.

\
**Horizontal Shifts**

Use the <kbd>A</kbd>, <kbd>B</kbd>, <kbd>X</kbd> and <kbd>Y</kbd> buttons to shift the camera laterally (i.e. along the XZ-plane). Think of the buttons as directions. <kbd>A</kbd> is east, <kbd>B</kbd> is south, <kbd>X</kbd> is north and <kbd>Y</kbd> is west.

\
**Vertical Shifts**

Press <kbd>D-pad Up</kbd> to raise the camera, and <kbd>D-pad Down</kbd> to lower the camera (i.e. up and down along the Y-axis).

\
**Zoom**

Press <kbd>D-pad Left</kbd> to zoom in, and <kbd>D-pad Right</kbd> to zoom out.

> [!NOTE]
> Your zoom type, by default, is **Orthographic Zoom.** This zoom type will *not* cause objects to become distorted. You can use the `Swap to Perspective Zoom` entry to use **Perspective Zoom** instead, which *will* distort/stretch objects if you zoom out an extreme amount.

\
**Rotation / Orbiting**

Use the Circle Pad to rotate the camera. Think of it like pointing the Circle Pad in the direction that you want the camera to orbit around Link (assuming it is focused on Link). The camera can be rotated vertically strictly between an angle where it is facing directly forward, and an angle where it faces directly top-down. The camera can be rotated horizontally all the way around, but note that a lot of terrain/objects are not textured/rendered from behind, as the player was never meant to see terrain from such an angle.

Freecam will automatically factor in a movement rotation compensation to your inputs, so that no matter which new direction the camera is pointing, your movement input will always naturally match up from Circle Pad to screen.

\
**Hotkeys**

You can always click the ![i](https://github.com/user-attachments/assets/76dc090f-3dc8-475d-b47d-853961cb9e35) icon on the bottom screen while hovering over the `Use Freecam button controls` entry to remind yourself of the hotkeys. You may also choose to customize the hotkeys using the ![3DS icon](https://github.com/user-attachments/assets/926d9255-0a05-414b-9487-19e778443951) icon. This can be especially useful if you would like to make use of the C stick available on New 2/3DS consoles.

\
**Editing Sensitivity**

You can change how quickly the camera is manipulated with the `Edit sensitivity` entry. This can be useful when you are adjusting the camera on a much bigger or much smaller scale than the default positioning.

***

# Gallery

This code is great for taking screenshots in scenic spots!

Here’s a gallery of screenshots taken with the help of Freecam (+ the HUD toggle).

<p align="center">
<img src = "https://github.com/user-attachments/assets/fc6bd182-7717-4e66-828a-fcbadaf39f22" width="400" height="240"/>
<img src = "https://github.com/user-attachments/assets/a9a04604-f05e-4cfc-a643-9f1a104022b3" width="400" height="240"/>
</p>

<p align="center">
<img src = "https://github.com/user-attachments/assets/bbebdbb3-ca2a-40cf-a7d1-57cff68a5fc9"/>
<img src = "https://github.com/user-attachments/assets/b1dd20bd-a28d-44cc-afd3-768655dacbc4" width="400" height="240"/>
</p>

<p align="center">
<img src = "https://github.com/user-attachments/assets/c56af8f1-d216-4c19-af0b-3099bc1665cd"/>
<img src = "https://github.com/user-attachments/assets/f3035260-b13d-421a-8bf3-d29f56baceea"/>
</p>

It’s also handy when you need to replace preview images for a level that you modded. There are a couple levels whose image previews include coloured platforms which match the colours of the three players. Some mods change the player colours, so the modder may want to update the platforms to match, and then they’d need to edit these preview images, too. Here is an example:

<p align="center">
<img src = "https://github.com/user-attachments/assets/2982e8c1-c944-4989-8655-dff7f40e3b8d"/>
</p>

Lastly, it’s fun just to swing the camera way out of bounds to see where the edge of the map is and what it looks like! Sometimes you can even see some interesting things near the boundaries of the levels, like the snow Zelda pictured in the gallery above!
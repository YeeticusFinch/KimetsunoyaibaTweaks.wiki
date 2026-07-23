# KimetsunoYaiba Tweaks and Additions - Known Bugs

Here is a list of bugs in my KimetsunoYaiba Tweaks and Additions mod.

This list of bugs isn't updated all that frequently, for a more up to date list, see the [Trello](https://trello.com/b/Q7iHOxyb/kny-addons) or join the [Discord Server](https://discord.gg/W8K962vQFT).

## Sword Displays
- Swords disappear as soon as you move them around in your inventory (I haven't decided if I even want to fix this one)
- Swords don't turn invisible when the player turns invisible 
- Swords don't always move properly with some of the animations (they aren't attached to the proper bone)
- Mitsuri's sword from Orca's mod looks really weird in the sheath

## Quests
- Kazumi spawns multiple times in Kidnapper's bog
- Satoko's Bow doesn't always drop in Kidnapper's Bog
- In Kidnapper's Bog, you can kill the swamp demon in the overworld before going to the swamp domain dimension and before getting the Satoko's Bow item
- Kasugai Crow drowns in Swamp Domain
- In Slayer's Blood, Kamanue can die, blocking the quest
- In Slayer's Blood, a new duplicate Orochi entity can spawn when you restart the quest
- In Slayer's Blood, Kamanue can spawn in sunlight (in the mouth of a cave or an exposed section of a cave) and die to sunlight, blocking the quest

## Final Selection
- Ubuyashiki's twins spawn again and again every time you restart final selection
- Kasugai crow spawns untamed

## Breathing Form Cycling
- It won't show your first breathing form on the on-screen display, not until you start cycling through them
  - This is because the on-screen display reads the chat to detect the selected breathing form

## Controls
- Form variation cycling doesn't work if you set the keybind to a mouse button
- Dropping an item while holding a nichirin sword will cause your sword to swing

## Gun Displays
- The custom animations for holding guns are messed up
  - This is mainly to do with how I incorrectly converted geckolib animations to playeranimator animations
  - Also my code sucks
- Guns are kinda weird to shoot (hey this was a problem in orca's mod too)

## Kasugai Crow
- The crow doesn't gracefully land, it slams into the ground and makes an explosive sound like a super-hero landing
  - I have tried everything to fix this, nothing seems to be working
  - At this point this error is too funny for me to fix
- New crow model doesn't always show up on mods like Health bars (this is very minor)
- Sometimes the crow just hovers still in place, just hovering a couple blocks above the ground
- Flying animation sometimes freezes (let's just say this is the crow gliding)
- Crow drowns

## Particles
- The death particles (particles played when you kill a mob) turn the sword swing particles pitch black
- The damage indicator mod turns all sword swing particles black (damage indicator creates custom particles, and that interferes in rendering somehow)

## New entities
- These are incomplete, so lots of missing textures and features

## New items
- Armor items are incomplete, I haven't made their assets yet

# KimetsunoYaiba Tweaks and Additions - Known Bugs

Here is a list of bugs in my KimetsunoYaiba Tweaks and Additions mod.

## Sword Displays
- Sword displays (like on your hip and back) don't show up when you directly swap from one sword to another
- You can't have two of the same sword displaying on your hip/back
  - So if you are dual wielding Inosuke's swords or Uzui's swords, it will only show one
- Swords disappear as soon as you move them around in your inventory (I haven't decided if I even want to fix this one)
- Swords don't turn invisible when the player turns invisible 
- Swords don't always move properly with some of the animations (they aren't attached to the proper bone)

## Breathing Form Cycling
- It won't show your first breathing form on the on-screen display, not until you start cycling through them

## New Breathing Styles
- Cooldowns don't show on all the swords
- Cooldowns are always the same, they don't change like they do in orca's mod
  - In Orca's mod, all cooldowns are 1 second long in creative mode
  - Certain potion effects and achievements affect the cooldown times (ie. `cool_time` effect)
- Frost Breathing 5th Form Frostbite Gale goes through walls and goes through blocks
- Frost Breathing 6th Form Polar Point doesn't throw the sword properly
  - Sometimes it throws an iron sword instead of the nichirin sword
  - The sword never leaves the user's hand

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

## Particles
- The death particles (particles played when you kill a mob) turn the sword swing particles pitch black
- The damage indicator mod turns all sword swing particles black (damage indicator creates custom particles, and that interferes in rendering somehow)
- Sword swing particles aren't visible on other entities with nichirin swords (they only work on players)

## New entities
- These are incomplete, so lots of missing textures and features

## New items
- Armor items are incomplete, I haven't made their assets yet

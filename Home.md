# KimetsunoYaiba Tweaks and Additions mod

Welcome to the KimetsunoyaibaTweaks wiki! This wiki also includes my findings and analysis of Orca's KimetsunoYaiba mod (through decompiling and digging through the source files, and a lot of guesswork with reflection).

## Download

To download this mod, please check https://modrinth.com/mod/kimetsunoyaiba-tweaks/versions for the most up to date versions.

[This mod is also on CurseForge](https://www.curseforge.com/minecraft/mc-mods/kimetsunoyaiba-tweaks), but it won't be as up to date on CurseForge since I don't have a premium account (it imposes an upload delay).

## Contact

Join us on our [discord server](https://discord.gg/W8K962vQFT)!

## Project Overview

Minecraft Forge 1.20.1 mod that enhances the [Kimetsu no Yaiba mod](https://www.curseforge.com/minecraft/mc-mods/kimetsunoyaiba) with multiplayer features, visual effects, breathing style enhancements, a custom blood demon art builder, a new quest system, and some new locations too.

- **Mod ID**: `kimetsunoyaibamultiplayer`  (I might change this)
- **Minecraft**: 1.20.1 | **Forge**: 47.4.0 | **Java**: 17

## Features

### Quest System

This mod adds a new quest system for players in 4 different tracks: demon slayers, demons, kakushi, and swordsmiths. 

See the [Quests Wiki](https://github.com/YeeticusFinch/KimetsunoyaibaTweaks/wiki/Quests) for up-to-date information on the quest system. The quests are still in early beta.

### Meditation Menu

To access the meditation menu, right click a cushion to sit on it, and then click the meditate button.

The meditation menu gives you access to stats (your current rank, how many kills...), navigation (selecting your waypoint, you can set it to navigate to a quest or a location, good for finding structures), and skills (essential for demons).

### Custom Blood Demon Art Builder

The Custom Blood Demon Art Builder is accessed in the Skills tab in the Meditation Menu (access it by sitting on a cushion).

You can select your eyes, and you can select a color and particles for your custom blood demon art. As you level up, you will unlock more slots for forms for your blood demon art.

Each form is a list of moves. First form can only have one move, second form can have up to two moves, third form can have up to three moves...

There are some basic moves that every demon player starts with (like punch and front flip). To unlock more moves, use Demon Alchemy to make Catalysts. 

### CustomNPC Support

This mod offers basic support for Custom NPCs to use nichirin swords and breathing forms.

### Animation Synchronization
- **Multiplayer Animation Support**: Makes PlayerAnimator animations visible to all players in multiplayer
- Detects when a player starts/stops an animation
- Sends animation data (player, animation name, looping flag) to the server
- Server rebroadcasts animations to all nearby clients
- Uses MobPlayerAnimator to display animations on other players
- Works in both **LAN** and **dedicated servers**

### Sword Displays
<img width="243" height="235" alt="Sword on the hip" src="https://github.com/user-attachments/assets/6332667f-5624-4776-af78-43f3a962c63a" />
<img width="213" height="235" alt="Swords on the back" src="https://github.com/user-attachments/assets/ba0a58a4-5afc-4dd2-ba2a-055fcb60d0bf" />
<img height="235" alt="Muichiro with a sheathed sword" src="https://cdn.modrinth.com/data/V9zKCHrx/images/6eb1ae14f0231a892d876746264f8416656de0cf.png" />
<img height="235" alt="Rengoku sword sheath" src="https://cdn.modrinth.com/data/V9zKCHrx/images/62c9074d95af33fa94b371443e90ba1c8f8d01f1.png" />

When you are not holding your sword, the last sword that you held will be on your hip (provided that it is still in your inventory)
- You can have up to two swords on your hips (one on each side)
- There is a config to place the sword on your back instead (in the sword_display.toml config, the `position` can be set to `HIP` or `BACK`)
  - The config can also edit the display position of swords (modifying the translations, rotations, and scalings)


### Breathing Style Cycling

Press `R` to cycle forward through the breathing forms
Press `Shift + R` to cycle backward through the breathing forms

Your currently-selected breathing form will be displayed in the corner of your screen
- You can configure this to display in any corner, or under your crosshair
- You can also configure the mod to suppress the chat, that way it won't spam your chat when you swap breathing forms

<img width="800" height="509" alt="image" src="https://github.com/user-attachments/assets/830df09c-5480-4df9-bf67-cd7812824528" />

### Kasugai Crow modifications
<img width="381" height="217" alt="Crow flying through th sky" src="https://github.com/user-attachments/assets/57d0274f-d222-4c05-8ca1-1e7449381d23" />

- The Kasugai Crow now has a new model (it uses a geckolib model now) with some new animations
- Tamed crows are much harder to kill
  - When a tamed crow is about to take damage, the damage will be cancelled and the crow will start flying
  - The crow will fly in a circular path 20-ish blocks above its owner (configurable)
  - A tamed crow can only take damage while it is flying
  - A flying crow will descend back down to the ground after 30 seconds of not taking damage (also configurable)

<img width="256" height="137" alt="Crow waypoints" src="https://github.com/user-attachments/assets/2c1460d7-72aa-492e-8379-4a74d4584f0c" />

- When you right click a crow, it will show a visual waypoint, along with an arrow pointing towards it

### Quest Familiars
- Quest markers
- Enhanced Kasugai crow
- Nakime Eye familiar (for demons)
- Orochi familiar (for demons)

### Enhanced Breathing Styles
- Animated whip sword for love breathing
- Better dual wielding for beast breathing
- Revamped mist breathing

### Demon Slayer Locations (requires KnY Worlds addon)
- Swordsmith Village
- Final Selection Mountain
- Improved Infinity Castle


### Multiplayer Animation Sync

<img width="253" height="133" alt="Screenshot 2025-09-22 131837" src="https://github.com/user-attachments/assets/dacacf1b-dcaa-4350-b2df-2fedca02cc24" />
<img width="253" height="133" alt="Screenshot 2025-09-22 131928" src="https://github.com/user-attachments/assets/daad1dd4-e3d3-4dea-9be5-73c6a8e1d70a" />

Orca's KimetsunoYaiba mod has a bug where player animations don't show in multiplayer. So when you swing your sword or use a breathing technique, other players won't see your animations.

I have fixed that! This was actually the original purpose of this mod, every other feature you see here is just scope creep. 

- This mod checks for animations playing on the client
- When it detects an animation on the client, it will send out a network packet
- The server will relay that same packet to the rest of the clients on the server
- Clients that receive this packet will use the mob-player-animator mod to apply that animatoin on other players

## Dependencies

This is a list of dependencies required for this add-on mod to work to it's full effect, all of these dependencies are also required for the KimetsunoYaiba mod, so this add-on doesn't require any additional dependencies.

- [KimetsunoYaiba](https://modrinth.com/mod/orca-kimetsu-no-yaiba)
- [KnY Worlds](https://modrinth.com/mod/kny-worlds)
- [playeranimator](https://modrinth.com/mod/playeranimator)
- [mobplayeranimator](https://modrinth.com/mod/mob-player-animator)
- [geckolib](https://modrinth.com/mod/geckolib)
- All dependencies exclude log4j (see `build.gradle`)
  - (The log4j stuff clashes with fabric mods through Connector, and I like my fabric mods)

## Additional Mod Support

This mod provides optional support for other mods, here is a list of mods that I have added optional support for:

- [ShoulderSurfingReloaded](https://modrinth.com/mod/shoulder-surfing-reloaded)
- [Shimmer](https://modrinth.com/mod/shimmer!)
- [CustomNPCs](https://modrinth.com/mod/customnpcs-unofficial)
- [GravityAPI](https://www.curseforge.com/minecraft/mc-mods/gravity-api-forge) (this one is required if you want sideways gravity in the new Infinity Castle)
- [OmniMobs](https://modrinth.com/mod/omni-mobs)
- [Spawn-Egg-Information](https://modrinth.com/mod/spawn-egg-information)
- [Kimetsu 4k](https://www.curseforge.com/minecraft/mc-mods/kimetsu-no-yaiba-k-addon) (this one is a little unstable)

### Shader Support

Shaders are somewhat supported, the new emissive particles and textures will show up as emissive for certain shaders (like Exposa 5)

Infinity Castle will look weird in most shaders

The Spatial Awareness effect and Vermillion Eye effect won't render correctly with shaders.


### Known Incompatibilities

Terrain generation mods that actually change how terrain is generated or how structures are placed
- ie. Terralith
- It will still work, but certain features will be disabled (structure placements like the Toril Gate)

Jujutsu Craft is unstable with Kimetsunoyaiba (most users experience crashes, while some claim it works fine)

Slytharian No Kaiba mod breaks breathing style variations and has some clashing features (like the story quests)

Some users have reported incompatibilities with Optifine


## Test Commands

- `/testanim` - Server-side animation sync test (plays the provided animation on all players)
- `/testanimc` - Client-side animation test (local playback + server sync)
- `/execute in kny_worlds:infinity_castle run tp @s ~ ~ ~` - enter the new infinity castle
- `/meditation` - Opens the meditation menu without needing a cushion
- `/oreselect` - Opens the ore selection menu based on your current breathing style attached to your player NBT
- `/trainingsword` - Turns your sword into a training sword (the one you are holding in your hand)
- `/finalselection complete` - Skips final selection entirely and immediately makes you a demon slayer (run this before even starting final selection, like before you even enter the Toril Gate)

## Contact

Don't hesitate to reach out for questions or support regarding this mod

Discord: `clfrca`

Email: `carlfromca@gmail.com`

Join us on our [discord server](https://discord.gg/W8K962vQFT)!
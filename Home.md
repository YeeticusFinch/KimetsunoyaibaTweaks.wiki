# KimetsunoYaiba Tweaks and Additions mod

Welcome to the KimetsunoyaibaTweaks wiki! This wiki also includes my findings and analysis of Orca's KimetsunoYaiba mod (through decompiling and digging through the source files, and a lot of guesswork with reflection).

## Download

To download this mod, please check https://modrinth.com/mod/kimetsunoyaiba-tweaks/versions for the most up to date versions.

[This mod is also on CurseForge](https://www.curseforge.com/minecraft/mc-mods/kimetsunoyaiba-tweaks), but it won't be as up to date on CurseForge since I don't have a premium account (it imposes an upload delay).

## Contact

Join us on our [discord server](https://discord.gg/W8K962vQFT)!

## Project Overview

Minecraft Forge 1.20.1 mod that enables synchronized player animations in multiplayer, featuring a breathing technique system for custom nichirin swords.

- **Mod ID**: `kimetsunoyaibamultiplayer`  (I might change this)
- **Minecraft**: 1.20.1 | **Forge**: 47.4.0 | **Java**: 17

## Features

### Sword Displays
<img width="243" height="235" alt="Sword on the hip" src="https://github.com/user-attachments/assets/6332667f-5624-4776-af78-43f3a962c63a" />
<img width="213" height="235" alt="Swords on the back" src="https://github.com/user-attachments/assets/ba0a58a4-5afc-4dd2-ba2a-055fcb60d0bf" />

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


### Multiplayer Animation Sync

<img width="253" height="133" alt="Screenshot 2025-09-22 131837" src="https://github.com/user-attachments/assets/dacacf1b-dcaa-4350-b2df-2fedca02cc24" />
<img width="253" height="133" alt="Screenshot 2025-09-22 131928" src="https://github.com/user-attachments/assets/daad1dd4-e3d3-4dea-9be5-73c6a8e1d70a" />

Orca's KimetsunoYaiba mod has a bug where player animations don't show in multiplayer. So when you swing your sword or use a breathing technique, other players won't see your animations.

I have fixed that! This was actually the original purpose of this mod, every other feature you see here is just scope creep. 

- This mod checks for animations playing on the client
- When it detects an animation on the client, it will send out a network packet
- The server will relay that same packet to the rest of the clients on the server
- Clients that receive this packet will use the mob-player-animator mod to apply that animatoin on other players


### New Breathing Techniques

#### Ice Breathing

#### Frost Breathing

Frost Hashira's 7th form of frost breathing turns your sword golden

<img width="344" height="280" alt="Frost Breathing 7th Form's Golden Sword" src="https://github.com/user-attachments/assets/93b48232-1e0e-4aad-b0ea-47302779c677" />
<img width="400" height="280" alt="2025-10-10_13 07 45" src="https://github.com/user-attachments/assets/f677aaa8-8059-435c-b1cb-8b72d8d866f5" />

### Biome Spawning Fixes

I have fixed the issue where some of the biomes aren't spawning in 1.20.1

Here is Mt. Yoko (the mountain with the ores):

<img width="515" height="265" alt="image" src="https://github.com/user-attachments/assets/6e093cf6-af30-4c7d-8fc4-47d99cdb3d3c" />

Here is Mt. Sagiri (the mountain that Tanjiro and Urokodaki are from):

<img width="515" height="265" alt="image" src="https://github.com/user-attachments/assets/5de21b6f-5b71-42c3-8c00-41365c7e0071" />

Here is Mt. Natagumo (Rui's Mountain)

<img width="515" height="265" alt="image" src="https://github.com/user-attachments/assets/844a0220-0fa5-49ec-b8b3-1317ce268aca" />



## Dependencies

This is a list of dependencies required for this add-on mod to work to it's full effect, all of these dependencies are also required for the KimetsunoYaiba mod, so this add-on doesn't require any additional dependencies.

- [KimetsunoYaiba](https://modrinth.com/mod/orca-kimetsu-no-yaiba)
- [playeranimator](https://modrinth.com/mod/playeranimator)
- [mobplayeranimator](https://modrinth.com/mod/mob-player-animator)
- [geckolib](https://modrinth.com/mod/geckolib)
- All dependencies exclude log4j (see `build.gradle`)
  - (The log4j stuff clashes with fabric mods through Connector, and I like my fabric mods)

## Additional Mod Support

This mod provides optional support for other mods, here is a list of mods that I have added optional support for:

- [ShoulderSurfingReloaded](https://modrinth.com/mod/shoulder-surfing-reloaded)


## Test Commands

- `/testanim` - Server-side animation sync test (plays the provided animation on all players)
- `/testanimc` - Client-side animation test (local playback + server sync)

## Contact

Don't hesitate to reach out for questions or support regarding this mod

Discord: `clfrca`

Email: `carlfromca@gmail.com`
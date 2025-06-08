## Enlightened Amulet

The **Enlightened Amulet** is an item that, when active, vacuums up all XP orbs in a set radius and combines them into a single orb at the player's position. This makes collecting large amounts of orbs far faster, and allows you to collect orbs through solid blocks. As of v2.3.6, the amulet will ignore orbs spawned by [Fountains](https://github.com/terrarium-earth/Cognition/wiki/1-%E2%80%90-Basic-Blocks#experience-fountain). This can be toggled in the config file. 

The amulet is active anywhere in your inventory and can be activated and inactivated by shift-right-clicking while it is in your hand. The default range of the amulet is 8 blocks but this can be edited in the config file.

![enlightened amulet](https://files.catbox.moe/3lveu5.png)

Additionally, the amulet can be worn in the necklace slot if Curios API is installed.

### Known Issues

Cognition has been tested extensively with [Clumps](https://www.curseforge.com/minecraft/mc-mods/clumps) without problems. However, under certain circumstances, using the Enlightened or Fortuitous Amulet when Clumps is installed alongside other mods in a modpack context might lead to an erroneous increase in XP gain. A fix is actively being developed.

## Bottle o' Daydream

The Bottle o' Daydream contains a powerful relaxant. Upon drinking it, your time since last rest is reset to zero, preventing phantoms from spawning. Night vision is also applied for a few seconds.

![bottle o' daydream](https://i.imgur.com/XF5Gime.png)

## Bottle o' Nightmare

The Bottle o' Nightmare contains a powerful deliriant. Upon drinking it, your time since last rest is increased by 20 million ticks, equivalent to around 10 days in real time. This results in a ~99.6% chance of phantoms spawning the following night. Darkness is also applied for a few seconds. 

![bottle o' nightmare](https://i.imgur.com/lzgAFkF.png)

## Fluorescent Jelly

Fluorescent Jelly is a delicious jelly made by infusing fruits with Cognitium. It restores 2 hunger points (1 hunger bar) when eaten, and can be eaten instantly, making it useful as a food source during time-sensitive situations. It is also used in the crafting of [Fluorescent Agar](https://github.com/terrarium-earth/Cognition/wiki/4-%E2%80%90-Experience-Generation#agar-blocks). The nutrition value and saturation may be edited in the config file.

![fluorescent jelly](https://github.com/user-attachments/assets/7e1fc379-f506-4104-a1f4-f48993bb9b82)

## Flasks of Power

Flasks of Power allow you to place and erase blocks of liquid for an XP cost. Their properties are as follows:

| Item | Action | XP cost (Points) | XP cost (Levels) | Cooldown (Ticks) |
| ----- | --------- | --------------- | -------- | ------ |
| Flask of Poseidon | Places a block of water | 7 | 1 | 10 |
| Flask of Hades | Places a block of lava | 160 | 10 | 25 |
| Flask of Chaos | Erases a block of liquid | 1 | <1 | 8 |

Flasks may also be used to fill and empty cauldrons, waterlog and drain valid blocks, as well as add to or remove from fluid containers that extend the default Forge fluid capability.

![flasks of power](https://github.com/user-attachments/assets/d3b2bc32-fe2b-4e10-beec-663fb8b17807)



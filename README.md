# Orbital Cannon Command

A collection of command-block cannons inspired by builds from Unstable SMP.

## Cannons

| File | Description |
|---|---|
| `Orbital-Strike-Cannon.txt` | Orbital-style cannon with Nuke Shot and Stab Shot modes. |
| `Orbital-Wither-Skull-Cannon.txt` | Wither skull cannon with standard and mini modes. |
| `Orbital-Wolf-Cannon.txt` | Cannon that launches wolves. |

## Using the rods

The cannons are controlled with renamed fishing rods. Rename a fishing rod in an anvil using the exact name below, including spaces and capitalization:

| Cannon | Required rod name |
|---|---|
| Orbital Strike | `Nuke Shot` or `Stab Shot` |
| Orbital Wither Skull | `Wither Rod` or `Mini Wither Rod` |
| Orbital Wolf | `Wolf Rod` |

Each rod is single-use and will break after firing once. To fire again, rename a new fishing rod with the required name.

## Important warning: Entity cleanup

**Do not use `/kill @e` in a world containing these cannons.** This command kills every entity, including marker used by the Orbital Strike system. Removing those markers can break the cannon's mechanics; for example, Nuke Shot may spawn only one TNT instead of the full salvo.

If you only want to remove dropped items, use a specific selector such as:

```mcfunction
/kill @e[type=item]
/kill @e[type=!marker]
/kill @e[type=!marker,type=!player]
```

This targets dropped item entities only, but it will still remove all dropped items in the loaded area. For any other cleanup, use a narrowly targeted selector and make sure it does not include armor stands or entities used by the cannons.

## Installation

1. Make a backup of your world.
2. Open the `.txt` file for the cannon you want to install.
3. Copy the entire command.
4. Place a command block in your world and paste the command into it.
5. Activate the command block, then follow the signs and instructions created in-game.

Install and test one cannon at a time. Make sure there is enough space around the command block for the setup to generate.

## Compatibility

Written for **Minecraft Java Edition 26.3**. Other versions have not been tested. Older versions may not support the command and item-component syntax used by these builds.

Each `.txt` file contains one long command on a single line. Copy the whole line without adding line breaks or removing quotation marks. These are command-block builds, not mods or datapacks.

Back up your world and test the commands in a separate world before using them in your main world.

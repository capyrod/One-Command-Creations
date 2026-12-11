# One Command Creations

A collection of one-command creations for Minecraft Java Edition: command-block cannons inspired by builds from Unstable SMP, plus a custom Mjolnir hammer.

## Creations

| File | Description |
|---|---|
| `Orbital-Strike-Cannon.txt` | Orbital-style cannon with Nuke Shot and Stab Shot modes. |
| `Orbital-Wither-Skull-Cannon.txt` | Wither skull cannon with standard and mini modes. |
| `Orbital-Wolf-Cannon.txt` | Cannon that launches wolves. |
| `Mjolnir-Hammer.txt` | Mjolnir, the hammer of Thor: throw it, fly with it, smash with lightning. |

## Using the rods

The cannons are controlled with renamed fishing rods. Rename a fishing rod in an anvil using the exact name below, including spaces and capitalization:

| Cannon | Required rod name |
|---|---|
| Orbital Strike | `Nuke Shot` or `Stab Shot` |
| Orbital Wither Skull | `Wither Rod` or `Mini Wither Rod` |
| Orbital Wolf | `Wolf Rod` |

Each rod is single-use and will break after firing once. To fire again, rename a new fishing rod with the required name.

## Using Mjolnir

After installing, three signs appear next to the command block stack. Click the **GET MJOLNIR** sign to receive the hammer. If the hammer is lost, click the sign again.

| Action | Effect |
|---|---|
| Crouch | Spawns temporary water so Riptide works at any angle, including straight up. |
| Right Click | Riptide flight. Chain it to climb. |
| Drop (Q) | Throws the hammer. It deals damage, strikes lightning, and returns to you. |
| Left Click | Hit with lightning and sparks. Falling from 3.5 blocks or higher turns it into a mace for a smash attack. |

While holding Mjolnir you get 5 blocks of reach and Jump Boost. Keeping Mjolnir anywhere in your inventory (including the offhand) gives you Strength I, Speed I, Resistance I, Fire Resistance, and Health Boost V (two full rows of hearts). These effects fade shortly after the hammer leaves your inventory.

Mjolnir's lightning will not destroy item drops or XP orbs near the impact. It also avoids summoning real lightning next to villagers, pigs, creepers, and mooshrooms, so they do not transform.

## Important warning: Entity cleanup

**Do not use `/kill @e` in a world containing these creations.** This command kills every entity, including markers used by the Orbital Strike system and the template armor stand Mjolnir copies its hammer from. Removing those can break the mechanics; for example, Nuke Shot may spawn only one TNT instead of the full salvo, and Mjolnir may stop giving or returning the hammer. If that happens, reinstall the affected creation.

If you only want to remove dropped items, use:

```mcfunction
/kill @e[type=item]
```

This targets dropped item entities only, but it will still remove all dropped items in the loaded area. For any other cleanup, use a narrowly targeted selector and make sure it does not include markers, armor stands, or display entities used by the creations.

## Installation

1. Make a backup of your world.
2. Open the `.txt` file for the creation you want to install.
3. Copy the entire command.
4. Place a command block in your world and paste the command into it.
5. Activate the command block, then follow the signs and instructions created in-game.

Install and test one creation at a time. Make sure there is enough space around the command block for the setup to generate.

**Mjolnir specifics:**

- Use an Impulse, Needs Redstone command block, and paste the command directly into it (not through chat).
- Keep the area 6 blocks east (+X) and 4 blocks south (+Z) of the command block empty. Everything there is overwritten, and the signs face west.
- If an older Mjolnir install exists, remove its command blocks first, otherwise two systems will run at the same time.
- The installer sets the gamerule `command_block_output` to `false` and force-loads the chunks it uses.

## Compatibility

The cannons are written for **Minecraft Java Edition 26.3**. Mjolnir is written for **Minecraft Java Edition 26.2**. Other versions have not been tested. Older versions may not support the command and item-component syntax used by these builds.

Each `.txt` file contains one long command on a single line. Copy the whole line without adding line breaks or removing quotation marks. These are command-block builds, not mods or datapacks.

Back up your world and test the commands in a separate world before using them in your main world.

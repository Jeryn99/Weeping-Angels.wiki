# Weeping Angels Common Configuration (weeping-angels-common.toml)

## Introduction

The "weeping-angels-common.toml" file is an essential part of the Weeping Angels Minecraft mod. It resides in the "config" directory of your Minecraft installation and allows you to customize various aspects of the behavior and abilities of Weeping Angels in your Minecraft world.

## File Structure

The configuration file is written in TOML (Tom's Obvious, Minimal Language) format, which is human-readable and easy to modify. It is divided into several sections, each of which controls different aspects of how Weeping Angels behave.

### [behaviour] Section

This section determines the behavior of Weeping Angels, including how they interact with blocks and players.

- **stalk_range**: Determines the range at which quantum locked entities (Weeping Angels) will check if a player is looking at them. You can set this value between 1 and 100.

- **block_breaking**: If enabled alongside the "mobGriefing" gamerule, angels will interact with blocks that emit light. Set this to "true" to enable it.

### [damage] Section

This section defines the type of damage that Weeping Angels can inflict on players.

- **hurt_type**: Specifies the type of damage Weeping Angels can cause. Options include "PICKAXE," "PICKAXE_AND_GENERATOR," "NONE," "GENERATOR," and "ANYTHING."

### [teleporting] Section

This section deals with Weeping Angels' teleportation abilities and rules.
- **interdimensional_teleporting**: Determines whether angels can teleport players across dimensions. Set this to "true" to allow interdimensional teleportation.
- **teleport_chance**: Sets the chance that a player will be teleported when encountering Weeping Angels. You can set this chance between 1 and 100.
- **banned_dimensions**: A list of Dimensions that angels cannot teleport players to. In the provided example, players cannot be teleported to "minecraft:the_end."
- **teleport_range**: Determines the range from which a player can be teleported from their current location. This value should be greater than 1.

## Usage
To customize the behavior of Weeping Angels in your Minecraft world, you can edit this configuration file using a text editor. Make sure to follow the format and rules specified in each section to avoid errors.


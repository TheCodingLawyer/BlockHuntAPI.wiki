# BlockHunt - Block Disguise with Collision

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/ghostdev)
[![Minecraft](https://img.shields.io/badge/minecraft-1.21.x-green.svg)](https://papermc.io/)
[![Java](https://img.shields.io/badge/java-21-orange.svg)](https://adoptium.net/)

A powerful Minecraft plugin that transforms players into solid blocks when they stand still, featuring **real collision** so other players can physically stand on them! Inspired by HiveMC's Hide and Seek mechanics.

## Key Features

- **Real Collision**: Other players can actually stand ON disguised players
- ⏱ **Automatic Disguise**: Transform after standing still for 5 seconds (configurable)
- **Multiple Blocks**: Random selection from 14+ block types
- **Sound Effects**: Beautiful audio feedback for all actions
- **Action Bar**: Live countdown and status displays
- **Vanilla Compatible**: Works with vanilla Minecraft clients (no mods required!)
- **Fully Configurable**: Every aspect can be customized
- **Debug System**: Comprehensive debug logging for troubleshooting
- **Per-World**: Enable/disable in specific worlds
- **Permissions**: Fine-grained permission control

## Requirements

- **Minecraft Server**: Paper/Spigot 1.21.x
- **Java**: Version 21 or higher
- **Dependencies** (Required):
 - [ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/) (v5.3.0+)
 - [LibsDisguises](https://www.spigotmc.org/resources/libs-disguises.81/) (v10.0.44+)

## Installation

1. **Download Dependencies**:
 - Download [ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/)
 - Download [LibsDisguises](https://www.spigotmc.org/resources/libs-disguises.81/)

2. **Install Plugin**:
 - Place `ProtocolLib.jar` and `LibsDisguises.jar` in your server's `plugins/` folder
 - Place `BlockHunt-1.0.0.jar` in your server's `plugins/` folder
 - Restart or reload your server

3. **Configure** (Optional):
 - Edit `plugins/BlockHunt/config.yml` to customize settings
 - Run `/blockdisguise reload` to apply changes

## How It Works

1. **Stand Still**: Player remains completely still (no movement or rotation) for 5 seconds
2. **Transform**: Player automatically disguises as a random block
3. **Collision**: Other players can stand on the disguised player as if it's a real block
4. **Undisguise**: Player automatically undisguises when they move

## Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/blockdisguise toggle` | Enable/disable feature for yourself | `blockdisguise.use` |
| `/blockdisguise status` | Show plugin status and statistics | `blockdisguise.use` |
| `/blockdisguise reload` | Reload configuration | `blockdisguise.admin` |
| `/blockdisguise debug <category> <true/false>` | Toggle debug logging | `blockdisguise.admin` |
| `/blockdisguise help` | Show help message | `blockdisguise.use` |

**Aliases**: `/bd`, `/blockhunt`, `/bh`

## Permissions

| Permission | Description | Default |
|------------|-------------|---------|
| `blockdisguise.use` | Use block disguise feature | `true` |
| `blockdisguise.admin` | Access admin commands | `op` |

## Configuration

### General Settings
```yaml
general:
 stillness_duration: 5 # Seconds to stand still before disguising
 enabled_worlds: [] # Empty = all worlds, or list specific worlds
 packet_send_distance: 64 # Distance to send fake block packets
```

### Disguise Settings
```yaml
disguise:
 block_selection_mode: BLOCK_BELOW # RANDOM, SPECIFIC, BLOCK_BELOW, or PLAYER_CHOICE
 specific_block: STONE # Used if mode is SPECIFIC
 fallback_block: STONE # Used if BLOCK_BELOW can't find valid block
 random_blocks: # Used if mode is RANDOM
 - STONE
 - DIRT
 - OAK_PLANKS
 # ... more blocks
 keep_on_damage: false # Keep disguise when taking damage?
 undisguise_on_move: false # Undisguise when moving? (false = can move while disguised)
 undisguise_on_look: false # Undisguise when looking around? (false = can look while disguised)
```

**Block Selection Modes:**
- `RANDOM`: Random block from the `random_blocks` list
- `SPECIFIC`: Always use the `specific_block` 
- `BLOCK_BELOW`: **Disguise as the block you're standing on** (perfect for blending in!)
- `PLAYER_CHOICE`: Let players choose their block (future feature)
```

### Sound Settings
```yaml
sounds:
 enabled: true
 disguise:
 sound: BLOCK_STONE_PLACE
 volume: 0.7
 pitch: 1.0
 undisguise:
 sound: BLOCK_STONE_BREAK
 volume: 0.5
 pitch: 1.0
```

### Messages
All messages are fully customizable with color codes (§) support!

### Debug Logging
```yaml
debug:
 general: false
 movement_tracking: false
 disguise_system: false
 packet_handling: false
 collision_sync: false
 performance: false
```

## Technical Details

### How Collision Works

The plugin uses **ProtocolLib** to send fake block packets to nearby players. Here's the magic:

1. When a player disguises, a fake block is created at their position
2. The fake block is sent to all nearby players via packets
3. The client treats it as a real block, allowing collision
4. When the player moves, the fake block is removed and updated
5. On undisguise, the original block is restored

### Performance Optimization

- **Efficient packet handling**: Only sends to players within render distance
- **Smart position updates**: Only updates when player actually moves blocks
- **Cleanup tasks**: Automatic resource cleanup every 5 minutes
- **Async safe**: All operations are thread-safe

### Edge Cases Handled

 Player disconnect while disguised 
 Server reload/restart 
 Player teleportation 
 Death while disguised 
 Chunk unload/reload 
 Multiple players stacking as blocks 
 External movement (knockback, etc.) 

## Debug Mode

Enable debug logging for troubleshooting:

```
/blockdisguise debug general true
/blockdisguise debug movement_tracking true
/blockdisguise debug disguise_system true
/blockdisguise debug packet_handling true
/blockdisguise debug collision_sync true
/blockdisguise debug performance true
```

Debug logs will appear in your server console with detailed information.

## Example Usage

### Basic Usage
1. Join the server (permission `blockdisguise.use` is granted by default)
2. Stand completely still for 5 seconds
3. Watch the countdown in your action bar: ` Standing still... 4s`
4. Transform into a block: ` Disguised as Stone`
5. Other players can now stand on you!
6. Move to undisguise: ` Undisguised`

### Admin Usage
```
/blockdisguise status # Check current statistics
/blockdisguise reload # After editing config.yml
/bd debug packet_handling true # Enable debug for packets
```

## Building From Source

**Requirements:**
- Java 21
- Gradle 8.13+

**Build Commands:**
```bash
# Clean build
./gradlew clean build

# Output: build/libs/BlockHunt-1.0.0.jar
```

**Windows:**
```cmd
gradlew.bat clean build
```

## Customization Ideas

### Hide and Seek Gamemode (Recommended Settings)
- Set `block_selection_mode: BLOCK_BELOW` to blend with environment!
- Set `undisguise_on_move: false` to allow moving while disguised
- Set `undisguise_on_look: false` to allow looking around while disguised
- Set `keep_on_damage: true` so seekers can attack disguised players
- Use specific worlds with `enabled_worlds: [hideandseek_world]`

### Stealth Mode
- Increase `stillness_duration: 10` for longer wait
- Disable action bar: `show_countdown: false`
- Custom block selection for environment matching

### Parkour Challenge
- Create courses where players must stand on disguised players
- Use `/blockdisguise toggle` to opt into being platforms

## Support

- **Issues**: Report bugs on GitHub
- **Questions**: Check the documentation first
- **Debug**: Enable debug logging before reporting issues

## License

This plugin follows professional development standards.

## Credits

- **LibsDisguises**: For the disguise system
- **ProtocolLib**: For packet manipulation
- **HiveMC**: Original inspiration
- **Paper Team**: For the excellent server software

## Version History

### v1.0.0 (2025-10-01)
- Initial release
- Real collision support using ProtocolLib
- Disguise system using LibsDisguises
- Full configuration system
- Comprehensive debug logging
- Action bar and chat messages
- Sound effects
- Per-world support
- Permission system

---

**Made with for the Minecraft community**

*Transform. Hide. Survive.* 


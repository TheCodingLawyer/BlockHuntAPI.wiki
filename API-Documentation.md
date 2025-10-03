# BlockHunt API Documentation

**Version:** 1.0.0 
**API Package:** `dev.ghost.blockhunt.api` 
**Dependencies:** ProtocolLib, LibsDisguises, Paper 1.21.x

---

## Table of Contents

1. [Overview](#overview)
2. [Complete Setup Guide](#complete-setup-guide)
3. [API Reference](#api-reference)
4. [Code Examples](#code-examples)
5. [Configuration](#configuration)
6. [Technical Details](#technical-details)
7. [Troubleshooting](#troubleshooting)
8. [Best Practices](#best-practices)

---

## Overview

BlockHunt provides a simple API to disguise players as blocks with **real collision mechanics**. Other players can physically stand on disguised players as if they were actual blocks.

### Key Features

- **Visual Disguise**: Using LibsDisguises (falling block entity)
- **Real Collision**: Using ProtocolLib (fake block packets)
- **Automatic Solid/Unsolid**: Based on player movement
- **Vanilla Compatible**: No client mods required
- **Simple API**: Just 2 main methods

### How It Works

1. Call `BlockHuntAPI.disguiseToBlock(player, Material.STONE)`
2. Player is visually disguised immediately
3. When player stands still for 5 seconds becomes SOLID (collision enabled)
4. When player moves becomes UNSOLID (collision disabled, disguise remains)
5. Call `BlockHuntAPI.undisguisePlayer(player)` to fully remove disguise

### Server Requirements

| Requirement | Version | Required |
|------------|---------|----------|
| Minecraft | 1.21.x | Yes |
| Server Software | Paper/Spigot | Yes |
| Java | 21 | Yes |
| ProtocolLib | 5.3.0+ | Yes |
| LibsDisguises | 10.0.44+ | Yes |

---

## Complete Setup Guide

To use the BlockHunt API in your plugin, you need to set up **both** your server and your development environment.

### Step 1: Server Setup (Runtime)

Install these **JAR files** in your server's `plugins/` folder:

```
server/
└── plugins/
 ├── ProtocolLib.jar (Download from SpigotMC)
 ├── LibsDisguises.jar (Download from SpigotMC)
 ├── BlockHunt-1.0.0.jar (Provided)
 └── YourPlugin.jar (Your custom plugin)
```

**Download Links:**
- **ProtocolLib**: https://www.spigotmc.org/resources/protocollib.1997/
- **LibsDisguises**: https://www.spigotmc.org/resources/libs-disguises-free.81/

---

### Step 2: IDE Setup (Development)

Add **BlockHunt JAR** (NOT source code) to your project:

#### Option A: Gradle (Recommended)

**1. Copy JAR to your project:**
```
YourProject/
├── src/
├── libs/
│ └── BlockHunt-1.0.0.jar
└── build.gradle.kts
```

**2. Add to your `build.gradle.kts`:**
```kotlin
plugins {
 id("java")
}

repositories {
 mavenCentral()
 maven("https://repo.papermc.io/repository/maven-public/")
}

dependencies {
 compileOnly("io.papermc.paper:paper-api:1.21.1-R0.1-SNAPSHOT")
 compileOnly(files("libs/BlockHunt-1.0.0.jar"))
}

java {
 toolchain {
 languageVersion.set(JavaLanguageVersion.of(21))
 }
}
```

**Why `compileOnly`?**
- You can use BlockHuntAPI in your code
- JAR won't be bundled with your plugin (server already has it)
- Cleaner build (smaller JAR)

#### Option B: Maven

**1. Install JAR to local Maven repository:**
```bash
mvn install:install-file \
 -Dfile=BlockHunt-1.0.0.jar \
 -DgroupId=dev.ghost \
 -DartifactId=blockhunt \
 -Dversion=1.0.0 \
 -Dpackaging=jar
```

**2. Add to your `pom.xml`:**
```xml
<dependencies>
 <dependency>
 <groupId>io.papermc.paper</groupId>
 <artifactId>paper-api</artifactId>
 <version>1.21.1-R0.1-SNAPSHOT</version>
 <scope>provided</scope>
 </dependency>
 
 <dependency>
 <groupId>dev.ghost</groupId>
 <artifactId>blockhunt</artifactId>
 <version>1.0.0</version>
 <scope>provided</scope>
 </dependency>
</dependencies>
```

#### Option C: IntelliJ Manual Setup

**1. Copy `BlockHunt-1.0.0.jar` to your project's `libs/` folder**

**2. In IntelliJ:**
- Right-click `BlockHunt-1.0.0.jar`
- Select "Add as Library..."
- Choose "Project Library"
- Click OK

**3. Configure scope:**
- Go to File Project Structure Modules
- Find BlockHunt library
- Set scope to "Provided" (not "Compile")

#### Why JAR and Not Source Code?

| JAR (Use This) | Source Code (Don't Use) |
|---------------|------------------------|
| Pre-compiled and ready | Must be compiled |
| Matches server runtime | Version sync issues |
| Clean dependency | Messy integration |
| Professional approach | Non-standard |

---

### Step 3: Plugin Dependency Declaration

Add to your `src/main/resources/plugin.yml`:

#### Option A: Hard Depend (RECOMMENDED)

```yaml
name: YourGamemode
version: 1.0.0
main: com.yourdomain.yourgamemode.Main
api-version: '1.21'

# Hard dependency - BlockHunt MUST be present
depend: [BlockHunt]
```

**Use this when:**
- Your plugin REQUIRES BlockHunt to function
- You're using the BlockHunt API
- You want guaranteed load order

**Benefits:**
- BlockHunt loads BEFORE your plugin (guaranteed)
- API is ready when your `onEnable()` runs
- Server won't load your plugin if BlockHunt is missing (safe failure)

**Load Order:**
```
Server starts
 Loads ProtocolLib
 Loads LibsDisguises
 Loads BlockHunt
 Loads YourPlugin (API ready here!)
```

#### Option B: Soft Depend (ADVANCED)

```yaml
name: YourGamemode
version: 1.0.0
main: com.yourdomain.yourgamemode.Main
api-version: '1.21'

# Soft dependency - BlockHunt is optional
softdepend: [BlockHunt]
```

**Use this when:**
- Your plugin can work WITHOUT BlockHunt
- You want to gracefully disable BlockHunt features if missing

**Requires checking in code:**
```java
@Override
public void onEnable() {
 if (getServer().getPluginManager().getPlugin("BlockHunt") == null) {
 getLogger().warning("BlockHunt not found! Disguise features disabled.");
 return;
 }
 // BlockHunt is available, safe to use API
}
```

**Recommendation:** Use `depend: [BlockHunt]` (hard dependency) since you're using the API.

---

### Step 4: Using the API

Now you can use BlockHuntAPI in your plugin:

```java
package com.yourdomain.yourgamemode;

import dev.ghost.blockhunt.api.BlockHuntAPI;
import org.bukkit.Material;
import org.bukkit.entity.Player;
import org.bukkit.plugin.java.JavaPlugin;

public class YourGamemode extends JavaPlugin {
 
 @Override
 public void onEnable() {
 // BlockHunt is guaranteed to be loaded (hard depend)
 getLogger().info("BlockHunt API ready to use!");
 }
 
 public void hidePlayer(Player player) {
 // You can use ANY block material
 boolean success = BlockHuntAPI.disguiseToBlock(player, Material.CRAFTING_TABLE);
 
 if (success) {
 player.sendMessage("You are now disguised!");
 player.sendMessage("Stand still for 5 seconds to become solid!");
 }
 }
 
 public void revealPlayer(Player player) {
 boolean success = BlockHuntAPI.undisguisePlayer(player);
 
 if (success) {
 player.sendMessage("Disguise removed!");
 }
 }
}
```

---

### Step 5: Build and Deploy

**Build your plugin:**

Gradle:
```bash
./gradlew build
# Output: build/libs/YourGamemode-1.0.0.jar
```

Maven:
```bash
mvn clean package
# Output: target/YourGamemode-1.0.0.jar
```

**Deploy to server:**
```
server/plugins/
├── ProtocolLib.jar
├── LibsDisguises.jar
├── BlockHunt-1.0.0.jar
└── YourGamemode-1.0.0.jar
```

Restart server or use `/reload confirm`

---

### Step 6: Verify

**Check console on startup:**
```
[ProtocolLib] Enabling ProtocolLib v5.3.0
[LibsDisguises] Enabling LibsDisguises v10.0.44
[BlockHunt] Enabling BlockHunt v1.0.0
 ProtocolLib hooked successfully
 Configuration loaded
 BlockHunt v1.0.0 Enabled!
 API available for other plugins
[YourGamemode] Enabling YourGamemode v1.0.0
[YourGamemode] BlockHunt API ready to use!
```

**Run `/plugins` command:**
```
Plugins (4): ProtocolLib, LibsDisguises, BlockHunt, YourGamemode
```
All should be **green**!

---

### Setup Checklist

Check ALL items:

**Server (Runtime):**
- [ ] Minecraft Server 1.21.x (Paper/Spigot)
- [ ] Java 21 installed
- [ ] ProtocolLib.jar in `plugins/` folder
- [ ] LibsDisguises.jar in `plugins/` folder
- [ ] BlockHunt-1.0.0.jar in `plugins/` folder
- [ ] Your plugin JAR in `plugins/` folder

**IDE (Development):**
- [ ] BlockHunt-1.0.0.jar added to project build path
- [ ] Dependency scope set to `compileOnly` / `provided`
- [ ] `depend: [BlockHunt]` in your plugin.yml
- [ ] Import statements working: `import dev.ghost.blockhunt.api.BlockHuntAPI;`

**Testing:**
- [ ] Run `/plugins` - see BlockHunt in green
- [ ] Your plugin loads AFTER BlockHunt
- [ ] No errors in console on startup
- [ ] API calls work (disguise/undisguise)
- [ ] Collision works (players can stand on disguised players)

---

## API Reference

### Class: `BlockHuntAPI`

**Package:** `dev.ghost.blockhunt.api.BlockHuntAPI`

All methods are `static` and thread-safe.

---

### Method: `disguiseToBlock`

Disguises a player as a specific block type.

```java
public static boolean disguiseToBlock(Player player, Material blockType)
```

**Parameters:**
- `player` - The player to disguise (must not be null)
- `blockType` - The block material to disguise as (must be a valid block)

**Returns:**
- `true` - Disguise successful
- `false` - Disguise failed (player null, invalid block, already disguised, etc.)

**Behavior:**
1. Player is visually disguised immediately
2. Player is NOT solid yet
3. When player stands still for 5 seconds becomes solid
4. When player moves loses solid but keeps disguise

**Example:**
```java
// Disguise as stone
boolean success = BlockHuntAPI.disguiseToBlock(player, Material.STONE);

if (success) {
 player.sendMessage("You are now disguised!");
}
```

**Valid Block Types:**
```java
Material.STONE
Material.CRAFTING_TABLE
Material.FURNACE
Material.BARREL
Material.OAK_PLANKS
Material.DIAMOND_BLOCK
// ... any solid block material
```

**Invalid Block Types:**
```java
Material.AIR // Not a block
Material.DIAMOND // Not a block (it's an item)
Material.STICK // Not a block
null // Null is invalid
```

**Throws:**
- `IllegalStateException` - If BlockHunt plugin is not loaded

---

### Method: `undisguisePlayer`

Removes disguise and collision from a player.

```java
public static boolean undisguisePlayer(Player player)
```

**Parameters:**
- `player` - The player to undisguise (must not be null)

**Returns:**
- `true` - Player was disguised and is now undisguised
- `false` - Player was not disguised (nothing to do)

**Behavior:**
1. Removes visual disguise
2. Removes collision (fake block)
3. Player returns to normal

**Example:**
```java
boolean success = BlockHuntAPI.undisguisePlayer(player);

if (success) {
 player.sendMessage("Disguise removed!");
}
```

**Throws:**
- `IllegalStateException` - If BlockHunt plugin is not loaded

---

### Method: `isDisguised`

Checks if a player is currently disguised.

```java
public static boolean isDisguised(Player player)
```

**Parameters:**
- `player` - The player to check

**Returns:**
- `true` - Player is disguised
- `false` - Player is not disguised or player is null

**Example:**
```java
if (BlockHuntAPI.isDisguised(player)) {
 player.sendMessage("You are currently disguised!");
}
```

---

### Method: `getDisguisedBlock`

Gets the block type a player is disguised as.

```java
public static Material getDisguisedBlock(Player player)
```

**Parameters:**
- `player` - The player to check

**Returns:**
- `Material` - The block material the player is disguised as
- `null` - Player is not disguised or player is null

**Example:**
```java
Material block = BlockHuntAPI.getDisguisedBlock(player);

if (block != null) {
 player.sendMessage("You are disguised as: " + block.name());
}
```

---

### Method: `hasCollision`

Checks if a player currently has collision enabled (is a solid block).

```java
public static boolean hasCollision(Player player)
```

**Parameters:**
- `player` - The player to check

**Returns:**
- `true` - Player has collision (is solid, others can stand on them)
- `false` - Player does not have collision or is not disguised

**Example:**
```java
if (BlockHuntAPI.hasCollision(player)) {
 player.sendMessage("You are SOLID! Other players can stand on you.");
} else if (BlockHuntAPI.isDisguised(player)) {
 player.sendMessage("Stand still for 5 seconds to become solid!");
}
```

---

## Code Examples

### Example 1: Basic Hide and Seek

```java
import dev.ghost.blockhunt.api.BlockHuntAPI;
import org.bukkit.Material;
import org.bukkit.entity.Player;
import org.bukkit.plugin.java.JavaPlugin;

public class HideAndSeek extends JavaPlugin {
 
 // Start game - disguise hiders
 public void startGame(Player hider) {
 Material blockType = Material.BARREL;
 
 if (BlockHuntAPI.disguiseToBlock(hider, blockType)) {
 hider.sendMessage("You are now hiding!");
 hider.sendMessage("Stand still for 5 seconds to become a solid block!");
 }
 }
 
 // End game - undisguise everyone
 public void endGame(Player hider) {
 if (BlockHuntAPI.undisguisePlayer(hider)) {
 hider.sendMessage("Game over! You are visible again.");
 }
 }
 
 // Check if well hidden
 public boolean isWellHidden(Player hider) {
 return BlockHuntAPI.isDisguised(hider) && BlockHuntAPI.hasCollision(hider);
 }
}
```

### Example 2: Dynamic Block Selection

```java
import dev.ghost.blockhunt.api.BlockHuntAPI;
import org.bukkit.Material;
import org.bukkit.block.Block;
import org.bukkit.entity.Player;

public class SmartHiding {
 
 // Disguise as block player is standing on
 public void disguiseAsGroundBlock(Player player) {
 Block blockBelow = player.getLocation().subtract(0, 1, 0).getBlock();
 Material groundType = blockBelow.getType();
 
 if (groundType.isSolid()) {
 BlockHuntAPI.disguiseToBlock(player, groundType);
 player.sendMessage("Disguised as " + groundType.name() + "!");
 } else {
 // Fallback to stone if standing on air/water
 BlockHuntAPI.disguiseToBlock(player, Material.STONE);
 }
 }
}
```

### Example 3: Random Block Selection

```java
import dev.ghost.blockhunt.api.BlockHuntAPI;
import org.bukkit.Material;
import org.bukkit.entity.Player;
import java.util.Random;

public class RandomDisguise {
 
 private static final Material[] BLOCKS = {
 Material.STONE,
 Material.OAK_PLANKS,
 Material.COBBLESTONE,
 Material.BRICKS,
 Material.CRAFTING_TABLE,
 Material.FURNACE,
 Material.BARREL
 };
 
 private static final Random random = new Random();
 
 public void disguiseRandom(Player player) {
 Material randomBlock = BLOCKS[random.nextInt(BLOCKS.length)];
 
 if (BlockHuntAPI.disguiseToBlock(player, randomBlock)) {
 player.sendMessage("You are now a " + randomBlock.name() + "!");
 }
 }
}
```

### Example 4: Status Checking

```java
import dev.ghost.blockhunt.api.BlockHuntAPI;
import org.bukkit.Material;
import org.bukkit.entity.Player;

public class DisguiseStatus {
 
 public void showStatus(Player player) {
 if (!BlockHuntAPI.isDisguised(player)) {
 player.sendMessage("You are not disguised.");
 return;
 }
 
 Material block = BlockHuntAPI.getDisguisedBlock(player);
 boolean solid = BlockHuntAPI.hasCollision(player);
 
 player.sendMessage("===== Disguise Status =====");
 player.sendMessage("Block Type: " + block.name());
 
 if (solid) {
 player.sendMessage("Status: SOLID (others can stand on you)");
 } else {
 player.sendMessage("Status: NOT SOLID (stand still for 5 seconds)");
 }
 
 player.sendMessage("===========================");
 }
}
```

### Example 5: Event-Based Disguising

```java
import dev.ghost.blockhunt.api.BlockHuntAPI;
import org.bukkit.Material;
import org.bukkit.entity.Player;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.event.player.PlayerToggleSneakEvent;
import org.bukkit.event.entity.EntityDamageByEntityEvent;

public class DisguiseEvents implements Listener {
 
 // Sneak to disguise
 @EventHandler
 public void onSneak(PlayerToggleSneakEvent event) {
 Player player = event.getPlayer();
 
 if (event.isSneaking() && !BlockHuntAPI.isDisguised(player)) {
 BlockHuntAPI.disguiseToBlock(player, Material.STONE);
 player.sendMessage("Sneaking... you are now disguised!");
 }
 }
 
 // Undisguise when taking damage
 @EventHandler
 public void onDamage(EntityDamageByEntityEvent event) {
 if (event.getEntity() instanceof Player) {
 Player player = (Player) event.getEntity();
 
 if (BlockHuntAPI.isDisguised(player)) {
 BlockHuntAPI.undisguisePlayer(player);
 player.sendMessage("You took damage and lost your disguise!");
 }
 }
 }
}
```

### Example 6: Complete Gamemode Integration

```java
import dev.ghost.blockhunt.api.BlockHuntAPI;
import org.bukkit.Material;
import org.bukkit.entity.Player;
import org.bukkit.plugin.java.JavaPlugin;
import org.bukkit.scheduler.BukkitRunnable;
import java.util.*;

public class PropHunt extends JavaPlugin {
 
 private Map<UUID, Boolean> hiders = new HashMap<>();
 private boolean gameRunning = false;
 
 // Start game
 public void startPropHunt(List<Player> hiderPlayers) {
 gameRunning = true;
 
 Material[] props = {
 Material.BARREL, Material.CRAFTING_TABLE,
 Material.FURNACE, Material.CHEST
 };
 
 Random random = new Random();
 
 for (Player hider : hiderPlayers) {
 Material prop = props[random.nextInt(props.length)];
 
 if (BlockHuntAPI.disguiseToBlock(hider, prop)) {
 hiders.put(hider.getUniqueId(), true);
 hider.sendMessage("=======================");
 hider.sendMessage("PROP HUNT");
 hider.sendMessage("You are: " + prop.name());
 hider.sendMessage("Stand still to become solid!");
 hider.sendMessage("=======================");
 }
 }
 
 startStatusUpdater();
 }
 
 // Update status periodically
 private void startStatusUpdater() {
 new BukkitRunnable() {
 @Override
 public void run() {
 if (!gameRunning) {
 cancel();
 return;
 }
 
 for (UUID uuid : hiders.keySet()) {
 Player player = getServer().getPlayer(uuid);
 if (player != null && player.isOnline()) {
 updatePlayerActionBar(player);
 }
 }
 }
 }.runTaskTimer(this, 0L, 20L);
 }
 
 // Update action bar
 private void updatePlayerActionBar(Player player) {
 if (BlockHuntAPI.isDisguised(player)) {
 Material block = BlockHuntAPI.getDisguisedBlock(player);
 boolean solid = BlockHuntAPI.hasCollision(player);
 
 String status = solid ? "SOLID" : "STAND STILL";
 player.sendActionBar("Disguised as: " + block.name() + " | " + status);
 }
 }
 
 // End game
 public void endGame() {
 gameRunning = false;
 
 for (UUID uuid : hiders.keySet()) {
 Player player = getServer().getPlayer(uuid);
 if (player != null) {
 BlockHuntAPI.undisguisePlayer(player);
 player.sendMessage("GAME OVER!");
 }
 }
 
 hiders.clear();
 }
 
 // Player found
 public void playerFound(Player hider) {
 BlockHuntAPI.undisguisePlayer(hider);
 hiders.remove(hider.getUniqueId());
 hider.sendMessage("You were found!");
 }
}
```

---

## Configuration

BlockHunt has a configuration file that affects API behavior.

**Location:** `plugins/BlockHunt/config.yml`

### Key Settings for API Users

```yaml
general:
 stillness_duration: 5 # Seconds to stand still before becoming solid
 packet_send_distance: 64 # Distance to send collision packets

disguise:
 undisguise_on_move: false # Should movement remove disguise?
 undisguise_on_look: false # Should looking around remove disguise?
 keep_on_damage: false # Keep disguise when taking damage?

sounds:
 enabled: true # Play sounds when disguising/undisguising
```

### Recommended Settings for API Usage

```yaml
disguise:
 undisguise_on_move: false # Let YOUR code control undisguise
 undisguise_on_look: false # Let YOUR code control undisguise
 keep_on_damage: false # Or true, depending on your gamemode
```

---

## Technical Details

### Architecture

```
Your Plugin
 ↓ (calls)
BlockHuntAPI
 ↓ (uses)
+------------------+------------------+
| LibsDisguises | ProtocolLib |
| (Visual) | (Collision) |
+------------------+------------------+
```

### Disguise Process

1. **You call:** `BlockHuntAPI.disguiseToBlock(player, Material.STONE)`

2. **BlockHunt does:**
 - Uses LibsDisguises to create falling block entity
 - Player appears as a block visually
 - Starts monitoring player movement

3. **Player stands still for 5 seconds:**
 - ProtocolLib sends fake block packets to nearby players
 - Other players' clients now see a "real" block
 - Collision is enabled (players can stand on the block)

4. **Player moves:**
 - Fake block packets are removed
 - Collision is disabled
 - Visual disguise remains
 - (If player stands still again, collision returns)

5. **You call:** `BlockHuntAPI.undisguisePlayer(player)`
 - Visual disguise removed
 - Fake blocks removed
 - Player returns to normal

### Why This Works

- **LibsDisguises** handles the visual transformation
- **ProtocolLib** manipulates packets to create fake blocks
- **Fake blocks** are client-side only (not in server world)
- **Vanilla clients** see and collide with fake blocks
- **No client mods** required

### Thread Safety

All API methods are thread-safe and can be called from async tasks, but the actual operations will be executed on the main thread.

---

## Troubleshooting

### Issue: API throws `IllegalStateException`

**Error:** `BlockHunt plugin not initialized!`

**Cause:** BlockHunt plugin hasn't loaded yet

**Solution:**
```yaml
# In your plugin.yml, add:
depend: [BlockHunt]
```

This ensures BlockHunt loads BEFORE your plugin.

---

### Issue: `disguiseToBlock()` returns `false`

**Possible Causes:**

1. **Player is null**
 ```java
 if (player == null) return; // Check before calling
 ```

2. **Block type is invalid**
 ```java
 if (!blockType.isBlock()) return; // Validate first
 ```

3. **Player already disguised**
 ```java
 if (BlockHuntAPI.isDisguised(player)) {
 BlockHuntAPI.undisguisePlayer(player); // Undisguise first
 }
 BlockHuntAPI.disguiseToBlock(player, material);
 ```

4. **LibsDisguises not installed**
 - Check console for errors
 - Install LibsDisguises plugin

---

### Issue: Visual disguise works but no collision

**Symptoms:** Player looks like a block but others fall through

**Causes & Solutions:**

1. **ProtocolLib not installed**
 - Check `/plugins` for ProtocolLib
 - Install ProtocolLib v5.3.0+

2. **Player hasn't stood still**
 - Player must stand still for 5 seconds
 - Check with: `BlockHuntAPI.hasCollision(player)`

3. **Player is moving**
 - Movement removes collision (by design)
 - Tell player to stand still

---

### Issue: Disguise removes on movement

**Cause:** BlockHunt config has `undisguise_on_move: true`

**Solution:** Edit `plugins/BlockHunt/config.yml`:
```yaml
disguise:
 undisguise_on_move: false
```

Then run: `/blockdisguise reload`

---

### Debug Logging

Enable detailed logging to troubleshoot:

```
/blockdisguise debug general true
/blockdisguise debug disguise_system true
/blockdisguise debug packet_handling true
/blockdisguise debug collision_sync true
```

Check server console for detailed information.

---

## Best Practices

### 1. Always Check Return Values

```java
// Good
if (BlockHuntAPI.disguiseToBlock(player, Material.STONE)) {
 player.sendMessage("Disguised!");
} else {
 player.sendMessage("Failed to disguise!");
}

// Bad
BlockHuntAPI.disguiseToBlock(player, Material.STONE);
// Doesn't check if it worked
```

### 2. Validate Before Disguising

```java
// Good
public void disguise(Player player, Material block) {
 if (player == null || !player.isOnline()) return;
 if (!block.isBlock() || !block.isSolid()) return;
 
 BlockHuntAPI.disguiseToBlock(player, block);
}
```

### 3. Clean Up on Plugin Disable

```java
// Good
@Override
public void onDisable() {
 // Undisguise all your players
 for (Player player : trackedPlayers) {
 BlockHuntAPI.undisguisePlayer(player);
 }
}
```

### 4. Handle Player Disconnect

```java
// Good
@EventHandler
public void onQuit(PlayerQuitEvent event) {
 Player player = event.getPlayer();
 if (BlockHuntAPI.isDisguised(player)) {
 BlockHuntAPI.undisguisePlayer(player);
 }
}
```

### 5. Use Appropriate Block Types

```java
// Good - Solid, recognizable blocks
Material.STONE
Material.CRAFTING_TABLE
Material.FURNACE
Material.BARREL

// Avoid - Weird or problematic blocks
Material.AIR // Not a block
Material.WATER // Liquid
Material.FIRE // Problematic
Material.BEDROCK // Confusing
```

### 6. Provide User Feedback

```java
// Good
if (BlockHuntAPI.disguiseToBlock(player, Material.BARREL)) {
 player.sendMessage("Disguised as BARREL");
 player.sendMessage("Stand still for 5 seconds to become solid!");
 player.playSound(player.getLocation(), Sound.BLOCK_STONE_PLACE, 1f, 1f);
}
```

### 7. Check Collision Status

```java
// Good - Inform players about their status
public void updateStatus(Player player) {
 if (!BlockHuntAPI.isDisguised(player)) return;
 
 if (BlockHuntAPI.hasCollision(player)) {
 player.sendActionBar("SOLID - Others can stand on you");
 } else {
 player.sendActionBar("Stand still to become solid");
 }
}
```

---

## API Guarantees

### What BlockHunt Guarantees

- **Visual Disguise**: Will always work if LibsDisguises is installed
- **Collision**: Will always work if ProtocolLib is installed
- **Thread Safety**: All API methods are thread-safe
- **Performance**: Optimized packet handling (only nearby players)
- **Cleanup**: Automatic cleanup on player disconnect
- **Compatibility**: Works with vanilla Minecraft clients

### What BlockHunt Does NOT Guarantee

- **Perfect Collision**: Minecraft client-side limitations may cause rare edge cases
- **Instant Solid**: Player must stand still for configured duration (default 5s)
- **Permanent Solid**: Movement removes collision (by design)

---

## Version History

### v1.0.0 (Current)
- Initial API release
- LibsDisguises integration
- ProtocolLib collision system
- Automatic solid/unsolid behavior
- Complete public API

---

**Last Updated:** 2024-10-03 
**API Stability:** Stable 
**Minecraft Version:** 1.21.x

---

Made for the Minecraft community


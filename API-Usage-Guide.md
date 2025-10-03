# BlockHunt API Usage Guide

This guide explains **exactly** how to use BlockHunt as a dependency in your own plugin.

## Quick Overview

**What you're getting:**
- Visual block disguises (using LibsDisguises)
- Real collision mechanics (using ProtocolLib)
- Simple API with just 2 main methods
- Automatic solid/unsolid behavior

**What you need to do:**
1. Install plugins on server (runtime)
2. Add BlockHunt JAR to your IDE (development)
3. Add `depend:` to your plugin.yml
4. Use the API in your code

---

## Complete Setup - 10000% Guarantee

To guarantee the API works, follow **ALL** steps below:

### 1⃣ **Server Setup (Runtime)** - What Goes on Your Minecraft Server

Install these **JAR files** in your server's `plugins/` folder:

```
minecraft-server/
 plugins/
 ProtocolLib.jar Required (v5.3.0+)
 LibsDisguises.jar Required (v10.0.44+)
 BlockHunt-1.0.0.jar Provided to you
 YourGamemode.jar Your plugin
```

**Download Links:**
- **ProtocolLib**: https://www.spigotmc.org/resources/protocollib.1997/
- **LibsDisguises**: https://www.spigotmc.org/resources/libs-disguises-free.81/

**Why?** The server needs BlockHunt running for the API to work at runtime.

---

### 2⃣ **IDE Setup (Development)** - What Goes in IntelliJ/Eclipse

Add **BlockHunt JAR** (NOT source code) to your project:

#### **Option A: Gradle (Recommended)**

**Step 1:** Create a `libs/` folder in your project:
```
YourProject/
 src/
 main/
 java/
 libs/
 BlockHunt-1.0.0.jar Copy JAR here
 build.gradle.kts
 settings.gradle.kts
```

**Step 2:** Add to your `build.gradle.kts`:
```kotlin
plugins {
 id("java")
}

repositories {
 mavenCentral()
 
 // Paper API
 maven("https://repo.papermc.io/repository/maven-public/")
}

dependencies {
 // Your main dependencies
 compileOnly("io.papermc.paper:paper-api:1.21.1-R0.1-SNAPSHOT")
 
 // BlockHunt API - compileOnly means it's on server at runtime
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

---

#### **Option B: Maven**

**Step 1:** Install BlockHunt JAR to local Maven repository:
```bash
mvn install:install-file \
 -Dfile=BlockHunt-1.0.0.jar \
 -DgroupId=dev.ghost \
 -DartifactId=blockhunt \
 -Dversion=1.0.0 \
 -Dpackaging=jar
```

**Step 2:** Add to your `pom.xml`:
```xml
<dependencies>
 <!-- Paper API -->
 <dependency>
 <groupId>io.papermc.paper</groupId>
 <artifactId>paper-api</artifactId>
 <version>1.21.1-R0.1-SNAPSHOT</version>
 <scope>provided</scope>
 </dependency>
 
 <!-- BlockHunt API -->
 <dependency>
 <groupId>dev.ghost</groupId>
 <artifactId>blockhunt</artifactId>
 <version>1.0.0</version>
 <scope>provided</scope>
 </dependency>
</dependencies>
```

---

#### **Option C: IntelliJ Manual Setup**

**Step 1:** Copy `BlockHunt-1.0.0.jar` to your project's `libs/` folder

**Step 2:** In IntelliJ:
1. Right-click `BlockHunt-1.0.0.jar`
2. Select **"Add as Library..."**
3. Choose **"Project Library"**
4. Click **OK**

**Step 3:** Configure scope:
1. Go to **File Project Structure Modules**
2. Find **BlockHunt** library
3. Set scope to **"Provided"** (not "Compile")

**Why Provided?**
- Available during compilation
- Not packaged into your plugin JAR
- Server provides it at runtime

---

#### ** Why JAR and Not Source Code?**

| JAR ( Use This) | Source Code ( Don't Use) |
|------------------|---------------------------|
| Pre-compiled and ready | Must be compiled |
| Matches server runtime | Version sync issues |
| Clean dependency | Messy integration |
| Smaller project size | Bloated project |
| Professional approach | Non-standard |

**Answer:** Always use the JAR file, not source code!

---

### 3⃣ **Plugin Dependency Declaration**

Add to your `src/main/resources/plugin.yml`:

#### **Option A: Hard Depend ( RECOMMENDED)**

```yaml
name: YourGamemode
version: 1.0.0
main: com.yourdomain.yourgamemode.Main
api-version: '1.21'
authors: [YourName]
description: Your custom gamemode using BlockHunt API

# Hard dependency - BlockHunt MUST be present
depend: [BlockHunt]
```

** Use this when:**
- Your plugin REQUIRES BlockHunt to function
- You're using the BlockHunt API
- You want guaranteed load order

** Benefits:**
- BlockHunt loads BEFORE your plugin (guaranteed)
- API is ready when your `onEnable()` runs
- Server won't load your plugin if BlockHunt is missing (safe failure)

** Behavior:**
```
Server starts
 Loads ProtocolLib
 Loads LibsDisguises
 Loads BlockHunt
 Loads YourPlugin API ready here!
```

---

#### **Option B: Soft Depend ( ADVANCED)**

```yaml
name: YourGamemode
version: 1.0.0
main: com.yourdomain.yourgamemode.Main
api-version: '1.21'

# Soft dependency - BlockHunt is optional
softdepend: [BlockHunt]
```

** Use this when:**
- Your plugin can work WITHOUT BlockHunt
- You want to gracefully disable BlockHunt features if missing
- You're an advanced developer

** Requires additional code:**
```java
public class YourPlugin extends JavaPlugin {
 
 private boolean blockHuntAvailable = false;
 
 @Override
 public void onEnable() {
 // Check if BlockHunt is available
 if (getServer().getPluginManager().getPlugin("BlockHunt") != null) {
 blockHuntAvailable = true;
 getLogger().info("BlockHunt found! Disguise features enabled.");
 } else {
 getLogger().warning("BlockHunt not found! Disguise features disabled.");
 }
 }
 
 public void disguisePlayer(Player player) {
 if (!blockHuntAvailable) {
 player.sendMessage("Disguise features not available!");
 return;
 }
 
 BlockHuntAPI.disguiseToBlock(player, Material.STONE);
 }
}
```

---

#### ** Our Recommendation**

**Use `depend: [BlockHunt]`** (hard dependency) because:
- Simpler code (no availability checks needed)
- Guaranteed API access
- Clear error message if BlockHunt missing
- Best practice for API usage

**Don't use `depend: [ProtocolLib, LibsDisguises]`** directly because:
- BlockHunt already depends on them
- Your plugin only needs to depend on BlockHunt
- Cleaner dependency chain

---

### 4⃣ **Using the API in Your Code**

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
 getLogger().info("Starting custom gamemode...");
 }
 
 // Example: Disguise a player
 public void hidePlayer(Player player) {
 // You can use ANY block material you want
 Material blockType = Material.CRAFTING_TABLE;
 
 boolean success = BlockHuntAPI.disguiseToBlock(player, blockType);
 
 if (success) {
 player.sendMessage("§aYou are now disguised!");
 player.sendMessage("§eStand still for 5 seconds to become solid!");
 } else {
 player.sendMessage("§cFailed to disguise!");
 }
 }
 
 // Example: Undisguise a player
 public void revealPlayer(Player player) {
 boolean success = BlockHuntAPI.undisguisePlayer(player);
 
 if (success) {
 player.sendMessage("§cDisguise removed!");
 }
 }
 
 // Example: Check status
 public void checkPlayerStatus(Player player) {
 if (BlockHuntAPI.isDisguised(player)) {
 Material block = BlockHuntAPI.getDisguisedBlock(player);
 boolean solid = BlockHuntAPI.hasCollision(player);
 
 player.sendMessage("§eYou are disguised as: §f" + block.name());
 
 if (solid) {
 player.sendMessage("§a You are SOLID (others can stand on you)");
 } else {
 player.sendMessage("§e Stand still to become solid");
 }
 } else {
 player.sendMessage("§7You are not disguised");
 }
 }
}
```

---

### 5⃣ **Build Your Plugin**

**Gradle:**
```bash
./gradlew build
# Output: build/libs/YourGamemode-1.0.0.jar
```

**Maven:**
```bash
mvn clean package
# Output: target/YourGamemode-1.0.0.jar
```

---

### 6⃣ **Deploy to Server**

Copy your built JAR to the server:

```
server/plugins/
 ProtocolLib.jar Already there
 LibsDisguises.jar Already there
 BlockHunt-1.0.0.jar Already there
 YourGamemode-1.0.0.jar Copy your plugin here
```

Restart server or use `/reload confirm`

---

### 7⃣ **Verify Everything Works**

**Check console on startup:**
```
[ProtocolLib] Enabling ProtocolLib v5.3.0
[LibsDisguises] Enabling LibsDisguises v10.0.44
[BlockHunt] Enabling BlockHunt v1.0.0
 BlockHunt - Initializing...
 ProtocolLib hooked successfully
 Configuration loaded
 ...
 BlockHunt v1.0.0 Enabled!
 API available for other plugins
[YourGamemode] Enabling YourGamemode v1.0.0
[YourGamemode] BlockHunt API ready to use!
[YourGamemode] Starting custom gamemode...
```

**Run `/plugins` command:**
```
Plugins (4): ProtocolLib, LibsDisguises, BlockHunt, YourGamemode
```
All should be **green**!

---

## Complete Setup Checklist

Check ALL items for 10000% guarantee:

### **Server (Runtime):**
- [ ] Minecraft 1.21.x (Paper or Spigot)
- [ ] Java 21 installed
- [ ] `ProtocolLib.jar` in plugins folder
- [ ] `LibsDisguises.jar` in plugins folder
- [ ] `BlockHunt-1.0.0.jar` in plugins folder
- [ ] Your plugin JAR in plugins folder

### **IDE (Development):**
- [ ] `BlockHunt-1.0.0.jar` added to project
- [ ] Dependency scope set to `compileOnly` / `provided`
- [ ] `depend: [BlockHunt]` in your plugin.yml
- [ ] Import working: `import dev.ghost.blockhunt.api.BlockHuntAPI;`
- [ ] No compilation errors

### **Testing:**
- [ ] Server starts without errors
- [ ] `/plugins` shows all plugins in green
- [ ] Your plugin loads AFTER BlockHunt
- [ ] API calls work (disguise/undisguise)
- [ ] Collision works (players can stand on disguised players)

---

## Will It Work 10000%?

### **YES** - If ALL checklist items above are complete:

| Component | Status | Why It Matters |
|-----------|--------|----------------|
| Paper/Spigot 1.21.x | | API designed for this version |
| Java 21 | | Required by Paper 1.21.x |
| ProtocolLib installed | | Handles collision packets |
| LibsDisguises installed | | Handles visual disguises |
| BlockHunt on server | | Provides the API |
| BlockHunt in IDE | | Compile-time access |
| `depend: [BlockHunt]` | | Correct load order |
| Use API correctly | | See code examples |

**Result:** **10000% GUARANTEED TO WORK!**

### **NO** - Common Mistakes:

| Mistake | What Happens | Solution |
|---------|--------------|----------|
| Missing ProtocolLib | Collision doesn't work | Install ProtocolLib |
| Missing LibsDisguises | Visual disguise fails | Install LibsDisguises |
| BlockHunt not on server | Plugin won't load | Install BlockHunt JAR |
| No `depend:` in plugin.yml | Load order wrong, crash | Add `depend: [BlockHunt]` |
| BlockHunt not in IDE | Compile errors | Add JAR to build path |
| Wrong Minecraft version | Incompatibility | Use 1.21.x |
| Wrong Java version | Won't compile/run | Use Java 21 |

**Solution:** Follow the checklist above step by step!

## API Usage Examples

### Basic Usage

```java
import dev.ghost.blockhunt.api.BlockHuntAPI;
import org.bukkit.Material;
import org.bukkit.entity.Player;

public class YourPlugin extends JavaPlugin {
 
 @Override
 public void onEnable() {
 // API is ready to use after BlockHunt loads
 }
 
 // Example: Disguise player as crafting table
 public void disguisePlayerExample(Player player) {
 boolean success = BlockHuntAPI.disguiseToBlock(player, Material.CRAFTING_TABLE);
 
 if (success) {
 player.sendMessage("You are now a crafting table!");
 // Player will become solid when they stand still for 5 seconds
 // Player will lose collision when they move (but keep disguise)
 }
 }
 
 // Example: Undisguise player
 public void undisguisePlayerExample(Player player) {
 boolean success = BlockHuntAPI.undisguisePlayer(player);
 
 if (success) {
 player.sendMessage("You are no longer disguised!");
 }
 }
 
 // Example: Check if player is disguised
 public void checkDisguiseExample(Player player) {
 if (BlockHuntAPI.isDisguised(player)) {
 Material block = BlockHuntAPI.getDisguisedBlock(player);
 player.sendMessage("You are disguised as: " + block.name());
 
 if (BlockHuntAPI.hasCollision(player)) {
 player.sendMessage("You are currently SOLID!");
 } else {
 player.sendMessage("You are NOT solid (stand still for 5 seconds)");
 }
 }
 }
}
```

## API Methods

### `BlockHuntAPI.disguiseToBlock(Player, Material)`

Disguises a player as a specific block type.

**Parameters:**
- `player` - The player to disguise
- `blockType` - The block material to disguise as (e.g., `Material.CRAFTING_TABLE`)

**Returns:** `boolean`
- `true` if successful
- `false` if failed (player null, invalid block type, etc.)

**Behavior:**
- Player becomes visually disguised immediately
- When player **stands still for 5 seconds** becomes SOLID (collision enabled)
- When player **moves** loses collision but KEEPS disguise
- Other players can stand on them when solid

**Example:**
```java
// Disguise as crafting table
BlockHuntAPI.disguiseToBlock(player, Material.CRAFTING_TABLE);

// Disguise as stone
BlockHuntAPI.disguiseToBlock(player, Material.STONE);

// Disguise as oak planks
BlockHuntAPI.disguiseToBlock(player, Material.OAK_PLANKS);
```

---

### `BlockHuntAPI.undisguisePlayer(Player)`

Removes disguise and collision from a player.

**Parameters:**
- `player` - The player to undisguise

**Returns:** `boolean`
- `true` if successful
- `false` if player wasn't disguised

**Example:**
```java
BlockHuntAPI.undisguisePlayer(player);
```

---

### `BlockHuntAPI.isDisguised(Player)`

Checks if a player is currently disguised.

**Parameters:**
- `player` - The player to check

**Returns:** `boolean`
- `true` if player is disguised
- `false` if not disguised

**Example:**
```java
if (BlockHuntAPI.isDisguised(player)) {
 player.sendMessage("You are disguised!");
}
```

---

### `BlockHuntAPI.getDisguisedBlock(Player)`

Gets the block type a player is disguised as.

**Parameters:**
- `player` - The player to check

**Returns:** `Material`
- The block material, or `null` if not disguised

**Example:**
```java
Material block = BlockHuntAPI.getDisguisedBlock(player);
if (block != null) {
 player.sendMessage("You are: " + block.name());
}
```

---

### `BlockHuntAPI.hasCollision(Player)`

Checks if a player currently has collision enabled (is a solid block).

**Parameters:**
- `player` - The player to check

**Returns:** `boolean`
- `true` if player is solid (has collision)
- `false` if not solid

**Example:**
```java
if (BlockHuntAPI.hasCollision(player)) {
 player.sendMessage("You are SOLID - other players can stand on you!");
} else {
 player.sendMessage("Stand still for 5 seconds to become solid!");
}
```

## Complete Example: Hide and Seek Game

```java
import dev.ghost.blockhunt.api.BlockHuntAPI;
import org.bukkit.Material;
import org.bukkit.entity.Player;
import org.bukkit.plugin.java.JavaPlugin;

public class HideAndSeekGame extends JavaPlugin {
 
 // When game starts, disguise all hiders
 public void startGame(List<Player> hiders) {
 for (Player hider : hiders) {
 // Disguise as random block
 Material[] blocks = {
 Material.STONE,
 Material.OAK_PLANKS,
 Material.COBBLESTONE,
 Material.BRICKS
 };
 
 Material randomBlock = blocks[new Random().nextInt(blocks.length)];
 BlockHuntAPI.disguiseToBlock(hider, randomBlock);
 
 hider.sendMessage("§aYou are now hiding as " + randomBlock.name() + "!");
 hider.sendMessage("§eStand still for 5 seconds to become solid!");
 }
 }
 
 // When game ends, undisguise everyone
 public void endGame(List<Player> players) {
 for (Player player : players) {
 if (BlockHuntAPI.isDisguised(player)) {
 BlockHuntAPI.undisguisePlayer(player);
 player.sendMessage("§cGame over! You are no longer disguised.");
 }
 }
 }
 
 // Check if hider is well-hidden
 public boolean isWellHidden(Player hider) {
 return BlockHuntAPI.isDisguised(hider) && BlockHuntAPI.hasCollision(hider);
 }
}
```

## Configuration

The BlockHunt plugin still reads from its `config.yml`. Key settings that affect API behavior:

```yaml
general:
 stillness_duration: 5 # Seconds to stand still before becoming solid

disguise:
 # These settings apply to auto-disguise, not API calls
 undisguise_on_move: false # Recommended: false for API usage
 undisguise_on_look: false # Recommended: false for API usage
 keep_on_damage: false # Set true if you want damage to not undisguise
```

## Technical Details

### How It Works

1. **Disguise Phase**: Player is visually disguised using LibsDisguises
2. **Stillness Check**: Plugin monitors if player stands still for 5 seconds
3. **Collision Phase**: Fake block packets are sent using ProtocolLib
4. **Movement Detection**: When player moves, fake block is removed but disguise remains
5. **Undisguise**: Both visual disguise and fake block are removed

### Requirements

Your server MUST have:
- **Paper/Spigot 1.21.x**
- **Java 21**
- **ProtocolLib** installed
- **LibsDisguises** installed
- **BlockHunt** installed

### Thread Safety

All API methods are thread-safe and can be called from async tasks, but the actual operations will be executed on the main thread.

## Error Handling

```java
try {
 boolean success = BlockHuntAPI.disguiseToBlock(player, Material.STONE);
 if (!success) {
 plugin.getLogger().warning("Failed to disguise player: " + player.getName());
 }
} catch (IllegalStateException e) {
 plugin.getLogger().severe("BlockHunt plugin not loaded!");
}
```

## Notes

- **Stand Still = Solid**: Players must stand completely still for 5 seconds (configurable) to become solid blocks
- **Movement = Not Solid**: When players move, they lose collision but keep the disguise
- **Manual Undisguise**: You can undisguise at any time using the API
- **No Client Mods**: Everything works with vanilla Minecraft clients!

## Support

If you encounter issues:
1. Check that all dependencies are installed
2. Enable debug logging in BlockHunt's config.yml
3. Check console for error messages
4. Verify BlockHunt is loading before your plugin (use `depend:` in plugin.yml)

---

**Made with for the Minecraft community**


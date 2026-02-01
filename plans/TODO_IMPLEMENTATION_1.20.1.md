# VonixCore 1.20.1 Implementation Plan

## Target Platform
- **Minecraft**: 1.20.1
- **Platforms**: Fabric + Forge
- **Java**: 17
- **Architectury API**: 9.2.14

## Implementation Steps

### Step 1: Project Setup

1. **Copy Template**
   ```bash
   cp -r VonixCore-Arch/vonixcore-1.20.1-fabric-forge-template VonixCore-1.20.1
   ```

2. **Update gradle.properties**
   ```properties
   mod_version = 1.0.0-vonixcore
   maven_group = network.vonix.vonixcore
   archives_name = vonixcore
   enabled_platforms = fabric,forge
   
   minecraft_version = 1.20.1
   architectury_api_version = 9.2.14
   fabric_loader_version = 0.18.4
   fabric_api_version = 0.92.7+1.20.1
   forge_version = 1.20.1-47.4.10
   ```

3. **Add Dependencies to common/build.gradle**
   ```gradle
   dependencies {
       modImplementation "net.fabricmc:fabric-loader:$rootProject.fabric_loader_version"
       modImplementation "dev.architectury:architectury:$rootProject.architectury_api_version"
       
       // Database
       shadow 'com.zaxxer:HikariCP:5.1.0'
       shadow 'org.xerial:sqlite-jdbc:3.44.1.0'
       shadow 'com.mysql:mysql-connector-j:8.2.0'
       shadow 'org.postgresql:postgresql:42.7.1'
       
       // Discord
       shadow 'org.javacord:javacord:3.8.0'
   }
   ```

### Step 2: Core Module Structure

Create directories:
```
common/src/main/java/network/vonix/vonixcore/
├── VonixCore.java
├── platform/
│   └── VonixCorePlatform.java
├── config/
│   ├── ConfigManager.java
│   ├── EssentialsConfig.java
│   ├── DatabaseConfig.java
│   └── DiscordConfig.java
├── database/
│   ├── Database.java
│   └── DatabaseType.java
├── essentials/
│   ├── teleport/
│   ├── homes/
│   ├── warps/
│   ├── kits/
│   └── admin/
├── permissions/
├── chat/
├── commands/
├── event/
└── discord/
```

### Step 3: Core Classes

#### VonixCore.java
```java
package network.vonix.vonixcore;

import dev.architectury.event.events.common.CommandRegistrationEvent;
import dev.architectury.event.events.common.LifecycleEvent;
import dev.architectury.event.events.common.PlayerEvent;
import net.minecraft.server.MinecraftServer;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class VonixCore {
    public static final String MOD_ID = "vonixcore";
    public static final Logger LOGGER = LoggerFactory.getLogger(MOD_ID);
    
    private static VonixCore instance;
    private MinecraftServer server;
    
    public static VonixCore getInstance() {
        return instance;
    }
    
    public static void init() {
        instance = new VonixCore();
        instance.onInitialize();
    }
    
    private void onInitialize() {
        LOGGER.info("[VonixCore] Initializing...");
        
        // Register configs
        ConfigManager.register();
        
        // Register events
        registerEvents();
        
        // Register commands
        registerCommands();
        
        LOGGER.info("[VonixCore] Initialized successfully");
    }
    
    private void registerEvents() {
        LifecycleEvent.SERVER_STARTING.register(server -> {
            this.server = server;
            onServerStarting(server);
        });
        
        LifecycleEvent.SERVER_STOPPING.register(server -> {
            onServerStopping(server);
        });
        
        PlayerEvent.PLAYER_JOIN.register(player -> {
            // Handle join
        });
        
        PlayerEvent.PLAYER_QUIT.register(player -> {
            // Handle quit
        });
    }
    
    private void registerCommands() {
        CommandRegistrationEvent.EVENT.register((dispatcher, registry, selection) -> {
            VonixCoreCommands.register(dispatcher);
            UtilityCommands.register(dispatcher);
            WorldCommands.register(dispatcher);
            PermissionCommands.register(dispatcher);
        });
    }
    
    private void onServerStarting(MinecraftServer server) {
        // Initialize database
        Database.initialize(server);
        
        // Initialize managers
        HomeManager.getInstance().initialize();
        WarpManager.getInstance().initialize();
        KitManager.getInstance().initialize();
        PermissionManager.getInstance().initialize();
        
        if (DiscordConfig.get().enabled) {
            DiscordManager.getInstance().initialize(server);
        }
    }
    
    private void onServerStopping(MinecraftServer server) {
        Database.close();
    }
    
    public MinecraftServer getServer() {
        return server;
    }
}
```

#### ConfigManager.java
```java
package network.vonix.vonixcore.config;

import me.shedaniel.autoconfig.AutoConfig;
import me.shedaniel.autoconfig.serializer.Toml4jConfigSerializer;

public class ConfigManager {
    public static void register() {
        AutoConfig.register(DatabaseConfig.class, Toml4jConfigSerializer::new);
        AutoConfig.register(EssentialsConfig.class, Toml4jConfigSerializer::new);
        AutoConfig.register(DiscordConfig.class, Toml4jConfigSerializer::new);
    }
    
    public static DatabaseConfig getDatabase() {
        return AutoConfig.getConfigHolder(DatabaseConfig.class).getConfig();
    }
    
    public static EssentialsConfig getEssentials() {
        return AutoConfig.getConfigHolder(EssentialsConfig.class).getConfig();
    }
    
    public static DiscordConfig getDiscord() {
        return AutoConfig.getConfigHolder(DiscordConfig.class).getConfig();
    }
}
```

#### EssentialsConfig.java
```java
package network.vonix.vonixcore.config;

import me.shedaniel.autoconfig.ConfigData;
import me.shedaniel.autoconfig.annotation.Config;
import me.shedaniel.autoconfig.annotation.ConfigEntry;

@Config(name = "vonixcore/essentials")
public class EssentialsConfig implements ConfigData {
    @ConfigEntry.Gui.Tooltip
    public boolean enabled = true;
    
    @ConfigEntry.Gui.Tooltip
    public boolean homesEnabled = true;
    
    @ConfigEntry.Gui.Tooltip
    public boolean warpsEnabled = true;
    
    @ConfigEntry.Gui.Tooltip
    public boolean tpaEnabled = true;
    
    @ConfigEntry.Gui.Tooltip
    public boolean kitsEnabled = true;
    
    @ConfigEntry.Gui.Tooltip
    public boolean rtpEnabled = true;
    
    @ConfigEntry.Gui.Tooltip
    public boolean chatFormattingEnabled = true;
    
    @ConfigEntry.Gui.Tooltip
    @ConfigEntry.BoundedDiscrete(min = 1, max = 100)
    public int maxHomes = 5;
    
    @ConfigEntry.Gui.Tooltip
    public int homeCooldown = 0;
    
    @ConfigEntry.Gui.Tooltip
    public int teleportDelay = 3;
    
    @ConfigEntry.Gui.Tooltip
    public int tpaTimeout = 60;
    
    @ConfigEntry.Gui.Tooltip
    public int tpaCooldown = 0;
    
    @ConfigEntry.Gui.Tooltip
    public int defaultKitCooldown = 3600;
    
    @ConfigEntry.Gui.Tooltip
    public int rtpCooldown = 300;
    
    @ConfigEntry.Gui.Tooltip
    public int rtpMaxRange = 10000;
    
    @ConfigEntry.Gui.Tooltip
    public int rtpMinRange = 1000;
}
```

### Step 4: Essentials Module

#### TeleportManager.java
```java
package network.vonix.vonixcore.essentials.teleport;

import net.minecraft.server.level.ServerLevel;
import net.minecraft.server.level.ServerPlayer;
import network.vonix.vonixcore.VonixCore;

import java.util.Map;
import java.util.UUID;
import java.util.concurrent.ConcurrentHashMap;

public class TeleportManager {
    private static TeleportManager instance;
    
    private final Map<UUID, TpaRequest> tpaRequests = new ConcurrentHashMap<>();
    private final Map<UUID, TeleportLocation> lastLocations = new ConcurrentHashMap<>();
    private final Map<UUID, Long> cooldowns = new ConcurrentHashMap<>();
    
    public static TeleportManager getInstance() {
        if (instance == null) {
            instance = new TeleportManager();
        }
        return instance;
    }
    
    public void saveLastLocation(ServerPlayer player, boolean isDeath) {
        lastLocations.put(player.getUUID(), new TeleportLocation(
            player.level().dimension().location().toString(),
            player.getX(), player.getY(), player.getZ(),
            player.getYRot(), player.getXRot(),
            System.currentTimeMillis(),
            isDeath
        ));
    }
    
    public TeleportLocation getLastLocation(UUID uuid) {
        return lastLocations.get(uuid);
    }
    
    public boolean sendTpaRequest(ServerPlayer requester, ServerPlayer target, boolean tpaHere) {
        UUID targetUuid = target.getUUID();
        
        TpaRequest existing = tpaRequests.get(targetUuid);
        if (existing != null && !existing.isExpired()) {
            return false;
        }
        
        tpaRequests.put(targetUuid, new TpaRequest(
            requester.getUUID(),
            requester.getName().getString(),
            tpaHere,
            System.currentTimeMillis()
        ));
        return true;
    }
    
    public boolean acceptTpaRequest(ServerPlayer target) {
        TpaRequest request = tpaRequests.remove(target.getUUID());
        if (request == null || request.isExpired()) {
            return false;
        }
        
        ServerPlayer requester = VonixCore.getInstance().getServer()
            .getPlayerList().getPlayer(request.requesterUuid());
        if (requester == null) {
            return false;
        }
        
        if (request.tpaHere()) {
            teleportPlayer(target, (ServerLevel) requester.level(), 
                requester.getX(), requester.getY(), requester.getZ(),
                requester.getYRot(), requester.getXRot());
        } else {
            teleportPlayer(requester, (ServerLevel) target.level(),
                target.getX(), target.getY(), target.getZ(),
                target.getYRot(), target.getXRot());
        }
        return true;
    }
    
    public void teleportPlayer(ServerPlayer player, ServerLevel level, 
            double x, double y, double z, float yaw, float pitch) {
        saveLastLocation(player, false);
        player.teleportTo(level, x, y, z, yaw, pitch);
    }
}
```

#### TpaRequest.java
```java
package network.vonix.vonixcore.essentials.teleport;

import network.vonix.vonixcore.config.ConfigManager;

import java.util.UUID;

public class TpaRequest {
    private final UUID requesterUuid;
    private final String requesterName;
    private final boolean tpaHere;
    private final long timestamp;
    
    public TpaRequest(UUID requesterUuid, String requesterName, boolean tpaHere, long timestamp) {
        this.requesterUuid = requesterUuid;
        this.requesterName = requesterName;
        this.tpaHere = tpaHere;
        this.timestamp = timestamp;
    }
    
    public UUID requesterUuid() { return requesterUuid; }
    public String requesterName() { return requesterName; }
    public boolean tpaHere() { return tpaHere; }
    public long timestamp() { return timestamp; }
    
    public boolean isExpired() {
        long timeout = ConfigManager.getEssentials().tpaTimeout * 1000L;
        return System.currentTimeMillis() - timestamp > timeout;
    }
}
```

#### TeleportLocation.java
```java
package network.vonix.vonixcore.essentials.teleport;

public class TeleportLocation {
    private final String world;
    private final double x, y, z;
    private final float yaw, pitch;
    private final long timestamp;
    private final boolean deathLocation;
    
    public TeleportLocation(String world, double x, double y, double z, 
            float yaw, float pitch, long timestamp, boolean deathLocation) {
        this.world = world;
        this.x = x;
        this.y = y;
        this.z = z;
        this.yaw = yaw;
        this.pitch = pitch;
        this.timestamp = timestamp;
        this.deathLocation = deathLocation;
    }
    
    // Getters...
    public String world() { return world; }
    public double x() { return x; }
    public double y() { return y; }
    public double z() { return z; }
    public float yaw() { return yaw; }
    public float pitch() { return pitch; }
    public long timestamp() { return timestamp; }
    public boolean deathLocation() { return deathLocation; }
}
```

### Step 5: Commands

#### VonixCoreCommands.java
```java
package network.vonix.vonixcore.commands;

import com.mojang.brigadier.CommandDispatcher;
import com.mojang.brigadier.arguments.StringArgumentType;
import com.mojang.brigadier.context.CommandContext;
import net.minecraft.commands.CommandSourceStack;
import net.minecraft.commands.Commands;
import net.minecraft.network.chat.Component;
import network.vonix.vonixcore.VonixCore;

public class VonixCoreCommands {
    public static void register(CommandDispatcher<CommandSourceStack> dispatcher) {
        // Home commands
        registerHomeCommands(dispatcher);
        
        // Warp commands
        registerWarpCommands(dispatcher);
        
        // Teleport commands
        registerTeleportCommands(dispatcher);
        
        // Admin commands
        registerAdminCommands(dispatcher);
        
        // Main vonixcore command
        dispatcher.register(Commands.literal("vonixcore")
            .requires(src -> src.hasPermission(3))
            .then(Commands.literal("reload")
                .executes(VonixCoreCommands::reloadAll))
            .then(Commands.literal("version")
                .executes(VonixCoreCommands::showVersion))
            .then(Commands.literal("status")

# VonixEconomy Build Plan

## Overview
This document outlines the plan to build **VonixEconomy** - a comprehensive, standalone economy and shop system mod for Minecraft. This will be built from scratch to replace the legacy economy system currently in VonixCore.

## Core Features

### 1. Economy System
- **Player Balances**: Persistent balance management with caching
- **Transaction Logging**: Complete transaction history with rollback capabilities
- **Multi-Currency Support**: Framework for multiple currencies (optional)
- **Starting Balance**: Configurable starting balance for new players
- **Baltop System**: Real-time balance leaderboard

### 2. Shop System (Unified)
- **Chest Shops**: Physical chest-based shops with holograms
- **Sign Shops**: Sign-based shops for quick trading
- **GUI Shops**: Virtual shop interface with categories
- **Admin Shops**: Server-controlled shops with fixed prices
- **Player Markets**: Player-to-player trading marketplace

### 3. Visual System
- **Display Entities**: Modern holograms using Minecraft's Display entity system (1.19.4+)
- **ArmorStand Fallback**: Legacy support for older versions
- **Floating Items**: Item displays above shops
- **Text Displays**: Price and owner information
- **Performance Optimized**: Efficient rendering with distance-based culling

### 4. Daily Rewards
- **Streak System**: Consecutive login rewards
- **Configurable Rewards**: Customizable reward amounts and items
- **Time Tracking**: Accurate daily reset timing
- **Notification System**: Visual and chat notifications

## Architecture Design

### Package Structure
```
network.vonix.vonixeconomy
├── core
│   ├── EconomyManager.java
│   ├── TransactionManager.java
│   └── BalanceCache.java
├── shops
│   ├── ShopManager.java
│   ├── ShopType.java
│   ├── chest
│   │   ├── ChestShopManager.java
│   │   └── ChestShopListener.java
│   ├── sign
│   │   ├── SignShopManager.java
│   │   └── SignShopListener.java
│   ├── gui
│   │   ├── GUIShopManager.java
│   │   ├── ShopInventory.java
│   │   └── ShopCategory.java
│   └── admin
│       └── AdminShopManager.java
├── visuals
│   ├── DisplayManager.java
│   ├── HologramManager.java
│   └── DisplayEntityManager.java
├── rewards
│   ├── DailyRewardManager.java
│   ├── RewardCalculator.java
│   └── StreakTracker.java
├── database
│   ├── DatabaseManager.java
│   ├── TableCreator.java
│   └── MigrationManager.java
├── commands
│   ├── EconomyCommands.java
│   ├── ShopCommands.java
│   └── AdminCommands.java
├── config
│   ├── EconomyConfig.java
│   ├── ShopConfig.java
│   └── VisualConfig.java
└── utils
    ├── ItemSerializer.java
    ├── PriceCalculator.java
    └── PermissionHelper.java
```

### Database Schema
```sql
-- Core economy table
CREATE TABLE IF NOT EXISTS ve_economy (
    uuid TEXT PRIMARY KEY,
    balance REAL NOT NULL DEFAULT 0.0,
    currency_type TEXT DEFAULT 'default',
    last_update INTEGER NOT NULL
);

-- Transaction logging
CREATE TABLE IF NOT EXISTS ve_transactions (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    player_uuid TEXT NOT NULL,
    type TEXT NOT NULL, -- 'deposit', 'withdraw', 'purchase', 'sale'
    amount REAL NOT NULL,
    balance_before REAL NOT NULL,
    balance_after REAL NOT NULL,
    description TEXT,
    timestamp INTEGER NOT NULL,
    shop_id INTEGER,
    FOREIGN KEY (player_uuid) REFERENCES ve_economy(uuid)
);

-- Chest shops
CREATE TABLE IF NOT EXISTS ve_chest_shops (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    owner_uuid TEXT NOT NULL,
    world TEXT NOT NULL,
    x INTEGER NOT NULL,
    y INTEGER NOT NULL,
    z INTEGER NOT NULL,
    item_id TEXT NOT NULL,
    item_nbt TEXT,
    buy_price REAL,
    sell_price REAL,
    stock INTEGER DEFAULT 0,
    unlimited BOOLEAN DEFAULT FALSE,
    created_at INTEGER NOT NULL,
    last_accessed INTEGER,
    is_active BOOLEAN DEFAULT TRUE,
    UNIQUE(world, x, y, z)
);

-- Sign shops
CREATE TABLE IF NOT EXISTS ve_sign_shops (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    owner_uuid TEXT NOT NULL,
    world TEXT NOT NULL,
    x INTEGER NOT NULL,
    y INTEGER NOT NULL,
    z INTEGER NOT NULL,
    shop_type TEXT NOT NULL, -- 'buy', 'sell', 'trade'
    created_at INTEGER NOT NULL,
    is_active BOOLEAN DEFAULT TRUE,
    UNIQUE(world, x, y, z)
);

-- Player listings (GUI shops)
CREATE TABLE IF NOT EXISTS ve_player_listings (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    seller_uuid TEXT NOT NULL,
    item_id TEXT NOT NULL,
    item_nbt TEXT,
    quantity INTEGER NOT NULL,
    price REAL NOT NULL,
    price_per_unit REAL NOT NULL,
    listed_at INTEGER NOT NULL,
    expires_at INTEGER,
    is_active BOOLEAN DEFAULT TRUE
);

-- Admin shop prices
CREATE TABLE IF NOT EXISTS ve_admin_prices (
    item_id TEXT PRIMARY KEY,
    buy_price REAL,
    sell_price REAL,
    last_updated INTEGER NOT NULL
);

-- Daily rewards
CREATE TABLE IF NOT EXISTS ve_daily_rewards (
    uuid TEXT PRIMARY KEY,
    last_claimed INTEGER NOT NULL,
    current_streak INTEGER DEFAULT 0,
    max_streak INTEGER DEFAULT 0,
    total_claimed INTEGER DEFAULT 0
);

-- Shop analytics
CREATE TABLE IF NOT EXISTS ve_shop_analytics (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    shop_id INTEGER NOT NULL,
    player_uuid TEXT NOT NULL,
    action TEXT NOT NULL, -- 'view', 'buy', 'sell'
    item_id TEXT,
    quantity INTEGER,
    price REAL,
    timestamp INTEGER NOT NULL,
    FOREIGN KEY (shop_id) REFERENCES ve_chest_shops(id)
);
```

## Cross-Platform Support

### Version Compatibility
- **Bukkit/Spigot/Paper**: 1.18.2 - 1.21.x
- **Forge**: 1.18.2, 1.20.1, 1.21.x
- **Fabric**: 1.20.1, 1.21.x
- **NeoForge**: 1.20.1, 1.21.x

### Platform-Specific Implementations
- **Inventory Systems**: Platform-specific GUI implementations
- **Event Handling**: Custom event wrappers for cross-platform compatibility
- **Entity Management**: Platform-specific display entity handling
- **Command Registration**: Platform-specific command system integration

## Configuration System

### Economy Configuration (`vonixeconomy-economy.toml`)
```toml
[economy]
    # Enable economy system
    enabled = true
    
    # Starting balance for new players
    starting_balance = 100.0
    
    # Maximum balance a player can have (-1 for unlimited)
    max_balance = -1
    
    # Enable transaction logging
    log_transactions = true
    
    # Transaction log retention days (0 for infinite)
    log_retention_days = 30

[currency]
    # Currency name
    name = "Coins"
    
    # Currency symbol
    symbol = "⛃"
    
    # Decimal places to display
    decimal_places = 2
```

### Shop Configuration (`vonixeconomy-shops.toml`)
```toml
[shops]
    # Enable shop system
    enabled = true
    
    # Maximum shops per player (-1 for unlimited)
    max_shops_per_player = 10
    
    # Shop creation cost (0 for free)
    creation_cost = 0.0
    
    # Enable shop taxes
    enable_taxes = false
    
    # Tax percentage (0-100)
    tax_percentage = 5.0

[chest_shops]
    # Enable chest shops
    enabled = true
    
    # Require specific item to create
    require_creation_item = false
    
    # Creation item ID
    creation_item = "minecraft:emerald"
    
    # Maximum stock per shop (-1 for unlimited)
    max_stock = -1

[sign_shops]
    # Enable sign shops
    enabled = true
    
    # Maximum lines for shop info
    max_lines = 4

[gui_shops]
    # Enable GUI shops
    enabled = true
    
    # Items per page
    items_per_page = 45
    
    # Enable search functionality
    enable_search = true
    
    # Listing duration in hours (0 for infinite)
    listing_duration = 168
```

### Visual Configuration (`vonixeconomy-visual.toml`)
```toml
[visuals]
    # Enable holograms
    enabled = true
    
    # Hologram update interval (ticks)
    update_interval = 20
    
    # Maximum hologram render distance
    max_render_distance = 32
    
    # Enable floating items
    floating_items = true
    
    # Floating item height offset
    item_offset = 1.5

[hologram]
    # Text format for shop holograms
    format = [
        "§6§l[SHOP]",
        "§eOwner: {owner}",
        "§aBuy: {buy_price}",
        "§cSell: {sell_price}",
        "§7Stock: {stock}"
    ]
    
    # Update frequency in ticks
    update_ticks = 60
```

## API Design

### Economy API
```java
public interface EconomyAPI {
    // Balance operations
    CompletableFuture<Double> getBalance(UUID playerId);
    CompletableFuture<Boolean> setBalance(UUID playerId, double amount);
    CompletableFuture<Boolean> addBalance(UUID playerId, double amount);
    CompletableFuture<Boolean> removeBalance(UUID playerId, double amount);
    
    // Transaction operations
    CompletableFuture<Boolean> createTransaction(UUID playerId, TransactionType type, double amount, String description);
    CompletableFuture<List<Transaction>> getTransactionHistory(UUID playerId, int limit);
    
    // Baltop operations
    CompletableFuture<List<BalanceEntry>> getBaltop(int limit);
}
```

### Shop API
```java
public interface ShopAPI {
    // Shop creation
    CompletableFuture<Boolean> createChestShop(UUID owner, Location location, ShopItem item);
    CompletableFuture<Boolean> createSignShop(UUID owner, Location location, ShopType type);
    
    // Shop management
    CompletableFuture<Boolean> removeShop(int shopId);
    CompletableFuture<Boolean> updateShopPrice(int shopId, double buyPrice, double sellPrice);
    CompletableFuture<Boolean> addStock(int shopId, int amount);
    
    // Shop queries
    CompletableFuture<List<Shop>> getPlayerShops(UUID owner);
    CompletableFuture<Optional<Shop>> getShopAt(Location location);
    CompletableFuture<List<Shop>> getShopsInChunk(Chunk chunk);
}
```

## Migration Strategy

### Data Migration
1. **Table Renaming**: Rename existing `vc_*` tables to `ve_*` format
2. **Data Preservation**: Maintain all existing player balances and shop data
3. **Schema Updates**: Add new columns while preserving old data
4. **Backup System**: Create full database backup before migration

### Configuration Migration
1. **Config Detection**: Detect existing VonixCore config files
2. **Value Mapping**: Map old configuration values to new format
3. **User Notification**: Inform server admins about migration process
4. **Fallback Support**: Maintain backward compatibility where possible

## Performance Optimizations

### Caching System
- **Balance Cache**: In-memory balance cache with database sync
- **Shop Cache**: Localized shop data caching
- **Chunk Loading**: Efficient shop loading on chunk load
- **Async Operations**: Non-blocking database operations

### Database Optimization
- **Connection Pooling**: HikariCP for optimal database performance
- **Index Optimization**: Strategic database indexes for fast queries
- **Batch Operations**: Bulk database operations for better performance
- **Read Replicas**: Support for database read replicas

### Visual Optimization
- **Distance Culling**: Only render nearby holograms
- **Update Throttling**: Limit hologram update frequency
- **Entity Pooling**: Reuse display entities where possible
- **Client-Side Optimization**: Minimize network traffic for visuals

## Security Features

### Anti-Cheat Integration
- **Transaction Validation**: Verify all transactions server-side
- **Duplicate Prevention**: Prevent duplicate transaction submissions
- **Rate Limiting**: Limit rapid shop interactions
- **Permission Checks**: Comprehensive permission system

### Data Protection
- **Input Sanitization**: Clean all user inputs
- **SQL Injection Prevention**: Use prepared statements exclusively
- **Data Encryption**: Encrypt sensitive configuration data
- **Audit Logging**: Comprehensive audit trail for all operations

## Future Enhancements

### Planned Features
- **Auction House**: Player auction system
- **Banking System**: Interest-bearing accounts
- **Investment System**: Stock market simulation
- **Job Integration**: Link with job systems for income
- **Tax System**: Server-wide taxation mechanics
- **Economic Events**: Server-wide economic events

### API Extensions
- **Webhook Support**: Discord/webhook notifications
- **REST API**: HTTP API for external integrations
- **Plugin Bridge**: Support for other economy plugins
- **Import/Export**: Data portability features

## Development Timeline

### Phase 1: Core Foundation (Week 1-2)
- [ ] Database schema implementation
- [ ] Basic economy management
- [ ] Configuration system
- [ ] Cross-platform abstraction layer

### Phase 2: Shop Systems (Week 3-4)
- [ ] Chest shop implementation
- [ ] Sign shop implementation
- [ ] GUI shop implementation
- [ ] Admin shop implementation

### Phase 3: Visuals & UX (Week 5-6)
- [ ] Hologram system
- [ ] Command system
- [ ] GUI interfaces
- [ ] Notification system

### Phase 4: Polish & Migration (Week 7-8)
- [ ] Data migration tools
- [ ] Performance optimization
- [ ] Documentation
- [ ] Testing & bug fixes

This plan provides a comprehensive roadmap for building VonixEconomy as a standalone, feature-rich economy and shop system that will serve as a worthy successor to the legacy VonixCore economy module.
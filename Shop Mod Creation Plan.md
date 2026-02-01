# Shop Mod Creation Plan

## Overview
This document outlines the plan to completely extract the Shop System from `VonixCore` into a standalone mod (e.g., `VonixShops`). The goal is to make the shop system optional and modular, while preserving existing data and functionality.

## 1. Files to be Extracted (Removal List)
The following files currently exist in `VonixCore` and must be moved to the new mod. These files will be **deleted** from `VonixCore` during the extraction process.

### Common/Shared Logic (Across all platforms)
- **Core Manager**: `network.vonix.vonixcore.economy.ShopManager.java`
- **Events**: `network.vonix.vonixcore.economy.shop.ShopEventListener.java`
- **GUI System**:
    - `network.vonix.vonixcore.economy.shop.ShopMenu.java`
    - `network.vonix.vonixcore.economy.shop.ShopGUIManager.java`
- **Sign Shops**: `network.vonix.vonixcore.economy.shop.SignShopManager.java`
- **Visuals**: `network.vonix.vonixcore.economy.shop.DisplayEntityManager.java`
- **Utilities**: `network.vonix.vonixcore.economy.shop.ItemUtils.java` (Check for generic usage before moving)
- **Data Structures**:
    - `network.vonix.vonixcore.economy.shop.ChestShopLocation.java`
    - Inner classes of `ShopManager` (e.g., `ShopCreationState`, `ChestShop`)
- **Commands**: `network.vonix.vonixcore.command.ShopCommands.java`
- **Configuration**: `network.vonix.vonixcore.config.ShopsConfig.java`

### Integration Points (Code to be Edited)
These files will remain in `VonixCore` but must be modified to remove shop references:
1.  **`VonixCore.java` (Main Class)**:
    -   Remove `ShopsConfig` registration.
    -   Remove `ShopManager.getInstance().initializeTable(conn)` call in `onServerStarting` (or equivalent).
2.  **`EssentialsConfig.java`**:
    -   Remove the deprecated `shopsEnabled` field.
3.  **`ClaimsListener.java`**:
    -   Remove any logic that bypasses claim protection for shops (e.g., `isShopCached` checks).
4.  **`EconomyManager.java`**:
    -   Ensure no direct dependency on `ShopManager`. (Analysis confirms `ShopManager` depends on `EconomyManager`, not vice-versa).

## 2. Database Migration
The shop system uses the following tables in the `VonixCore` database. These tables should **remain unchanged** in the database schema to ensure data persistence for users migrating to the standalone mod.

-   `vc_chest_shops`: Stores physical chest shop locations and data.
-   `vc_admin_shop`: Stores server shop prices.
-   `vc_player_listings`: Stores GUI shop listings.
-   `vc_daily_rewards`: Stores daily reward streaks (part of the shop system).

**Strategy**: The new `VonixShops` mod will connect to the *same* database (if configured) or its own. Ideally, it should share the `VonixCore` database connection or configuration to access existing data.

## 3. Configuration Migration
-   **Old Config**: `vonixcore-shops.toml` (in `config/`)
-   **New Config**: `vonixshops-common.toml` (or similar, depending on new Mod ID)
-   **Action**: Users will need to move their settings manually or the new mod can attempt to read the old file if it exists.

## 4. Cross-Platform Analysis
The shop system is currently unified across:
-   **Bukkit**: Uses `Inventory` API for GUIs.
-   **Forge (1.18.2 / 1.20.1)**: Uses `Container`/`Menu` API.
-   **Fabric (1.20.1 / 1.21.1)**: Uses Fabric API / ScreenHandler API.
-   **NeoForge**: Similar to Forge.

**Unified Shop Types**:
The `ShopManager` abstracts the logic, but the GUI implementation (`ShopMenu`) is platform-specific.
-   **Chest Shops**: Logic is mostly unified (Block interactions).
-   **Holograms**: `DisplayEntityManager` uses `Display` entities (1.19.4+) or ArmorStands (Legacy). This needs careful handling in the standalone mod to support all versions.

## 5. Execution Steps

1.  **Backup**: Ensure all source code is backed up.
2.  **Extract**: Create the new repository/project `VonixShops`.
3.  **Copy**: Copy all files listed in Section 1 to the new project, adjusting package names if necessary (e.g., `network.vonix.vonixshops`).
4.  **Clean**: Delete the files from `VonixCore` (all modules: Bukkit, Forge, Fabric, NeoForge).
5.  **Refactor**: Modify `VonixCore.java` and listeners to remove shop logic.
6.  **Verify**: Compile `VonixCore` to ensure no dangling references or compilation errors.

## 6. Verification Checklist
- [ ] `VonixCore` compiles without `ShopManager` or `ShopCommands`.
- [ ] `vonixcore-essentials.toml` no longer contains shop settings.
- [ ] `ClaimsListener` no longer references shop bypasses.
- [ ] Server starts without errors regarding missing shop classes.

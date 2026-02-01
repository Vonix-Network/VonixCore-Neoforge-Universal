# Plan: Create VonixEconomy Plan & Remove Legacy Modules

I will execute this in two phases as requested:

## Phase 1: Create Build Plan
I will create a new file `VonixEconomyBuildPlan.md` in the root directory. This document will outline the roadmap for building the new standalone mod from scratch.

**Content Highlights:**
- **Goal:** Build a robust, standalone economy and shop solution (`VonixEconomy`).
- **Core Features:**
  - **Economy:** Full ledger system, transactions, balance management.
  - **Shops:** Unified system supporting Chest Shops, Sign Shops, GUI/Virtual Shops, and Admin Shops.
  - **Visuals:** High-performance rendering using Display Entities (modern) and ArmorStands (legacy).
- **Data Persistence:** Strategy to reuse existing `vc_economy` and shop tables to ensure user data continuity.
- **Architecture:** Clean-room implementation with cross-platform abstractions (Bukkit/Forge/Fabric/NeoForge).

## Phase 2: Remove Legacy Modules from VonixCore
Once the plan is saved, I will proceed to completely remove the Economy and Shop systems from the current `VonixCore` codebase to prepare it for the migration.

### 1. Deletion (All Modules)
I will delete the following files and packages across `VonixCore-NeoForge-Universal`, `VonixCore-Forge-*`, `VonixCore-Fabric-*`, and `VonixCore-Bukkit-*`:

- **Entire Economy Package:** `network.vonix.vonixcore.economy`
  - *Includes:* `EconomyManager`, `ShopManager`, `TransactionLog`, `EconomyPlanLoader`
  - *Includes:* `shop` subpackage (`ShopMenu`, `ShopEventListener`, `DisplayEntityManager`, etc.)
- **Commands:**
  - `network.vonix.vonixcore.command.ShopCommands.java`
  - `network.vonix.vonixcore.economy.commands.EconomyCommands.java` (if present in separate package)
- **Configuration:**
  - `network.vonix.vonixcore.config.ShopsConfig.java`

### 2. Refactoring (Cleaning References)
I will modify the remaining core files to remove compile-time errors:

- **`VonixCore.java`**:
  - Remove `ShopsConfig` registration.
  - Remove `EconomyManager` and `ShopManager` initialization calls.
  - Remove `XPSync` dependency on Economy if it exists (checked: XPSync usually syncs XP, not money, but I will verify).
- **`EssentialsConfig.java`**:
  - Remove `economyEnabled`, `shopsEnabled`, and related settings.
- **`ClaimsListener.java`**:
  - Remove logic that allows interaction with Shop blocks inside claims.
- **`Database.java`**:
  - Ensure no economy-specific table creation remains in the generic database wrapper.

### 3. Verification
- Run compilation checks to ensure `VonixCore` builds successfully without the removed modules.

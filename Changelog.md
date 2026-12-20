# Restricted Crafting changelog

[Restricted Crafting](Home)

## [1.0.2] - 2026-12-11

### Added

- Minecraft 26.4 support.

### Fixed

- An error in the permission check when LuckPerms had no data for a player. The `default` group now applies to such a player.

## [1.0.1] - 2026-11-16

### Changed

- The values in the `/restrictedcrafting dump` file changed from `allow`, `deny` and `unset` to `true`, `false` and `undefined`.

## [1.0.0] - 2026-10-14

### Added

- NeoForge support.
- Minecraft 1.21, 1.21.11 and 26.1 - 26.3 support.
- The permissions `restricted-crafting.item.<item_id>` and `restricted-crafting.crafter.item.<item_id>`.
- The command `/restrictedcrafting dump`.

### Changed

- The permission nodes cover crafting recipes only.
- `/reload` sends the permission nodes of datapack recipes to LuckPerms.
- `/reload` removes blocked recipes from the recipe books of online players.

### Removed

- The `fabric-permissions-api` dependency. The mod reads LuckPerms directly.

## [0.7.0] - 2025-07-09

### Changed

- At server start, the mod sends the permission nodes of all recipes to LuckPerms, so that LuckPerms can suggest them.

## [0.6.0] - 2025-06-01

### Added

- First release for Fabric 1.21.1 - 1.21.10, with the permissions `restricted-crafting.<recipe_id>` and `restricted-crafting.crafter.<recipe_id>`.

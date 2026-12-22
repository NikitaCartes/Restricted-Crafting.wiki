# Restricted Crafting

<!-- site-link -->
This wiki is also on the [wiki site](https://nikitacartes.github.io/NikitaCartesWiki/Restricted-Crafting/) with a Russian translation.
<!-- /site-link -->

Restricts crafting with LuckPerms permissions, for players and for the Crafter block. Server-side only.

The mod requires [LuckPerms](https://luckperms.net/). On Fabric, the mod also requires [Fabric API](https://modrinth.com/mod/fabric-api).

![Restricted Crafting](https://raw.githubusercontent.com/NikitaCartes/Restricted-Crafting/stonecutter/screenshot.png)

## Player permissions

To stop a player from crafting, set one of these permissions to `false`:

| Permission                           | Effect when `false`                                                     |
|--------------------------------------|-------------------------------------------------------------------------|
| `restricted-crafting.<recipe_id>`    | Blocks one crafting recipe. Other recipes for the same item still work. |
| `restricted-crafting.item.<item_id>` | Blocks every crafting recipe that makes the item.                       |

For example, `restricted-crafting.minecraft:iron_ingot_from_nuggets` blocks one recipe. `restricted-crafting.item.minecraft:iron_ingot` blocks all crafting recipes for iron ingots.

The rules for these permissions are:

- Only the value `false` blocks a recipe. The value `true` and an unset permission allow the recipe
- A blocked recipe gives no result in the crafting grid, and the recipe book does not show it
- The mod checks crafting recipes only. Smelting, stonecutting and smithing do not change
- When LuckPerms has no data for a player (for example a fake player), the permissions of the `default` group apply.

Special recipes (firework rocket, map cloning, book cloning, armor dyeing, banner duplication) make their result at craft time. These recipes have no `restricted-crafting.item` permission. Block them by recipe ID.

## Crafter permissions

The Crafter reads its permissions from the LuckPerms group `default`:

| Permission                                   | Effect when `false` in the `default` group              |
|----------------------------------------------|---------------------------------------------------------|
| `restricted-crafting.crafter.<recipe_id>`    | The Crafter does not craft this recipe.                 |
| `restricted-crafting.crafter.item.<item_id>` | The Crafter does not craft any recipe for the item.     |

## Command

`/restrictedcrafting dump` writes the file `<game directory>/restricted-crafting/permissions.txt`. The command needs operator level 4. The file contains two tables:

- Each permission node of the mod, with its value in the `default` group: `true`, `false` or `undefined`
- Each item, with the crafting recipes that make the item.

Recipe IDs are also in [misode/mcmeta](https://github.com/misode/mcmeta/tree/data-json/data/minecraft/recipe).

At server start and after `/reload`, the mod sends all its permission nodes to LuckPerms, so that LuckPerms can suggest them. Recipes from datapacks get their nodes after `/reload`. After `/reload`, the mod also removes blocked recipes from the recipe books of online players.

## Settings

None. All settings are in LuckPerms.

## Supported versions

- Fabric: 1.21, 1.21.1, 1.21.2 - 1.21.10, 1.21.11, 26.1 - 26.3, 26.4
- NeoForge: 1.21, 1.21.1, 1.21.2 - 1.21.10, 1.21.11, 26.1 - 26.3, 26.4

## Links

- [GitHub](https://github.com/NikitaCartes/restricted-crafting)
- [Modrinth](https://modrinth.com/mod/restricted-crafting)
- [CurseForge](https://legacy.curseforge.com/minecraft/mc-mods/restricted-crafting)
- [Discord](https://discord.gg/UY4nhvUzaK)

## Changelog

The changelog is on a separate page: [Changelog](Changelog).

---
source: 40c5230c12a46dcaba135be21839be645ab60ad7
---

# Restricted Crafting

Ограничивает крафт через права LuckPerms для игроков и для сборщика (Crafter). Только для сервера.

Моду требуется [LuckPerms](https://luckperms.net/). На Fabric моду также требуется [Fabric API](https://modrinth.com/mod/fabric-api).

![Restricted Crafting](https://raw.githubusercontent.com/NikitaCartes/Restricted-Crafting/stonecutter/screenshot.png)

## Права игроков

Чтобы запретить игроку крафтить, установите одно из этих прав в `false`:

| Право                                | Действие при `false`                                                                 |
|--------------------------------------|--------------------------------------------------------------------------------------|
| `restricted-crafting.<recipe_id>`    | Блокирует один рецепт крафта. Другие рецепты того же предмета продолжают работать.   |
| `restricted-crafting.item.<item_id>` | Блокирует все рецепты крафта, которые создают предмет.                               |

Например, `restricted-crafting.minecraft:iron_ingot_from_nuggets` блокирует один рецепт. `restricted-crafting.item.minecraft:iron_ingot` блокирует все рецепты крафта железных слитков.

Правила для этих прав:

- Рецепт блокирует только значение `false`. Значение `true` и отсутствующее право разрешают рецепт
- Заблокированный рецепт не даёт результата в сетке крафта, и книга рецептов его не показывает
- Мод проверяет только рецепты крафта. Плавка, камнерез и стол кузнеца работают как обычно
- Если у LuckPerms нет данных об игроке (например, для фейкового игрока), действуют права группы `default`.

Особые рецепты (фейерверк, копирование карты, копирование книги, покраска брони, копирование флага) создают результат в момент крафта. У этих рецептов нет права `restricted-crafting.item`. Блокируйте их по id рецепта.

## Права сборщика

Сборщик читает права из группы LuckPerms `default`:

| Право                                        | Действие при `false` в группе `default`           |
|----------------------------------------------|---------------------------------------------------|
| `restricted-crafting.crafter.<recipe_id>`    | Сборщик не создаёт этот рецепт.                   |
| `restricted-crafting.crafter.item.<item_id>` | Сборщик не создаёт ни один рецепт этого предмета. |

## Команда

`/restrictedcrafting dump` записывает файл `<папка игры>/restricted-crafting/permissions.txt`. Команде нужен уровень оператора 4. Файл содержит две таблицы:

- Каждый узел прав мода со значением в группе `default`: `true`, `false` или `undefined`
- Каждый предмет с рецептами крафта, которые его создают.

Id рецептов также есть в [misode/mcmeta](https://github.com/misode/mcmeta/tree/data-json/data/minecraft/recipe).

При запуске сервера и после `/reload` мод отправляет все свои узлы прав в LuckPerms, чтобы LuckPerms предлагал их в подсказках. Рецепты из наборов данных получают свои узлы после `/reload`. После `/reload` заблокированные рецепты также исчезают из книг рецептов игроков онлайн.

## Настройки

Нет. Все настройки находятся в LuckPerms.

## Поддерживаемые версии

- Fabric: 1.21, 1.21.1, 1.21.2 - 1.21.10, 1.21.11, 26.1 - 26.3, 26.4
- NeoForge: 1.21, 1.21.1, 1.21.2 - 1.21.10, 1.21.11, 26.1 - 26.3, 26.4

## Ссылки

- [GitHub](https://github.com/NikitaCartes/restricted-crafting)
- [Modrinth](https://modrinth.com/mod/restricted-crafting)
- [CurseForge](https://legacy.curseforge.com/minecraft/mc-mods/restricted-crafting)
- [Discord](https://discord.gg/UY4nhvUzaK)

## Список изменений

Список изменений находится на отдельной странице: [Список изменений](Changelog).

---
source: 7eabecde12a0a355fdbefac6af61b45beb938660
---

# Список изменений

[Restricted Crafting](Home)

## [1.0.2] - 2026-12-11

### Добавлено

- Поддержка Minecraft 26.4.

### Исправлено

- Ошибка проверки прав, когда у LuckPerms не было данных об игроке. Теперь для такого игрока действует группа `default`.

## [1.0.1] - 2026-11-16

### Изменено

- Значения в файле, который создаёт команда `/restrictedcrafting dump`, изменены с `allow`, `deny` и `unset` на `true`, `false` и `undefined`.

## [1.0.0] - 2026-10-14

### Добавлено

- Поддержка NeoForge.
- Поддержка Minecraft 1.21, 1.21.11 и 26.1 - 26.3.
- Права `restricted-crafting.item.<item_id>` и `restricted-crafting.crafter.item.<item_id>`.
- Команда `/restrictedcrafting dump`.

### Изменено

- Узлы прав охватывают только рецепты крафта.
- `/reload` отправляет узлы прав рецептов из датапаков в LuckPerms.
- `/reload` удаляет заблокированные рецепты из книг рецептов игроков онлайн.

### Удалено

- Зависимость от `fabric-permissions-api`. Мод читает LuckPerms напрямую.

## [0.7.0] - 2025-07-09

### Изменено

- При запуске сервера мод отправляет узлы прав всех рецептов в LuckPerms, чтобы LuckPerms предлагал их в подсказках.

## [0.6.0] - 2025-06-01

### Добавлено

- Первый выпуск для Fabric 1.21.1 - 1.21.10 с правами `restricted-crafting.<recipe_id>` и `restricted-crafting.crafter.<recipe_id>`.

# Horizon World Map

**A full-screen map that writes itself as you explore — with a minimap, cave layers, waypoints, sharing, and PNG export.**
A native mod for [Horizon](https://playhorizon.dev) (Minecraft: Java Edition 26.4.1 in Rust).

> [Русская версия ниже](#world-map-для-horizon)

<p align="center">
  <b>Like the mod? It is free and made by one person. A donation keeps the updates coming.</b><br><br>
  <a href="https://donatello.to/luminaaa"><img alt="Support the author" src="https://img.shields.io/badge/Support%20the%20author-Donatello-ff5e5b?style=for-the-badge&logo=githubsponsors&logoColor=white"></a>
</p>

## Screenshots

![The map by day: waypoints, the biome and the Nether coordinates under the pointer](screenshots/map.png)

![The same at night: the surface is dark, lit blocks and lava still shine](screenshots/night.png)

![In the game: the minimap that turns with you, waypoints in the world](screenshots/minimap.jpg)

![The same at night](screenshots/minimap-night.jpg)

![The waypoint list, with groups, Export and Import](screenshots/waypoints.png)

![Pointing at a waypoint: its name, place, distance, group and hotkeys](screenshots/pointer.png)

![The menu of a waypoint, with its hotkeys](screenshots/menu.png)

![Sharing a waypoint asks first](screenshots/share.png)

![/wp commands in the chat, a shared waypoint with [Add], the minimap and the waypoints in the world](screenshots/commands.jpg)

![Cave map settings](screenshots/caves.png)

## Features

- **Self-writing map**: explored terrain persists per world, dimension, and cave layer in vanilla map colours.
- **Smooth navigation**: inertial drag-to-pan, cursor-centred zoom, and anti-flicker mipmap scaling on large maps.
- **Cave layers**: underground, under a roof, or in the Nether, view the floor around you in *Layered* (every 16 blocks) or *Full* mode with a *Top Y* slider (`-64` to `319`).
- **Minimap**: corner HUD map that rotates with your view (with compass directions) or locks north, shows waypoints, other players (dimmed by vertical offset), caves, and day/night lighting.
- **Waypoints & groups**: right-click context menu with hotkeys (Edit, Teleport `/tp`, Hide, Share, Delete), 16 colours, 3 shapes, automatic death waypoints, in-world markers with distance, searchable waypoint list with collapsible groups, and Export/Import (`exports/waypoints.txt` and `exports/import.txt`, compatible with other map mods).
- **Waypoint sharing**: share waypoints in public chat or via private message (`/wp share <number> <player>`); players with the mod get a clickable `[Add]` prompt.
- **Dimensions & day/night**: switch between Overworld, Nether, and End views with converted Overworld/Nether coordinates under the cursor; optional night darkening that keeps torches, lava, lanterns, and glowstone lit.
- **Extras**: biome under cursor, other players on map, go-to coordinates, chunk grid, player trail, pulsing unmapped chunks, PNG export, and full English/Russian localization.

## Installing

### Via Horizon Launcher (recommended)

1. Open the **Horizon Launcher** (or browse [playhorizon.dev/mods](https://playhorizon.dev/mods)).
2. Go to the **Mods** page for your instance and search for **World Map** (or use *Add from GitHub* with this repository URL).
3. Click **Install**, enable it, and let the launcher build the native mod for your instance.

### Manual `.hmod` install

1. Download the latest `.hmod` package from [Releases](https://github.com/horizon-rust/horizon-worldmap/releases).
2. Place the `.hmod` file into your instance's `horizon-native-mods/` folder (open the game folder from the launcher's instance menu).
3. Enable the mod in the launcher (or add `mod.worldmap:true` to `horizon-mods.txt`) and launch so the launcher compiles it against your Horizon build.

> [!NOTE]
> Native mods run with your user account's permissions. World Map targets a pinned Horizon revision (see `mod/horizon-mixin.toml`); on another revision the launcher may offer *Build anyway*, though a newer release may be required.

## Usage, Controls & Commands

### Keybinds

| Key | Action |
|---|---|
| **M** | Open / close world map |
| **B** | New waypoint at cursor |
| **C** | Cave settings |
| **G** | Toggle chunk grid |
| **H** | Show / hide waypoints |
| **J** | Go to coordinates |
| **L** | Waypoint list |
| **N** | Toggle minimap |
| **Z** | Cycle minimap scale |
| **Space** | Centre on player |
| **`=` / `-`** | Zoom in / out |
| **Page Up / Page Down** | Adjust cave map top (`±16` blocks) |
| **Arrow keys / WASD** | Pan map |

All keys and settings (minimap corner/size, trail, in-world markers, death waypoint, other players, day/night) can be configured in **Options > Mods > World Map**.

### Chat commands (`/wp`)

| Command | Description |
|---|---|
| `/wp add [name]` | Add a waypoint at your position (or rename one at the same spot) |
| `/wp del [name or number]` | Delete a waypoint (nearest if omitted) |
| `/wp rename <number> <name>` | Rename a waypoint |
| `/wp list` | List waypoints |
| `/wp share <number> <player>` | Privately share a waypoint with a player |
| `/wp share <number> all` | Share a waypoint to public chat |
| `/wp clear confirm` | Clear all waypoints in the current dimension |

### Saved files

Maps and waypoints are stored in `config/worldmap/<world>/` inside your game folder:

- `<dimension>/r.X.Z.bin` — explored surface regions (32×32 chunks per file)
- `<dimension>/c.<layer>.X.Z.bin` — cave layer regions
- `waypoints.txt` — tab-separated waypoint list
- `exports/` — waypoint and PNG exports

Single-player worlds use `sp-<name>` (or `sp-<name>-<seed>` if two worlds share a name); servers use `mp-<address>`.

## Building from source

Install `cargo-horizon-mod` from the Horizon SDK if you are developing Horizon mods:

```sh
cargo install --locked --git https://github.com/horizon-rust/horizon cargo-horizon-mod
```

`mod/` contains the native mod bundle (`mod/horizon-mixin.toml` and Rust modules). Build and test it directly with the Horizon launcher, or package it with `tools/pack.py`:

```sh
horizon-launcher native-build mod --instance <name> --trust-native-code
python3 tools/pack.py
```

### How it works

`mod/core.rs` injects into Horizon's minimap module to reuse its column scan and vanilla map colours, while `mod/runtime.rs` manages the full-screen map UI, waypoints, and in-world markers via Horizon's native mod screen and image hooks.

## Support

<p align="center">
  World Map is free and open source. If it is useful to you, a donation helps a lot. Thank you!<br><br>
  <a href="https://donatello.to/luminaaa"><img alt="Support the author" src="https://img.shields.io/badge/Support%20the%20author-Donatello-ff5e5b?style=for-the-badge&logo=githubsponsors&logoColor=white"></a>
</p>

## License & Links

Licensed under the [MIT License](LICENSE). Built on [Horizon](https://github.com/horizon-rust/horizon) (MIT) and [horizon-mixins](https://github.com/horizon-rust/horizon-mixins) (MIT). Not affiliated with Mojang, Microsoft, or the authors of other map mods; all code, UI, and file formats are original.

- [Horizon Website](https://playhorizon.dev)
- [Horizon Mods Registry](https://playhorizon.dev/mods)
- [Horizon on GitHub](https://github.com/horizon-rust/horizon)
- [Horizon World Map Releases](https://github.com/horizon-rust/horizon-worldmap/releases)

---

# World Map для Horizon

<p align="center">
  <b>Нравится мод? Он бесплатный, его делает один человек. Донат помогает выпускать обновления.</b><br><br>
  <a href="https://donatello.to/luminaaa"><img alt="Поддержать автора" src="https://img.shields.io/badge/Поддержать%20автора-Donatello-ff5e5b?style=for-the-badge&logo=githubsponsors&logoColor=white"></a>
</p>

Полноэкранная карта, которая рисуется сама по мере исследования, для
[Horizon](https://playhorizon.dev) (Minecraft: Java Edition 26.4.1 на Rust). Нативный мод.

## Возможности

- **Карта запоминает мир.** Увиденная местность остаётся на карте после выхода: отдельно для каждого мира, измерения и пещерного слоя, в цветах обычных карт Minecraft.
- **Плавно.** Инерционное перетаскивание мышью, приближение колесом к курсору, сглаживание при отдалении без мерцания.
- **Пещерные слои.** Под крышей, в пещере и в Незере карта показывает пол вокруг вас: режим *layered* (каждые 16 блоков высоты) или *full*, с ползунком *Top Y* (`-64` до `319`).
- **Миникарта** в углу экрана: поворачивается за взглядом (со сторонами света) или держит север сверху; показывает метки, других игроков, пещеры и смену дня и ночи. Угол и размер настраиваются в **Настройки > Моды > World Map**; `N` скрывает/показывает её, `Z` меняет масштаб.
- **Метки и группы.** Правый клик открывает меню с горячими клавишами (создать, переименовать, 16 цветов, 3 формы, телепорт `/tp`, скрыть, поделиться, удалить). Метки видны в мире с названием и расстоянием; при смерти метка ставится автоматически. Список меток (`L`) поддерживает поиск, группы и **Export/Import** (`exports/waypoints.txt` и `exports/import.txt`, включая формат других карт).
- **Поделиться меткой** можно через меню метки или командой `/wp share <номер> <игрок>` (личным сообщением) / `all` (в общий чат): у игрока с модом появляется кнопка `[Добавить]`.
- **Команды `/wp`**: `add [имя]`, `del [имя или номер]`, `rename <номер> <имя>`, `list`, `share`, `clear confirm`.
- **Дополнительно:** переключение измерений с пересчётом координат Незера, биом под курсором, переход к координатам (`J`), сетка чанков (`G`), след игрока, экспорт карты в PNG, русский интерфейс.

## Установка

1. **Через Horizon Launcher (рекомендуется):** откройте вкладку **Моды** (или [playhorizon.dev/mods](https://playhorizon.dev/mods)), найдите **World Map** (или добавьте репозиторий через *Add from GitHub*), нажмите **Установить**, включите мод и соберите инстанс.
2. **Вручную (`.hmod`):** скачайте `.hmod` из [Releases](https://github.com/horizon-rust/horizon-worldmap/releases), поместите в `horizon-native-mods/` в папке игры, включите мод в лаунчере (или добавьте `mod.worldmap:true` в `horizon-mods.txt`) и запустите игру.

Нативные моды работают с правами вашего пользователя и собираются под конкретную ревизию Horizon (см. `mod/horizon-mixin.toml`).

## Файлы и лицензия

Карты и метки хранятся в `config/worldmap/<мир>/` в папке игры. Лицензия [MIT](LICENSE). Мод построен на [Horizon](https://github.com/horizon-rust/horizon) (MIT) и [horizon-mixins](https://github.com/horizon-rust/horizon-mixins) (MIT) и не связан с Mojang, Microsoft или авторами других карт.

## Поддержать

<p align="center">
  World Map бесплатный и с открытым кодом. Если он вам полезен, донат очень поможет. Спасибо!<br><br>
  <a href="https://donatello.to/luminaaa"><img alt="Поддержать автора" src="https://img.shields.io/badge/Поддержать%20автора-Donatello-ff5e5b?style=for-the-badge&logo=githubsponsors&logoColor=white"></a>
</p>

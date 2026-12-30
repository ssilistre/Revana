# Revana

Host a browser strategy game where players build towns, trade resources and fight for territory across a shared map. Revana takes inspiration from Travian.

[Explore the game](https://ssilistre.github.io/Revana/) · [Install locally](#local-installation) · [Türkçe](README.tr.md) · [Français](README.fr.md) · [Deutsch](README.de.md)

## From a capital to a second town

Choose the Empire, the Guild or the Order. Each faction has its own buildings and units. Here's how the Empire's main building changes as you upgrade it.

| ![Town Hall before the final upgrade](default/1/b7.png) | ![Castle at level 10](default/1/b22.png) |
| --- | --- |
| Town Hall · levels 1–9 | Castle · level 10 |

To [found another town](app/Controllers/MapController.php), raise your capital's main building to level 10 and train **10 colonists** there. Pick an unoccupied resource tile on `/map` and name the settlement. Founding it consumes those colonists and counts toward the server's town limit.

## Local installation

The preview on GitHub Pages introduces the game. To play, run the PHP application with Composer and MariaDB 10.3+ or MySQL 8+. The [installer](app/Services/InstallService.php) checks for PHP 8.0+ with `mysqli`, `pdo`, `pdo_mysql`, `session`, `gd` and `mbstring`.

In your database client, create an empty database for this installation. Use an account that can create and modify its tables.

```sql
CREATE DATABASE revana CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

In a fresh checkout, the [schema](revana.sql) is named `revana.sql`. The wizard looks for `devana.sql`, so the commands below make a local copy. **Leave the import to the wizard.**

```bash
git clone https://github.com/ssilistre/Revana.git
cd Revana
composer install
mkdir -p tmp/logs
cp revana.sql devana.sql
php -S localhost:8081 index.php
```

1. Open `http://localhost:8081/install`. PHP needs write access to `tmp/` and permission to create `config.ini` and `install.lock` in the project root.
2. Set the game title and enter the connection details for `revana`. The [wizard](app/Controllers/InstallController.php) imports the schema and map, applies migrations and writes `config.ini`.
3. Create the administrator account, choose a faction and name the capital. Check that `install.lock` exists, then sign in at `/login` and visit `/towns` to see the capital.

Use the built-in server only for local development. On Apache or Nginx, route application requests to `index.php` and block web access to configuration, SQL and lock files. Keep `config.ini` out of Git. It contains the database credentials. Removing `install.lock` reopens the installer.

## Running a season

In `/admin`, check the active season, review the map and set the registration policy before inviting players. The [migrations](app/Services/MigrationService.php) seed a 30-day season if there isn't one yet. Administrators can manage accounts, bots, barbarian camps, premium packages, duplicate IP rules and mail settings.

Players balance crops, lumber, stone, iron and gold against storage limits and trade with other players or NPCs. Each faction has 22 building types and 13 unit types. Queue construction, train troops, forge weapons and follow battle reports. Alliances can sign pacts or declare war. Coordinate in forums, chat or private messages, then check daily and weekly missions and achievements.

<details>
<summary>Code, languages and database tables</summary>

[Fat-Free Framework](https://fatfreeframework.com/) loads the [routes](routes.ini). Composer maps `Devana\` to [app/](app/), where controllers call services and models. The [templates](ui/) use JavaScript and [theme assets](default/). [Translations](language/) cover English, German, French, Italian, Dutch, Romanian and Turkish.

- `users`, `towns`, `factions`, `alliances` and `map` hold the world state. `config` stores runtime settings.
- `buildings`, `units` and `weapons` define the faction catalogs.
- [GameTickService](app/Services/GameTickService.php) processes construction (`c_queue`), training (`u_queue`), forging (`w_queue`), army movements (`a_queue`) and trades (`t_queue`).
- [Authentication](app/Services/AuthService.php) limits failed sign-ins. [Request handling](index.php) includes role and CSRF checks.

</details>

## License and feedback

The [Revana Game Engine License](LICENSE) allows free personal and commercial use and deployment. Keep the copyright notice, terms and visible project credit such as “Powered by Revana”. Modification and redistribution require express written permission. Future versions may have different commercial terms.

Use [GitHub Issues](https://github.com/ssilistre/Revana/issues) for bugs and feature requests. Contact the author on GitHub for licensing inquiries.

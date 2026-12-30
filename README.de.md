# Revana

Betreibe ein Strategiespiel im Browser, in dem die Spieler auf einer gemeinsamen Karte Städte gründen, Rohstoffe handeln und um Gebiete kämpfen. Revana orientiert sich an Travian.

[Spiel ansehen](https://ssilistre.github.io/Revana/) · [Lokal installieren](#lokale-installation) · [English](README.md) · [Türkçe](README.tr.md) · [Français](README.fr.md)

## Von der Hauptstadt zur zweiten Stadt

Wähle das Imperium, die Gilde oder den Orden. Jede Fraktion hat eigene Gebäude und Einheiten. So verändert sich das Hauptgebäude des Imperiums beim Ausbau.

| ![Rathaus des Imperiums](default/1/b7.png) | ![Burg auf Stufe 10](default/1/b22.png) |
| --- | --- |
| Rathaus · Stufen 1–9 | Burg · Stufe 10 |

Um [eine weitere Stadt zu gründen](app/Controllers/MapController.php), baue das Hauptgebäude deiner Hauptstadt auf Stufe 10 aus und bilde dort **10 Siedler** aus. Wähle auf `/map` ein freies Rohstofffeld und gib der Stadt einen Namen. Bei der Gründung verlassen die zehn Siedler die Hauptstadt. Die neue Stadt zählt zum Stadtlimit des Servers.

## Lokale Installation

Auf GitHub Pages findest du eine Vorschau. Zum Spielen brauchst du die PHP-Anwendung mit Composer sowie MariaDB 10.3+ oder MySQL 8+. Der [Installationsassistent](app/Services/InstallService.php) prüft, ob PHP 8.0+ und die Erweiterungen `mysqli`, `pdo`, `pdo_mysql`, `session`, `gd` und `mbstring` vorhanden sind.

Lege im Datenbankclient eine leere Datenbank für das Spiel an. Verwende für die Installation ein Konto, das darin Tabellen anlegen und ändern darf.

```sql
CREATE DATABASE revana CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Im Repository heißt die [Schemadatei](revana.sql) `revana.sql`. Der Assistent erwartet `devana.sql`. Die folgenden Befehle legen dafür im frisch geklonten Projekt eine Kopie an. **Den Import übernimmt der Assistent.**

```bash
git clone https://github.com/ssilistre/Revana.git
cd Revana
composer install
mkdir -p tmp/logs
cp revana.sql devana.sql
php -S localhost:8081 index.php
```

1. Öffne `http://localhost:8081/install`. PHP muss in `tmp/` schreiben und im Projektverzeichnis `config.ini` und `install.lock` anlegen können.
2. Gib den Spieltitel und die Verbindungsdaten für `revana` ein. Der [Assistent](app/Controllers/InstallController.php) importiert das Schema und die Karte, führt die Migrationen aus und schreibt `config.ini`.
3. Erstelle das Administratorkonto, wähle eine Fraktion und benenne deine Hauptstadt. Prüfe, ob `install.lock` existiert. Melde dich unter `/login` an und rufe deine Hauptstadt über `/towns` auf.

Verwende den integrierten PHP-Server nur für die lokale Entwicklung. Leite Anfragen an die Anwendung bei Apache oder Nginx an `index.php` weiter. Sperre den Webzugriff auf Konfigurationsdateien, SQL-Dateien und die Sperrdatei. Nimm `config.ini` wegen der Datenbankzugangsdaten nicht in Git auf. Das Löschen von `install.lock` aktiviert den Assistenten erneut.

## Eine Saison verwalten

Prüfe unter `/admin` die aktive Saison, die Karte und die Registrierungsregeln, bevor du Spieler einlädst. Die [Migrationen](app/Services/MigrationService.php) legen eine Saison von 30 Tagen an, falls noch keine existiert. Im Adminbereich verwaltest du auch Konten, Bots, Barbarenlager, Premiumpakete, Regeln für gemeinsam genutzte IP-Adressen und den Mailversand.

Plane die Produktion von Getreide, Holz, Stein, Eisen und Gold nach deiner Lagerkapazität und handle mit anderen Spielern oder NPCs. Jede Fraktion hat 22 Gebäudetypen und 13 Einheitentypen. Gib Bauaufträge, bilde Truppen aus, schmiede Waffen und lies Kampfberichte. Allianzen können Pakte schließen oder Kriege erklären. Stimme dich über Foren, Chat und private Nachrichten ab und verfolge deine täglichen und wöchentlichen Missionen sowie deine Erfolge.

<details>
<summary>Code, Sprachen und Datenbanktabellen</summary>

Das [Fat-Free Framework](https://fatfreeframework.com/) lädt die [Routen](routes.ini). Composer ordnet den Namensraum `Devana\` dem Verzeichnis [app/](app/) zu. Dort greifen Controller auf Dienste und Modelle zu. Die [Vorlagen](ui/) verwenden JavaScript und [Designdateien](default/). Die [Sprachdateien](language/) umfassen Englisch, Deutsch, Französisch, Italienisch, Niederländisch, Rumänisch und Türkisch.

- `users`, `towns`, `factions`, `alliances` und `map` speichern den Zustand der Spielwelt. `config` enthält die Spieleinstellungen.
- `buildings`, `units` und `weapons` legen die Kataloge der Fraktionen fest.
- [GameTickService](app/Services/GameTickService.php) verarbeitet Warteschlangen für Bau (`c_queue`), Ausbildung (`u_queue`), Schmiede (`w_queue`), Truppenbewegungen (`a_queue`) und Handel (`t_queue`).
- Der [Anmeldedienst](app/Services/AuthService.php) begrenzt fehlgeschlagene Anmeldeversuche. Bei der [Verarbeitung von Anfragen](index.php) prüft die Anwendung Rollen und CSRF-Tokens.

</details>

## Lizenz und Rückmeldungen

Die [Revana Game Engine License](LICENSE) erlaubt die kostenlose private und kommerzielle Nutzung und Bereitstellung. Behalte den Urheberrechtshinweis, die Bedingungen und einen sichtbaren Projekthinweis wie „Powered by Revana“ bei. Änderungen und Weitergabe erfordern eine ausdrückliche schriftliche Erlaubnis. Für künftige Versionen können andere kommerzielle Bedingungen gelten.

Melde Fehler und Funktionswünsche über [GitHub Issues](https://github.com/ssilistre/Revana/issues). Wende dich bei Lizenzfragen auf GitHub an den Autor.

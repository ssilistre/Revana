# Revana

Hébergez un jeu de stratégie sur navigateur où les joueurs bâtissent des villes, échangent des ressources et se disputent des territoires sur une carte commune. Revana s’inspire de Travian.

[Découvrir le jeu](https://ssilistre.github.io/Revana/) · [Installer en local](#installation-locale) · [English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md)

## De la capitale à la deuxième ville

Choisissez l’Empire, la Guilde ou l’Ordre. Chaque faction possède ses propres bâtiments et unités. Voici comment évolue le bâtiment principal de l’Empire.

| ![Hôtel de ville de l’Empire](default/1/b7.png) | ![Château au niveau 10](default/1/b22.png) |
| --- | --- |
| Hôtel de ville · niveaux 1 à 9 | Château · niveau 10 |

Pour [fonder une autre ville](app/Controllers/MapController.php), amenez le bâtiment principal de la capitale au niveau 10 et formez-y **10 colons**. Sur `/map`, choisissez une case de ressources libre et nommez la ville. Les dix colons quittent alors la capitale. La nouvelle ville compte dans la limite fixée par le serveur.

## Installation locale

La page GitHub Pages présente le jeu. Pour jouer, lancez l’application PHP avec Composer et MariaDB 10.3+ ou MySQL 8+. [L’assistant](app/Services/InstallService.php) vérifie la présence de PHP 8.0+ et des extensions `mysqli`, `pdo`, `pdo_mysql`, `session`, `gd` et `mbstring`.

Dans votre client SQL, créez une base vide dédiée au jeu. Utilisez un compte autorisé à y créer et modifier des tables.

```sql
CREATE DATABASE revana CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Le [schéma](revana.sql) du dépôt porte le nom `revana.sql`. L’assistant attend `devana.sql`. Les commandes suivantes en créent une copie locale dans un nouveau clone. **Laissez l’assistant importer le schéma.**

```bash
git clone https://github.com/ssilistre/Revana.git
cd Revana
composer install
mkdir -p tmp/logs
cp revana.sql devana.sql
php -S localhost:8081 index.php
```

1. Ouvrez `http://localhost:8081/install`. PHP doit pouvoir écrire dans `tmp/` et créer `config.ini` et `install.lock` à la racine du projet.
2. Saisissez le titre du jeu et les paramètres de connexion à la base `revana`. [L’assistant](app/Controllers/InstallController.php) importe le schéma et la carte, applique les migrations et écrit `config.ini`.
3. Créez le compte administrateur, choisissez une faction et nommez votre capitale. Vérifiez que `install.lock` existe, connectez-vous sur `/login` et ouvrez `/towns` pour retrouver la capitale.

Réservez le serveur intégré de PHP au développement local. Avec Apache ou Nginx, dirigez les requêtes de l’application vers `index.php` et bloquez l’accès web aux fichiers de configuration, aux scripts SQL et au fichier de verrouillage. Gardez `config.ini` hors de Git, car il contient les identifiants de la base. Supprimer `install.lock` réactive l’assistant.

## Gérer une saison

Dans `/admin`, vérifiez la saison en cours, la carte et les règles d’inscription avant d’inviter les joueurs. Les [migrations](app/Services/MigrationService.php) créent une saison de 30 jours si aucune n’existe. Le panneau permet aussi de gérer les comptes, les bots, les camps barbares, les offres premium, les règles de partage d’adresse IP et les paramètres de messagerie.

Adaptez la production de céréales, de bois, de pierre, de fer et d’or aux capacités de stockage. Commercez avec les autres joueurs ou les PNJ. Chaque faction dispose de 22 types de bâtiments et de 13 types d’unités. Planifiez les constructions, formez les troupes, forgez des armes et consultez les rapports de bataille. Les alliances peuvent conclure des pactes ou déclarer la guerre. Coordonnez-vous par forum, chat ou message privé et suivez vos missions quotidiennes, vos missions hebdomadaires et vos succès.

<details>
<summary>Code, langues et tables de la base de données</summary>

[Fat-Free Framework](https://fatfreeframework.com/) charge les [routes](routes.ini). Composer associe l’espace de noms `Devana\` au dossier [app/](app/), où les contrôleurs appellent les services et les modèles. Les [gabarits](ui/) utilisent JavaScript et les [ressources du thème](default/). Les [traductions](language/) couvrent l’anglais, l’allemand, le français, l’italien, le néerlandais, le roumain et le turc.

- `users`, `towns`, `factions`, `alliances` et `map` conservent l’état du monde. `config` regroupe les paramètres du jeu.
- `buildings`, `units` et `weapons` définissent les catalogues de chaque faction.
- [GameTickService](app/Services/GameTickService.php) traite les files de construction (`c_queue`), de formation (`u_queue`), de forge (`w_queue`), de déplacement des armées (`a_queue`) et de commerce (`t_queue`).
- Le [service d’authentification](app/Services/AuthService.php) limite les échecs de connexion. Le [traitement des requêtes](index.php) comprend des contrôles de rôle et des vérifications CSRF.

</details>

## Licence et retours

La [Revana Game Engine License](LICENSE) autorise gratuitement l’utilisation et le déploiement à titre personnel ou commercial. Conservez la mention de copyright, les conditions et un crédit visible tel que « Powered by Revana ». Toute modification ou redistribution nécessite une autorisation écrite expresse. Les conditions commerciales des versions futures peuvent changer.

Signalez un problème ou proposez une fonctionnalité sur [GitHub Issues](https://github.com/ssilistre/Revana/issues). Pour les questions de licence, contactez l’auteur sur GitHub.

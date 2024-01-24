## config.toml

### `config-version`
- **Description**: Indique la version de la configuration utilisée.
- **Valeur**: `1`

### `verbose`
- **Description**: Active ou désactive le mode verbeux.
- **Valeur**: `false`

### `island-starter`
#### `island-starter.example-schem`
- **Description**: Configuration de la schematic de démarrage pour les îles. La clé `example-schem` est utilisée pour référencer cette configuration dans `island.create.default-schem-key`.
##### `island-starter.example-schem.worlds`
###### `island-starter.example-schem.worlds.sky-overworld`
- **name**: Nom de la schematic pour le monde sky-overworld.
- **schematic**: Chemin vers le fichier schematic `0.schem`.
- **height**: Hauteur de la schematic de l'île (0).

###### `island-starter.example-schem.worlds.sky-nether`
- **name**: Nom de la schematic pour le sky-nether.
- **schematic**: Chemin vers le fichier schematic `default.schem`.
- **height**: Hauteur de la schematic de l'île dans le Nether (64).

### `settings`
#### `settings.global`
##### `settings.global.cache`
- **update-timer-seconds**: Fréquence de mise à jour du cache (60 secondes).

#### `settings.player`
##### `settings.player.island`
###### `settings.player.island.delete`
- **Description**: Paramètres appliqués lors de la suppression ou lorsqu'un joueur est retiré d'une île.
  - **clear-inventory**: Effacer l'inventaire du joueur (`true`).
  - **clear-enderchest**: Effacer le contenu du coffre de l'Ender (`true`).
  - **clear-experience**: Réinitialiser les points d'expérience (`true`).

### `worlds`
- **Description**: Définit les configurations des mondes. La clé `sky-overworld` et/ou `sky-nether` est utilisée pour créer le nom du nouveau monde.

#### `worlds.sky-overworld`

- **environment**: Type d'environnement du monde (`NORMAL`, `NETHER`, `END`).
- **nether-portal**: Destination des portails du Nether (`sky-nether`).
- **end-portal-tp**: Destination des portails de l'End (`sky-nether`).

#### `worlds.sky-nether`
- **environment**: Type d'environnement du monde (`NORMAL`, `NETHER`, `END`).
- **nether-portal**: Destination des portails vers le monde survie (`sky-overworld`).
- **end-portal-tp**: Destination des portails de l'End dans le Nether (`sky-overworld`).

### `sgbd`
#### `sgbd.mariadb`
- **hostname**: Adresse du serveur de base de données (`127.0.0.1`).
- **password**: Mot de passe (`password`).
- **database**: Nom de la base de données (`skyllia`).
- **host**: Port du serveur (`3306`).
- **version**: Version de la configuration de la base de données (`1`).
- **maxPool**: Nombre maximal de connexions dans le pool (`5`).
- **username**: Nom d'utilisateur (`root`).
- **useSSL**: Utilisation de SSL (`false`).
- **timeOut**: Délai maximum pour les opérations (`500`).

### `island`
#### `island.create`
- **default-schem-key**: Clé de la schematic par défaut (`example-schem`).

### `island-types`
#### `island-types.example`
- **size**: Taille de l'île (`50`).
- **name**: Nom du type d'île (`example`).
- **max-members**: Nombre maximal de membres (`3`).

### `config`
- **max-island**: Nombre maximal d'îles créables sur le serveur (`100`).
- **region-distance-per-island**: Distance de région par île (`1`).

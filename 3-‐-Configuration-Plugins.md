## config.toml

### `config-version`
- **Description**: Indique la version de la configuration utilisée.
- **Valeur**: `3`

### `verbose`
- **Description**: Active ou désactive le mode verbeux.
- **Valeur**: `false`

### `island-starter`
#### `island-starter.[type_schem]`
- **Description**: Configuration de la schematic de démarrage pour les îles. La clé `example-schem` est utilisée pour référencer cette configuration dans `island.create.default-schem-key`.
##### `island-starter.[type_schem].worlds`
###### `island-starter.[type_schem].worlds.[world_name]`
- **schematic**: Chemin vers le fichier schematic `0.schem`.
- **height**: Hauteur de la schematic de l'île (0).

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

#### `worlds.[world_name]`

- **environment**: Type d'environnement du monde (`NORMAL`, `NETHER`, `THE_END`).
##### ``worlds.[world_name].portal-nether``
- **enable**: Activer le portail
- **direction**: Monde lequel le portail téléporte la personne


### `sgbd`
#### `sgbd.mariadb`
- **hostname**: Adresse du serveur de base de données (`127.0.0.1`).
- **password**: Mot de passe (`password`).
- **database**: Nom de la base de données (`skyllia`).
- **port**: Port du serveur (`3306`).
- **version**: Version de la configuration de la base de données (`1`).
- **maxPool**: Nombre maximal de connexions dans le pool (`5`).
- **username**: Nom d'utilisateur (`root`).
- **useSSL**: Utilisation de SSL (`false`).
- **timeOut**: Délai maximum pour les opérations (`500`).

### `island`
#### `island.create`
- **[type_schem]**: Clé de la schematic par défaut (`example-schem`).

### `island-settings`
#### `island-settings.[type_schem]`
- **size**: Taille de l'île (`50`).
- **name**: Nom du type d'île (`[type_schem]`).
- **max-members**: Nombre maximal de membres (`3`).

### `config`
- **max-island**: Nombre maximal d'îles créables sur le serveur (`100`).
- **region-distance-per-island**: Distance de région par île (`1`).
- **suppress-warning-nether-end-world-enabled** : Permet de ne plus afficher la proposition de désactiver le monde Nether et End Vanilla (`false`).
#### `config.optimization`
- **delete-chunk-perimeter-island** : Au lieu de nettoyer la région entière, il permet de supprimer l'ile sur la taille de l'ile au moment de cette suppression. Moins efficace, mais fait moins lag (`false`).

Cette page explique comment créer **ta propre schematic d’île** pour Skyllia, en utilisant le système interne de schematics (JSON) et la configuration `schematics.toml`.

---

## 1. Objectif

L’objectif est de :

1. Construire une île “modèle” en jeu.
2. La sauvegarder en schematic JSON via `/skylliaadmin schematic`.
3. La déclarer dans `schematics.toml` comme **type d’île** (ex: `starter_island`).
4. Permettre aux joueurs de créer une île avec `/island create starter_island` (ou commande équivalente).

---

## 2. Pré-requis

* Skyllia est installé et fonctionne.
* Tu as accès aux fichiers du serveur (`plugins/Skyllia/...`).
* Tu as les permissions suivantes :

| Permission                                 | Usage                                                                                |
| ------------------------------------------ | ------------------------------------------------------------------------------------ |
| `skyllia.admins.commands.island.schematic` | Utiliser la commande admin pour créer une schematic.                                 |
| `skyllia.island.command.create`            | Utiliser la commande de création d’île.                                              |
| `skyllia.island.command.create.<type>`     | Créer une île d’un type précis (ex: `skyllia.island.command.create.starter_island`). |

---

## 3. Étape 1 – Préparer l’île modèle

1. Va dans le monde correspondant à tes îles (ex: `sky-overworld`).
2. Construis **l’île modèle** que tu veux utiliser comme base :

   * Blocks, coffres, panneaux, spawners, décorations, etc.
   * Tu peux aussi placer des entités (armor stands, mobs, etc.) si tu veux les sauvegarder.

> ⚠️ L’île doit être dans une zone “propre”, loin des autres constructions, pour éviter de capturer des blocs / entités parasites.

---

## 4. Étape 2 – Sélectionner la zone (pos1 / pos2)

Skyllia utilise un système de sélection cuboïde basé sur deux positions :

* `pos1` = premier coin du cuboïde
* `pos2` = coin opposé

### Commandes

En jeu, avec un compte ayant la permission :

```text
/skylliaadmin schematic pos1
/skylliaadmin schematic pos2
```

1. Place-toi au premier coin de ta sélection → `/skylliaadmin schematic pos1`
2. Place-toi au coin opposé (en diagonale) → `/skylliaadmin schematic pos2`

**Important :**

* `pos1` et `pos2` doivent être dans **le même monde**.
* Le volume sauvegardé sera **tous les blocs entre pos1 et pos2**, limites incluses.

---

## 5. Étape 3 – Choisir le point de spawn de l’île

Le système de schematic de Skyllia enregistre aussi une **position d’origine** (spawn de l’île), qui sera utilisée comme référence pour :

* La téléportation du joueur à la création.
* Le placement de l’île au centre de la région.

👉 Pour cela, **place-toi au point où tu veux que les joueurs spawn** sur l’île (souvent le centre de l’île, sur un bloc solide), puis tu lanceras la sauvegarde à partir de cette position.

> ⚠️ Le code vérifie que le `spawnLocation` est **à l’intérieur** de la sélection (entre pos1 et pos2).
> Si ce n’est pas le cas, la commande échouera avec une erreur interne.

---

## 6. Étape 4 – Sauvegarder la schematic

Commande :

```text
/skylliaadmin schematic save <nom_schematic>
```

Depuis ton **point de spawn** (voir étape 3), ex :

```text
/skylliaadmin schematic save starter_overworld
```

Ce que fait la commande :

1. Vérifie que `pos1` et `pos2` sont définis pour ton joueur.
2. Lance le traitement sur le **region thread** approprié.
3. Parcourt tous les blocs dans la zone :

   * Sauvegarde les `BlockData` via `getBlockData().getAsString()` (palette + RLE).
   * Sauvegarde les **tile entities** :

     * Coffres / conteneurs : inventaire en Base64.
     * Panneaux : texte, couleur, glow.
     * Spawners : type, délais, range, etc.
4. Parcourt les **entités** dans la zone (sauf joueurs) et enregistre :

   * Type
   * Position relative
   * Yaw / pitch
   * Snapshot quand c’est possible.
5. Sauvegarde le tout dans un fichier JSON.

### Emplacement du fichier

Le fichier est créé ici :

```text
plugins/Skyllia/schematics/<nom_schematic>.json
```

Par exemple :

```text
plugins/Skyllia/schematics/starter_overworld.json
```

Un message de langue `island.admin.schematic.save-success` sera envoyé au joueur si tout se passe bien.

---

## 7. Étape 5 – Déclarer la schematic dans `schematics.toml`

Une fois le fichier JSON créé, il faut lier cette schematic à un **type d’île** dans la configuration.

### Structure générale

Fichier : `plugins/Skyllia/config/schematics.toml`

Le `SchematicConfigManager` lit des clés de la forme :

```text
<islandType>.<worldName>
```

Exemples typiques :

* `starter_island.sky-overworld`
* `starter_island.sky-nether`
* `starter_island.sky-end`

### Exemple simple (une seule schematic pour l’overworld)

```toml
[starter_island.sky-overworld]
schematic = "./schematics/starter_overworld.json"
height = 90.0
ignore-air-blocks = true
copy-entities = true
plugin = "Internal"
```

#### Signification des champs

* `schematic`
  Chemin du fichier schematic.

  * Pour le format interne JSON : **chemin relatif** depuis le dossier de Skyllia.
  * Exemple : `"./schematics/starter_overworld.json"`

* `height`
  Hauteur (Y) à laquelle l’île sera collée.
  Le plugin calcule le centre de la région (X/Z) puis place la schematic à cette hauteur.

* `ignore-air-blocks`

  * `true` : les blocs d’air de la schematic ne remplacent pas les blocs existants.
  * `false` : tout le volume est remplacé, air compris.

* `copy-entities`

  * `true` : les entités sauvegardées (armor stands, mobs, etc.) sont recollées.
  * `false` : seules les blocs sont collés.

* `plugin`
  Le moteur utilisé pour coller la schematic :

  * `"Internal"` → utilise le système JSON interne de Skyllia (celui généré par `/skylliaadmin schematic save`).
  * `"WorldEdit"` → pour des `.schem` via WorldEdit (si configuré de ton côté).

> 💡 Si tu utilises la commande interne `/skylliaadmin schematic save`, utilise `plugin = "Internal"` et extension `.json`.

### Multi-monde pour un même type d’île

Tu peux définir plusieurs monde pour un même type d’île :

```toml
[starter_island.sky-overworld]
schematic = "./schematics/starter_overworld.json"
height = 90.0
ignore-air-blocks = true
copy-entities = true
plugin = "Internal"

[starter_island.sky-nether]
schematic = "./schematics/starter_nether.json"
height = 60.0
ignore-air-blocks = true
copy-entities = false
plugin = "Internal"

[starter_island.sky-end]
schematic = "./schematics/starter_end.json"
height = 80.0
ignore-air-blocks = true
copy-entities = false
plugin = "Internal"
```

Lors de la création de l’île, Skyllia va :

1. Récupérer toutes les entrées `[starter_island.<monde>]`.
2. Pour chaque monde :

   * Calculer le centre de région.
   * Placer la schematic correspondante à la `height` configurée.

---

## 8. Étape 6 – Lier le type d’île dans `islands.toml`

La commande `/island create` ne se base pas uniquement sur `schematics.toml`.
Elle récupère aussi un **IslandSettings** via `IslandUtils.getIslandSettings(schemKey)` (fichier `islands.toml`).

Donc pour que ton type `starter_island` soit utilisable :

1. Il doit exister dans `schematics.toml` (cf. ci-dessus).
2. Il doit avoir une entrée correspondante dans `islands.toml` (nom exact `starter_island`).

*(Je ne vois pas ici le contenu de `islands.toml` dans ton snippet, donc adapte ce bloc à ton format actuel. L’idée : même nom d’île partout.)*

---

## 9. Étape 7 – Utiliser la schematic en jeu

Une fois :

* La schematic JSON créée,
* `schematics.toml` configuré,
* `islands.toml` configuré,
* les permissions correctement données,

un joueur peut créer une île avec :

```text
/island create starter_island
```

Logique interne :

1. Vérifie si le joueur a déjà une île.
2. Vérifie les permissions :

   * `skyllia.island.command.create`
   * `skyllia.island.command.create.starter_island`
3. Récupère les schematics pour `starter_island` depuis `schematics.toml`.
4. Crée l’île (`createIsland` + enregistrement en BDD).
5. Pour chaque monde configuré :

   * Calcule le centre de région (`RegionHelper.getCenterRegion(...)`).
   * Applique la hauteur (`height`).
   * Colle la schematic via le plugin choisi (`Internal` / `WorldEdit`).
6. Pour le premier monde :

   * Place le home (`/is home`).
   * Ajoute le joueur comme OWNER.
   * Applique les permissions de rôle.
   * Téléporte le joueur au spawn.
   * Applique un world border perso.
7. Envoie le message `island.create-finish`.

---

## 10. Détails techniques (pour les curieux)

* **Format interne JSON** (`SchematicDTO`) contient :

  * `origin` : position (x,y,z) du spawn à l’intérieur de la schematic.
  * `size` : dimensions (dx, dy, dz).
  * `palette` : liste de `BlockData` sous forme de string.
  * `blocks` : liste compressée `[indexPalette, runLength]` (RLE).
  * `blockEntities` : conteneurs, panneaux, spawners avec données spécifiques.
  * `entities` : entités (hors joueurs) avec snapshot.

* La sauvegarde ne peut se faire que si `pos1` et `pos2` sont **propriétés du même region thread** (Folia/Bloom) :
  le code vérifie `Bukkit.isOwnedByCurrentRegion(pos1)` et `pos2` avant de continuer.

---

## 11. Erreurs fréquentes & solutions

* **Rien ne se passe quand je fais `/skylliaadmin schematic save`**
  → Vérifie :

  * Que tu as bien fait `pos1` **et** `pos2`.
  * Que tu as la permission `skyllia.admins.commands.island.schematic`.
  * Que le spawn (ta position au moment de `save`) est bien **dans** la sélection.

* **`spawnLocation must be inside the selection box.` en console**
  → Mets-toi au centre de l’île (dans le volume sélectionné) avant de lancer `save`.

* **`island.schematic-not-exist` lors de `/island create`**
  → Le `schemKey` demandé n’existe pas dans `schematics.toml` ou aucun monde n’est configuré pour cette île.

* **`island.type-not-exist` lors de `/island create`**
  → Le type d’île n’existe pas dans `islands.toml` (pas d’`IslandSettings` associé à ce `schemKey`).

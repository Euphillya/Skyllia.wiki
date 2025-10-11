SkylliaChallenge permet d’ajouter des **défis personnalisés** à votre serveur Skyblock (Skyllia).
Chaque défi est défini dans un fichier **YAML** dans le dossier :

```
plugins/SkylliaChallenge/challenges/
```

Chaque fichier correspond à **un défi** (ex : `farmer_1.yml`).

---

## 🧱 Structure d’un fichier YAML

```yaml
id: "skyllia:farmer_1"         # Identifiant unique (NamespacedKey)
name: "<yellow>Farmer I"       # Nom affiché dans le GUI (MiniMessage supporté)
lore:                          # Description du défi (affichée dans le lore)
  - "Récoltez 64 Blé sur votre île."

requirements:                  # Conditions pour valider le défi
  - "ITEM:WHEAT 64"            # Avoir 64 Blé dans l'inventaire

rewards:                       # Récompenses
  - "ITEM:DIAMOND 3"           # Donne 3 Diamants
  - "CMD:broadcast %player% a terminé &aFarmer I&f !"  # Commande exécutée

maxTimes: 1                   # Nombre max de validations (1 = unique / -1 = infini)
broadcast: true               # Diffusion à tout le serveur
showInGui: true               # Affiché dans le menu

gui:                          # Position dans le menu
  page: 1
  row: 2                      # Ligne (1 à 6)
  column: 5                   # Colonne (1 à 9)

item: "HAY_BLOCK"             # Item affiché dans le menu
amount: 1
itemLore: []                  # Lignes supplémentaires optionnelles dans le lore GUI
```

---

## 🎯 Liste des Requirements Disponibles

| Type d'objectif                        | Syntaxe                                                                 | Description                                                                 |
|---------------------------------------|------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| **Item simple dans l’inventaire**     | `ITEM:<MATERIAL> <quantité>`                                          | Vérifie uniquement le type de l'item (ex: `ITEM:WHEAT 64`)                |
| **Item custom (versions ≤ 1.21.3)**   | `ITEM:<MATERIAL> <quantité> <nom_affiche> <customModelData>`          | Vérifie `Material + CustomModelData` (ex: `ITEM:CARROT 64 CAROTTE_RARE 12345`) |
| **Item custom (versions ≥ 1.21.4)**   | `ITEM:<MATERIAL> <quantité> <namespace:model>`                        | Vérifie `Material + ItemModel` (ex: `ITEM:STICK 1 mypack:weapons/golden_stick`) |
| **Entités à proximité**               | `NEAR:<ENTITY> <nombre> <rayon>`                                      | Ex: `NEAR:COW 5 10` → 5 vaches à moins de 10 blocs                        |
| **Effet de potion actif**             | `POTION:<TYPE> <data> <quantité>`                                     | Ex: `POTION:SPEED 0 1`                                                     |
| **Argent Vault du joueur**           | `ECO:<montant>`                                                       | Ex: `ECO:5000`                                                             |
| **Argent en banque d’île (SkylliaBank)** | `BANK:<montant>`                                                     | Ex: `BANK:10000`                                                           |

> ℹ️ **Rappel sur les items custom :**
> - **Serveur ≤ 1.21.3 → utilisez `CustomModelData`**
> - **Serveur ≥ 1.21.4 → préférez `ItemModel`**
> - Si vous ne savez pas quoi choisir → utilisez `CustomModelData`


---

## 🎁 Liste des Rewards Disponibles

| Reward                    | Syntaxe                      | Effet                              |
| ------------------------- | ---------------------------- | ---------------------------------- |
| **Donner un item**        | `ITEM:<MATERIAL> <quantité>` | Donne des items au joueur          |
| **Exécuter une commande** | `CMD:<commande>`             | `%player%` et `%island%` remplacés |

---

## 📐 Placement dans le GUI

Le GUI fonctionne en **grille de 6 lignes × 9 colonnes** :

```
Ligne 1 : [1,1] [1,2] [1,3] ... [1,9]
Ligne 2 : [2,1] [2,2] ... [2,9]
...
Ligne 6 : [6,1] [6,2] ... [6,9]
```

Exemple : pour mettre le défi **au centre**

```yaml
gui:
  page: 1
  row: 3
  column: 5
```

---

## ✅ Exemple Complet — Farmer I

```yaml
id: "skyllia:farmer_1"
name: "<yellow>Farmer I"
lore:
  - "Récoltez 64 Blé sur votre île."

requirements:
  - "ITEM:WHEAT 64"

rewards:
  - "ITEM:DIAMOND 3"
  - "CMD:broadcast %player% a terminé &aFarmer I&f !"

maxTimes: 1
broadcast: true
showInGui: true

gui:
  page: 1
  row: 2
  column: 5

item: "HAY_BLOCK"
amount: 1
itemLore: []
```

---

## ⚙️ Reload des défis

```
/isadmin challenge reload
```

---

## 📎 Commandes Joueur

| Commande     | Description             |
| ------------ | ----------------------- |
| `/is challenge` | Ouvre le menu des défis |


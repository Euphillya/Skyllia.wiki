**SkylliaChallenge** permet d’ajouter des **défis personnalisés** à votre serveur **Skyblock (Skyllia)**.

Chaque défi est défini dans un fichier **YAML** placé dans :

```

plugins/SkylliaChallenge/challenges/

````

Chaque fichier correspond à **un défi** (exemple : `farmer_1.yml`).

---

## 🧱 Structure d’un fichier YAML

```yaml
id: "skyllia:farmer_1"         # Identifiant unique (NamespacedKey)
name: "<yellow>Farmer I"       # Nom affiché dans le GUI (MiniMessage supporté)
lore:                          # Description du défi
  - "Récoltez 64 Blé sur votre île."

requirements:                  # Conditions pour valider le défi
  - "ITEM:WHEAT 64"

rewards:                       # Récompenses
  - "ITEM:DIAMOND 3"
  - "CMD:broadcast %player% a terminé &aFarmer I&f !"

maxTimes: 1                    # 1 = une seule fois / -1 = illimité
broadcast: true                # Message public au serveur
showInGui: true                # Affiché dans le menu

cooldown: "12h"                # ⏳ (optionnel) délai entre 2 validations

gui:                           # Position dans l’interface
  page: 1
  row: 2
  column: 5

item: "HAY_BLOCK"              # Icône dans le menu
amount: 1
itemLore: []                   # Texte additionnel dans le lore GUI
````

---

## 🎯 Liste des Requirements Disponibles

| Type d’objectif                          | Syntaxe                                                      | Description                                    |
| ---------------------------------------- | ------------------------------------------------------------ | ---------------------------------------------- |
| **Item simple dans l’inventaire**        | `ITEM:<MATERIAL> <quantité>`                                 | Ex: `ITEM:WHEAT 64`                            |
| **Item custom (≤ 1.21.3)**               | `ITEM:<MATERIAL> <quantité> <nom_affiche> <customModelData>` | Ex: `ITEM:CARROT 64 CAROTTE_RARE 12345`        |
| **Item custom (≥ 1.21.4)**               | `ITEM:<MATERIAL> <quantité> <namespace:model>`               | Ex: `ITEM:STICK 1 mypack:weapons/golden_stick` |
| **Entités à proximité**                  | `NEAR:<ENTITY> <nombre> <rayon>`                             | Ex: `NEAR:COW 5 10` → 5 vaches à 10 blocs      |
| **Effet de potion actif**                | `POTION:<TYPE> <data> <quantité>`                            | Ex: `POTION:SPEED 0 1`                         |
| **Argent Vault du joueur**               | `ECO:<montant>`                                              | Ex: `ECO:5000`                                 |
| **Argent en banque d’île (SkylliaBank)** | `BANK:<montant>`                                             | Ex: `BANK:10000`                               |

> ℹ️ **Rappel sur les items custom :**
>
> * Serveur **≤ 1.21.3** → utilisez **CustomModelData**
> * Serveur **≥ 1.21.4** → préférez **ItemModel**
> * En cas de doute : **CustomModelData fonctionne partout**

---

## 🎁 Liste des Rewards Disponibles

| Reward                    | Syntaxe                      | Effet                              |
| ------------------------- | ---------------------------- | ---------------------------------- |
| **Donner un item**        | `ITEM:<MATERIAL> <quantité>` | Donne des items au joueur          |
| **Exécuter une commande** | `CMD:<commande>`             | `%player%` et `%island%` remplacés |

---

## 🧭 Placement dans le GUI

Le menu fonctionne sous forme de **grille de 6 lignes × 9 colonnes** :

```
Ligne 1 : [1,1] [1,2] [1,3] ... [1,9]
Ligne 2 : [2,1] [2,2] ... [2,9]
...
Ligne 6 : [6,1] [6,2] ... [6,9]
```

Exemple : **placer un défi au centre**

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
cooldown: "12h5min4s" # ms - s - min - h - day - week - month

gui:
  page: 1
  row: 2
  column: 5

item: "HAY_BLOCK"
amount: 1
itemLore: []
```

---

## 🔄 Recharger les défis

```
/isadmin challenge reload
```

---

## 🎮 Commandes Joueur

| Commande        | Description             |
| --------------- | ----------------------- |
| `/is challenge` | Ouvre le menu des défis |


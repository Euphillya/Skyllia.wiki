**SkylliaChallenge** permet d’ajouter des **défis personnalisés** à votre serveur **Skyblock (Skyllia)**.

Chaque défi est défini dans un fichier **YAML** placé dans :

```
plugins/SkylliaChallenge/challenges/
```

Chaque fichier correspond à **un défi** (exemple : `farmer_1.yml`).

---

## 📌 Structure d’un fichier YAML

```yaml
id: "skyllia:farmer_1"         # Identifiant unique (NamespacedKey)
name: "<yellow>Farmer I"       # Nom affiché (MiniMessage supporté)
lore:                          # Description du défi
  - "Récoltez 64 Blé sur votre île."

requirements:                  # Conditions à remplir
  - "ITEM:WHEAT 64"

rewards:                       # Récompenses
  - "ITEM:DIAMOND 3"
  - "CMD:broadcast %player% a terminé &aFarmer I&f !"

maxTimes: 1                    # 1 = une fois / -1 = illimité
broadcast: true                # Message global
showInGui: true                # Affiché dans le menu

cooldown: "12h"                # (optionnel) temps entre chaque validation

gui:                           # Position dans le menu
  page: 1
  row: 2
  column: 5

item: "HAY_BLOCK"              # Icône dans le GUI
amount: 1
itemLore: []                   # Texte additionnel
```

---

## 🎯 Liste des Requirements Disponibles

| Type d’objectif                   | Syntaxe                                              | Description                                    |
| --------------------------------- | ---------------------------------------------------- | ---------------------------------------------- |
| ✅ **Item dans l’inventaire**      | `ITEM:<MATERIAL> <quantité>`                         | Ex: `ITEM:WHEAT 64`                            |
| 🎨 **Item custom (≤ 1.21.3)**     | `ITEM:<MATERIAL> <quantité> <nom> <customModelData>` | Ex: `ITEM:CARROT 64 CAROTTE_RARE 12345`        |
| 🧱 **Item custom (≥ 1.21.4)**     | `ITEM:<MATERIAL> <quantité> <namespace:model>`       | Ex: `ITEM:STICK 1 mypack:weapons/golden_stick` |
| 🛠 **Craft d’objets** (nouveau !) | `CRAFT:<MATERIAL> <quantité>`                        | Ex: `CRAFT:WHEAT 64`                           |
| 👀 **Entités proches**            | `NEAR:<ENTITY> <quantité> <rayon>`                   | Ex: `NEAR:COW 5 10`                            |
| ⚗ **Effet de potion actif**       | `POTION:<TYPE> <niveau> <quantité>`                  | Ex: `POTION:SPEED 0 1`                         |
| 💰 **Argent joueur (Vault)**      | `ECO:<montant>`                                      | Ex: `ECO:5000`                                 |
| 🏦 **Argent en banque d’île**     | `BANK:<montant>`                                     | Ex: `BANK:10000`                               |

---

## 🎁 Liste des Rewards Disponibles

| Reward                   | Syntaxe                      | Effet                            |
| ------------------------ | ---------------------------- | -------------------------------- |
| 🎁 Donner un item        | `ITEM:<MATERIAL> <quantité>` | Ajoute l’objet dans l’inventaire |
| 🖥 Exécuter une commande | `CMD:<commande>`             | `%player%` remplacé              |
| 🏦 Donner de l'argent en banque (nouveau !) |`BANK:<Number>`       | Ajout de l'argent dans la banque d'ile |

---

## 🎮 Placement dans le GUI (Interface Joueur)

Le menu est une **grille de 6 lignes × 9 colonnes** :

```
[1,1] [1,2] [1,3] ... [1,9]
[2,1] [2,2] ... [2,9]
...
[6,1] [6,2] ... [6,9]
```

Exemple : **placer un défi au centre**

```yaml
gui:
  page: 1
  row: 3
  column: 5
```

---

## ✅ Exemples Prêts-à-l’Emploi

### 🌾 Farmer I — Récolte

```yaml
requirements:
  - "ITEM:WHEAT 64"
```

---

### 🛠 Farmer II — Craft

```yaml
requirements:
  - "CRAFT:WHEAT 128"
```

---

### 🐄 Éleveur

```yaml
requirements:
  - "NEAR:COW 10 8"
```

---

### 💸 Millionnaire

```yaml
requirements:
  - "ECO:1000000"
  - "BANK:500000"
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

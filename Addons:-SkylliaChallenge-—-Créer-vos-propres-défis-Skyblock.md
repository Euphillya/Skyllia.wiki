**SkylliaChallenge** ajoute des **défis personnalisés** à ton serveur **Skyblock (Skyllia)**.

Chaque défi est défini dans un fichier **YAML** placé dans :

```
plugins/SkylliaChallenge/challenges/
```

Chaque fichier = **un défi** (ex. `farmer_1.yml`).

---

## 📌 Structure d’un fichier YAML

```yaml
id: "skyllia:farmer_1"         # Identifiant unique (NamespacedKey)
name: "<yellow>Farmer I"       # Nom affiché (MiniMessage OK)
lore:                          # Description du défi
  - "Récoltez 64 Blé sur votre île."

requirements:                  # Conditions à remplir (voir tableau ci-dessous)
  - "ITEM:WHEAT 64"

rewards:                       # Récompenses (voir tableau)
  - "ITEM:DIAMOND 3"
  - "CMD:broadcast %player% a terminé &aFarmer I&f !"
  - "BANK:500"                 # (Nouveau) dépôt banque d’île si SkylliaBank est présent

maxTimes: 1                    # 1 = une fois / -1 = illimité
broadcast: true                # Message global à la complétion
showInGui: true                # Affiché dans le menu

cooldown: "12h"                # (optionnel) temps entre validations
# Unités supportées : ms, s, m/min, h, d/day, w/week, month, y/year
# Exemple: "45m", "1h30m", "2d", "1week", "3month", "1y"

gui:                           # Placement dans le menu (6x9 par page)
  page: 1
  row: 2
  column: 5

item: "HAY_BLOCK"              # Icône du défi dans le GUI
amount: 1                      # Pile de l’icône
itemLore: []                   # Lore additionnel dans le GUI
```

---

## 🎯 Requirements disponibles (future maj: [PR 89](https://github.com/Euphillya/Skyllia/pull/89))

> ⚠️ Beaucoup de requirements sont **progressifs** : on enregistre une progression partielle par île (`ProgressStoragePartial`).
> Lors de la “consommation”, le plugin prélève/valide ce qui manque et stocke l’avancement.

| Type                                     | Syntaxe                                                                                                                                                    | Description                                                                                                                                                                          |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| ✅ **Item dans l’inventaire**             | `ITEM:<MATERIAL> <quantité>`<br>≤1.21.3 : `ITEM:<MATERIAL> <quantité> <nom> <customModelData>`<br>≥1.21.4 : `ITEM:<MATERIAL> <quantité> <namespace:model>` | Vérifie l’inventaire du joueur. **Consomme** les items au moment de la validation et ajoute la progression partielle. Supporte `customModelData` (≤1.21.3) ou `itemModel` (≥1.21.4). |
| 🛠 **Craft d’objets**                    | `CRAFT:<MATERIAL> <quantité>` (**optionnel**) + même suffixe que ITEM (nom + customModelData ou itemModel)                                                 | Compte les crafts réussis (résultat de table de craft), y compris custom model (selon version). Ajoute la progression partielle.                                                     |
| 🧱 **Casser des blocs** (nouveau)        | `BLOCKBREAK:<MATERIAL> <quantité>`                                                                                                                         | Incrémente à chaque casse de bloc correspondant. Les cultures **doivent être mûres** (âge max). Le nombre ajouté est le **nombre de drops** (au moins 1).                            |
| 🐟 **Pêcher une entité** (nouveau)       | `FISH:<ENTITY_TYPE> <quantité>`                                                                                                                            | Incrémente quand l’état est `CAUGHT_FISH` et que le loot correspond au type.                                                                                                         |
| 🗡 **Tuer une entité** (nouveau)         | `KILL:<ENTITY_TYPE> <quantité>`                                                                                                                            | Incrémente quand le joueur tue l’entité demandée.                                                                                                                                    |
| 🍖 **Consommer un item** (nouveau)       | `CONSUME:<MATERIAL> <quantité>`                                                                                                                            | Incrémente lorsqu’un joueur **mange/boit** l’item correspondant. <br/>Pour les potions : `potion[type=`[HEAL](https://jd.papermc.io/paper/1.21.10/org/bukkit/potion/class-use/PotionType.html)`,level=2] 500`                                                         |
| ✨ **Enchanter (avec options)** (nouveau) | `ENCHANTMENT:<namespace:key> <level> <count> <strict>`                                                                                                     | Incrémente lors d’un `EnchantItemEvent` si l’enchant et le niveau correspondent. `strict=true` exige **uniquement** cet enchant **et** ce niveau.                                    |
| 👀 **Entités proches**                   | `NEAR:<ENTITY> <quantité> <rayon>`                                                                                                                         | Vérifie qu’il y a au moins `<quantité>` entités du type demandé dans `<rayon>` blocs autour du joueur.                                                                               |
| ⚗ **Effet de potion actif**              | `POTION:<TYPE> <niveauData> <quantité>`                                                                                                                    | Vérifie qu’il y a au moins `<quantité>` effets actifs du type (comparaison par key).                                                                                                 |
| 💰 **Argent joueur (Vault)**             | `ECO:<montant>`                                                                                                                                            | **isMet** : solde ≥ montant. **consume** : débite le joueur via Vault lors de la validation.                                                                                         |
| 🏦 **Argent banque d’île (SkylliaBank)** | `BANK:<montant>`                                                                                                                                           | Progressif : on **retire** de la banque d’île ce qui manque lors de la validation, et on ajoute la progression partielle jusqu’à atteindre la cible.                                 |

### Notes versionning (ITEM / CRAFT)

* **≤ 1.21.3** : suffixe `nom customModelData` (ex. `ITEM:CARROT 64 CAROTTE_RARE 12345`).
* **≥ 1.21.4** : suffixe `namespace:model` (ex. `ITEM:STICK 1 mypack:weapons/golden_stick`).
* Si tu fournis **itemModel** (≥1.21.4), on exige une correspondance exacte.
  Si tu fournis **customModelData** (≤1.21.3), idem.
  Sinon, on ne filtre que sur le `Material`.

---

## 🎁 Rewards disponibles (MàJ)

| Reward                            | Syntaxe                      | Effet                                          |
| --------------------------------- | ---------------------------- | ---------------------------------------------- |
| 🎁 **Donner un item**             | `ITEM:<MATERIAL> <quantité>` | Ajoute l’objet dans l’inventaire du joueur.    |
| 🖥 **Exécuter une commande**      | `CMD:<commande>`             | `%player%` est remplacé par le nom du joueur.  |
| 🏦 **Banque d’île (SkylliaBank)** | `BANK:<montant>`             | Ajoute `<montant>` sur le **compte de l’île**. |

---

## 🧠 Comportement & détails techniques

* **Progression partielle par requirement** : stockée par (île, challengeKey, requirementId).
  Utile pour `ITEM`, `CRAFT`, `BLOCKBREAK`, `KILL`, `FISH`, `CONSUME`, `ENCHANTMENT`, `BANK`, etc.
* **Validation** :

  * `ITEM` : prélève les items requis dans l’inventaire du joueur, puis met à jour les partiels.
  * `ECO` : débite via Vault (`withdrawPlayer`) lors de la validation.
  * `BANK` : calcule le **manquant** et tente un `withdraw` depuis la **banque d’île** (opération join bloquante côté API banque), puis crédite les partiels.
* **BLOCKBREAK** : si le bloc est `Ageable` (blé, carottes, etc.), il doit être **mature**. Les points ajoutés = `max(drops, 1)` pour le bloc cassé avec l’outil courant.
* **CRAFT** : on lit l’item crafté (material + model/customModelData selon version) et on ajoute `result.getAmount()`.
* **ENCHANTMENT** :

  * `strict=false` : l’enchant donné au **niveau exact** peut cohabiter avec d’autres enchants.
  * `strict=true` : il doit y avoir **seulement** 1 enchant, celui demandé, au niveau exact.
* **Compat bancaire** : `BANK:` et la récompense `BANK:` n’apparaissent/agitent **que si** `SkylliaBank` est présent.
* **Compat Vault** : `ECO:` requiert Vault + un provider économie.
* **Async** : les incréments de progression sont faits via scheduler **async** pour ne pas bloquer le thread de tick, tout en lisant le cache d’île (SkylliaAPI).

---

## 🎮 Placement dans le GUI

Le menu est une **grille de 6 lignes × 9 colonnes** par page :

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

## ✅ Exemples prêts à l’emploi (MàJ)

### 🌾 Farmer I — Récolte simple (inventaire)

```yaml
requirements:
  - "ITEM:WHEAT 64"
rewards:
  - "ITEM:EMERALD 2"
```

### 🛠 Farmer II — Craft (avec custom model)

```yaml
# ≤1.21.3 (CustomModelData)
requirements:
  - "CRAFT:WHEAT 128 CAROTTE_RARE 12345"

# ≥1.21.4 (ItemModel)
# requirements:
#   - "CRAFT:WHEAT 128 mypack:food/carrots_rare"
```

### 🧱 Mineur — Casser des blocs

```yaml
requirements:
  - "BLOCKBREAK:COBBLESTONE 5000"
```

### 🐄 Éleveur — Entités proches

```yaml
requirements:
  - "NEAR:COW 10 8"
```

### 💸 Millionnaire — Joueur + Banque d’île

```yaml
requirements:
  - "ECO:1000000"
  - "BANK:500000"
```

### 🔮 Enchantement précis (strict)

```yaml
requirements:
  - "ENCHANTMENT:minecraft:fortune 3 1 true"
```

### 🍖 Gourmand — Consommer

```yaml
requirements:
  - "CONSUME:ENCHANTED_GOLDEN_APPLE 3"
```

### 🐟 Pêcheur

```yaml
requirements:
  - "FISH:SALMON 25"
```

### 🗡 Chasseur

```yaml
requirements:
  - "KILL:WITHER_SKELETON 50"
```

---

## 🔄 Recharger les défis

```
/isadmin challenge reload
```

---

## 🎮 Commandes joueur

| Commande        | Description             |
| --------------- | ----------------------- |
| `/is challenge` | Ouvre le menu des défis |

---

## ❓FAQ rapide

* **Pourquoi mon requirement ITEM avec modèle ne marche pas ?**
  Vérifie la **version** : ≤1.21.3 → `customModelData`, ≥1.21.4 → `itemModel` (`namespace:model`).
  Fournir un des deux force une correspondance stricte.

* **Les cultures ne comptent pas toujours en BLOCKBREAK ?**
  Elles doivent être **matures**. Sinon, l’event est ignoré.

* **ECO/BANK ne consomment pas ?**
  `ECO:` **débite** le joueur à la validation (Vault).
  `BANK:` retire progressivement de la **banque d’île** (SkylliaBank) jusqu’à atteindre la cible.

# Pré-requis

Avant d'installer Skyllia, assurez-vous que votre serveur répond aux exigences minimales.

## Configuration requise

### Serveur Minecraft

| Composant | Minimum | Recommandé |
|-----------|---------|------------|
| **Type de serveur** | Paper 1.20.1+ | Folia 1.20.1+ |
| **Version Java** | Java 21 | Java 21+ |
| **RAM** | 4 GB | 8 GB+ |
| **CPU** | 4 cœurs | 16+ cœurs |
| **Stockage** | 5 GB | 10 GB+ SSD |

### Dépendances obligatoires

Skyllia nécessite **Java 21** minimum. Assurez-vous que votre serveur utilise la bonne version :

```bash
java -version
```

Vous devriez voir quelque chose comme :
```
openjdk version "21.0.x" 2024-xx-xx
```

### Plugins compatibles (optionnels)

Ces plugins ne sont pas obligatoires mais fortement recommandés :

| Plugin | Version | Utilité | Priorité |
|--------|---------|---------|----------|
| **WorldEdit** ou **FAWE** | Dernière | Gestion des schématiques | ⭐⭐⭐ Haute |
| **PlaceholderAPI** | 2.11.0+ | Variables personnalisées | ⭐⭐ Moyenne |
| **Vault** | 1.7.3+ | Économie (avec SkylliaBank) | ⭐ Faible |
| **LuckPerms** | 5.4+ | Gestion des permissions | ⭐⭐ Moyenne |

### Base de données

Choisissez l'une des options suivantes :

#### Option 1 : SQLite (par défaut)
- ✅ Aucune configuration supplémentaire
- ✅ Parfait pour les tests et petits serveurs
- ❌ Performances limitées (>20 joueurs)
- ❌ Pas adapté pour de la production.

#### Option 2 : MariaDB (recommandé)
- ✅ Excellentes performances
- ✅ Adapté à la production
- ✅ Optimisé pour Skyllia
- Configuration requise :
  - MariaDB 10.5+
  - Accès administrateur à la base de données

#### Option 3 : PostgreSQL
- ✅ Excellentes performances
- ✅ Adapté à la production
- ✅ Optimisé pour Skyllia
- Configuration requise :
  - PostgreSQL 12+
  - Accès administrateur à la base de données

## Compatibilité des plugins

### Plugins confirmés compatibles

- ✅ WorldEdit / FastAsyncWorldEdit
- ✅ PlaceholderAPI
- ✅ LuckPerms
- ✅ CoreProtect
- ✅ Vault

> **Note** : Si vous utilisez Paper au lieu de Folia, vous pourrez avoir des problèmes de performances.

## Vérification de l'environnement

Avant de continuer, vérifiez que :

- [ ] Votre serveur utilise Java 21+
- [ ] Vous avez Paper 1.20.1+ au minimum ou Folia
- [ ] Vous avez au moins 4GB de RAM disponible
- [ ] WorldEdit ou FAWE est installé (recommandé)
- [ ] Votre base de données est configurée (si non-SQLite)

## Prochaines étapes

Maintenant que votre environnement est prêt :

- [Installer Skyllia →](../installation/quick-start.md)
- [Configurer Folia en détail →](../installation/folia-setup.md)

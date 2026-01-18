Skyllia est un plugin Skyblock conçu pour offrir une expérience de jeu optimale sur les serveurs basé sur Folia.

## Pourquoi Skyllia ?

### 🎯 Optimisé pour Folia

Skyllia est le **premier plugin Skyblock** entièrement compatible avec Folia, le fork multithread régionale de Paper. Cette compatibilité permet :

- Meilleure utilisation des processeurs multi-cœurs
- Performances accrues sur les serveurs à haute population
- Temps de tick plus stables
- Support des configurations hybrides (Paper + Folia)

### ⚡ Performances exceptionnelles

L'architecture de Skyllia a été pensée pour les performances :

- **Système de cache** - Minimise les requêtes à la base de données
- **Chargement asynchrone** - Les îles sont gérées de manière asynchrone
- **Optimisation mémoire** - Gestion efficace des ressources
- **File d'attente de création** - Évite les pics de lag lors de créations massives d'îles

### 🎨 Hautement personnalisable

Chaque aspect du plugin peut être adapté à vos besoins :

- **Permissions granulaires** - Plus de 50 permissions différentes
- **Configuration étendue** - Tous les paramètres sont configurables
- **Système de rôles** - Owner, Co-Owner, Moderator, Member, Visitor, Ban
- **Schématiques personnalisées** - Créez vos propres îles de départ
- **Messages multilingues** - Support complet FR/EN avec possibilité d'ajout

## Caractéristiques principales

### Gestion des îles

- Création et suppression d'îles
- Système de membres avec rôles hiérarchiques
- Invitations et gestion des accès
- Système de ban/unban par île
- Warps publics et privés
- Téléportation sécurisée
- Modification de la taille des îles
- Changement de biome

### Système de permissions

Skyllia propose son système de permissions :

- **Permissions** - Système modulaire avancé avec des modules :
   - Blocks (placement/destruction)
   - Entities (interaction/attaque)
   - Inventory (accès/modification)
   - Island Settings (flags de l'île)
   - Player Actions (actions joueur)
   - Decorations (cadres, supports d'armure)

### Base de données

Support de trois systèmes de base de données :

- **MariaDB** - Recommandé pour la production
- **PostgreSQL** - Alternative performante
- **SQLite** - Idéal pour les tests et petits serveurs

### Intégrations

Skyllia s'intègre avec de nombreux plugins populaires :

- **WorldEdit/FAWE** - Pour la gestion des schématiques
- **PlaceholderAPI** - Variables personnalisées
- **Vault** - Économie (via addon SkylliaBank)
- **Canvas/Luminol** - Fork de Folia populaire
- **EssentialsX** - Compatibilité spawn

## Architecture du plugin

```
Skyllia/
├── Plugin Core         # Cœur du plugin
│   ├── Commands       # Système de commandes
│   ├── Listeners      # Gestionnaires d'événements
│   ├── Database       # Couche d'accès aux données
│   └── API            # Interface publique
├── Addons             # Extensions officielles
│   ├── SkylliaBank
│   ├── SkylliaOre
│   ├── SkylliaChallenge
│   ├── SkylliaChat
│   └── InsightsSkyllia
└── Hooks              # Intégrations externes
    ├── WorldEdit
    ├── FAWE
    ├── Canvas
    └── Luminol
```

## Versions supportées

- **Minecraft** : 1.20.1 - 1.21.11
- **Serveur** : Paper, Folia
- **Java** : 21+

## Prochaines étapes

- [Vérifier les pré-requis →](requirements.md)
- [Installer Skyllia →](../installation/quick-start.md)
- [Configurer votre premier serveur →](../configuration/general.md)



## Overview
Le plugin supporte le formatage MiniMessage !

## Configuration Version
- **Config-Version:** 1
- **Verbose:** false

## Island Commands

### Generic
- `not-member`: "Le joueur n'est pas membre de l'île."
- `error`: "Une erreur s'est produite. Contactez un administrateur."
- `only-owner`: "Seul le propriétaire de l'île peut faire cela."

  #### Location
  - `not-safe`: "La localisation n'est pas sûre ! Téléportation impossible."

  #### Player
  - `not-found`: "Le joueur est introuvable."
  - `offline`: "Le joueur n'est pas connecté."
  - `no-island`: "Vous n'avez pas d'île !"
  - `permission-denied`: "Vous n'avez pas la permission de faire cela."
  - `already-exist`: "Vous avez déjà une île."
  - `command-already-execution`: "La commande est déjà en cours d'exécution, veuillez patienter."

### Create
- `type-no-exist`: "Le type d'île sélectionné n'existe pas."
- `finish`: "Bienvenue sur votre île !"
- `error`: "Une erreur s'est produite lors de la création de l'île."
- `in-progress`: "L'île est en cours de création."
- `schem-no-exist`: "La schematic pour créer l'île n'existe pas."

### Delete
- `success`: "L'île a été supprimée avec succès."
- `only-owner`: "Seul le propriétaire peut exécuter cette commande."

### Access
- `close`: "Votre île est maintenant fermée."
- `open`: "Votre île est maintenant ouverte."

### Ban
- `not-enough-args`: "La commande n'est pas complète : /skyllia ban <player>"
- `failed-player-in-island`: "Le joueur ne peut pas être ban, car il est membre de votre île."
- `success`: "Le joueur a été banni de votre île."

### Unban
- `not-enough-args`: "La commande est incomplète : /skyllia unban <player>"
- `player-not-banned`: "Le joueur n'est pas banni."
- `success`: "Le joueur a été débanni.";
- `failed`: "Le joueur n'a pas été banni pour une raison inconnue."

### Expel
- `not-enough-args`: "La commande n'est pas complète : /skyllia expel <player>"
- `player-not-in-island`: "Le joueur n'est pas sur votre île."
- `player-failed`: "Le joueur ne peut être expulsé de votre île."

### Permission
- `fail-high-equals-status`: "Vous ne pouvez pas modifier vos propres permissions ou celles des rôles supérieurs."

### Home
- `success`: "Vous avez été téléporté sur votre île."

  #### Set Home
  - `success`: "Vous avez modifié votre home !"

### Promote
- `fail`: "Le joueur %s ne peut pas être promu."
- `fail-high-equals-status`: "Vous ne pouvez pas promouvoir un joueur à votre rang ou plus haut."
- `success`: "Le joueur %s a été promu."
- `not-enough-args`: "La commande n'est pas complète : /skyllia promote <member>"

### Demote
- `fail`: "Le joueur %s ne peut pas être rétrogradé."
- `fail-high-equals-status`: "Vous ne pouvez pas rétrograder un joueur à votre rang ou plus haut."
- `success`: "Le joueur %s a été rétrogradé."
- `not-enough-args`: "La commande n'est pas complète : /skyllia demote <member>"

### Kick
- `fail-high-equals-status`: "Vous ne pouvez pas virer un joueur de votre rang ou plus haut."
- `success`: "Le joueur a été exclu de l'île."
- `failed`: "Le joueur n'a pas pu être viré. Contactez un administrateur en cas de problème persistant."

### Biome
- `change-in-progress`: "Changement de biome en cours. Attendez la notification de fin."
- `success`: "Changement de biome réussi."
- `only-island`: "Commande exécutable uniquement sur une île."
- `not-enough-args`: "La commande n'est pas complète : /skyllia biome <biome>"
- `biome-not-exist`: "Le biome %s n'existe pas."

### Leave
- `success`: "Vous avez quitté votre île."
- `failed`: "Impossible de quitter l'île. Contactez un administrateur en cas de problème."
- `he-is-owner`: "Vous ne pouvez pas quitter l'île en tant que propriétaire."

### Permissions
- `permissions-invalid`: "Cette permission n'existe pas."
- `role-invalid`: "Le rôle est invalide. Options : <OWNER/CO_OWNER/MODERATOR/MEMBER/VISITOR/BAN>"
- `not-enough-args`: "La commande est incomplète : /skyllia <island/commands/inventory> <RÔLE> <PERMISSION_NAME> <true/false>"
- `permission-type-invalid`: "Le type est invalide. Options : <island/commands/inventory>"

  #### Update Permissions
  - `success`: "La permission a été mise à jour."
  - `failed`: "Le changement n'a pas pu être réalisé."

### Transfer
- `success`: "Le nouveau propriétaire de l'île est : %new_owner%."

### Invite
- `already-on-an-island`: "Vous êtes déjà sur une île."
- `not-enough-args`: "La commande n'est pas complète : /skyllia invite <add/accept/decline> <player/island_owner>"

  #### Add Invite
  - `notification-player`: "Le joueur %player_invite% vous a invité. Acceptez ou déclinez via /skyllia invite."
  - `pending`: "Invitation envoyée à %s. En attente de réponse."
  - `not-enough-args`: "Précisez le joueur à inviter : /skyllia invite add <player>"

  #### Decline Invite
  - `owner-not-island`: "L'île de %s introuvable."
  - `not-enough-args`: "Précisez de quelle île décliner l'invitation : /skyllia invite decline <island_owner>"

  #### Accept Invite
  - `owner-not-island`: "L'île de %s introuvable."
  - `success`: "Vous êtes maintenant membre de l'île."
  - `max-member-exceeded`: "Capacité maximale atteinte. Impossible de rejoindre l'île."
  - `not-enough-args`: "Précisez l'île à rejoindre : /skyllia invite accept <island_owner>"

### Visit
- `island-not-open`: "L'île est fermée."
- `success`: "Téléportation sur l'île de %player% réussie."
- `player-not-island`: "Le joueur n'a pas d'île."
- `not-enough-args`: "Précisez le joueur à visiter : /skyllia visit <player>"

### Warp
- `success`: "Votre warp : %s a été créé."
- `not-enough-args`: "Vous devez préciser le nom du warp à enregistrer : /skyllia setwarp <warp_name>"

  #### Teleport Warp
  - `not-exist`: "Le warp demandé n'existe pas."
  - `success`: "Vous avez été téléporter sur le warp demandé."

  #### Delete Warp
  - `success`: "Le warp a été supprimé."
  - `can-not-delete-home`: "Vous ne pouvez pas supprimer le warp home."
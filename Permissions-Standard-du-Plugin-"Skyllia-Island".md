### Commandes générales

- **Création et Gestion de l'Île**:
  - `skyllia.island.command.create` : Créer une île.
  - `skyllia.island.command.create.<type>` : Créer une île d'un type spécifique.
  - `skyllia.island.command.delete` : Supprimer son île.
  - `skyllia.island.command.sethome` : Définir le point de spawn et de visite de son île.
  - `skyllia.island.command.biome` : Choisir le biome du chunk de son île.
  - `skyllia.island.command.setwarp` : Définir un warp avec un nom sur son île.
  - `skyllia.island.command.delwarp` : Supprimer un warp de son île.

- **Gestion des Membres et Visiteurs**:
  - `skyllia.island.command.expel` : Éjecter un visiteur de son île.
  - `skyllia.island.command.invite` : Inviter un joueur à devenir membre de son île.
  - `skyllia.island.command.kick` : Exclure un membre de rang inférieur de son île.
  - `skyllia.island.command.permission` : Modifier les permissions des membres de rang inférieur.
  - `skyllia.island.command.promote` : Promouvoir un membre jusqu'à un rang inférieur au sien.
  - `skyllia.island.command.demote` : Rétrograder un membre, sauf s'il a un rang équivalent ou supérieur.

- **Navigation et Accès**:
  - `skyllia.island.command.visit` : Visiter l'île d'un joueur.
  - `skyllia.island.command.home` : Se téléporter au point de spawn de son île.
  - `skyllia.island.command.warp` : Se téléporter à un warp sur l'île.
  - `skyllia.island.command.leave` : Quitter l'île où l'on réside (non utilisable par le propriétaire de l'île).
  - `skyllia.island.command.access` : Ouvrir ou fermer l'accès de son île aux visiteurs.

### Permissions Spécifiques à l'Île d'un Joueur

**Commande pour modifier les permissions** : `/skyllia permissions <type> <ban/visitor/member/moderator/co_owner/owner> <permissions> <true/false>`

**Permissions** :
- `DEMOTE` : Autoriser un rôle à rétrograder un membre selon le rang.
- `PROMOTE` : Autoriser un rôle à promouvoir un membre selon le rang.
- `KICK` : Autoriser un rôle à exclure un membre selon le rang.
- `ACCESS` : Autoriser un rôle à ouvrir ou fermer l'île.
- `SET_HOME` : Autoriser un rôle à redéfinir le home de l'île.
- `INVITE` : Autoriser un rôle à inviter un membre sans île.
- `SET_BIOME` : Autoriser un rôle à changer le biome d'un chunk de l'île.
- `SET_WARP` : Autoriser un rôle à créer un warp sur l'île.
- `DEL_WARP` : Autoriser un rôle à supprimer un warp.
- `TP_WARP` : Autoriser un rôle à se téléporter à un warp.
- `EXPEL` : Autoriser un rôle à éjecter une personne de l'île.
- `MANAGE_PERMISSION` : Autoriser un rôle à gérer les permissions des différents rangs.

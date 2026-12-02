# Confidentialité de WAKEUP

*Dernière mise à jour : 2 décembre 2026*

WAKEUP est l'application Windows de la guilde **Wake Up** (serveur Dakal). **Application de fans non officielle, sans lien avec Ankama.** Elle est réservée aux membres du serveur Discord de la guilde : il faut s'y connecter avec son compte Discord.

## Ce que WAKEUP garde

Tout passe par le **bot Discord de la guilde**, seule base de données de l'application :

- **Votre compte Discord** : identifiant, pseudo et avatar, lus à la connexion (autorisation Discord « identify » seulement : ni adresse e-mail, ni mot de passe, ni messages privés).
- **Vos personnages** : nom, classe, niveau.
- **Votre progression** : quêtes, étapes de guides, succès, objectifs.
- **Ce que vous partagez avec la guilde** : stuffs, groupes, inscriptions aux événements, métiers, demandes de craft et ventes, notes de guide, cartes et boosters du jeu de cartes de la guilde.
- **Des compteurs d'activité** sur le serveur Discord : la date de votre dernier passage en vocal et de votre dernier message, des totaux de classement. **Jamais le contenu de vos messages.**
- **Votre session** : un jeton de connexion valable 30 jours, gardé haché par le bot.

Sur votre PC, WAKEUP garde les données publiques du jeu (téléchargées depuis GitHub), vos réglages, et le jeton de session dans le **Gestionnaire d'identification de Windows**. Si Ganymède est installé, WAKEUP lit seulement la liste des profils de son fichier de configuration, pour vous proposer d'importer votre progression ; rien d'autre de votre PC n'est lu.

## Où et pourquoi

Ces données sont sur le serveur du bot de la guilde (hébergeur NorthHost). Elles servent uniquement à faire marcher l'application et le bot pour les membres de la guilde : suivre sa progression, former des groupes, s'organiser entre membres. Elles ne sont **ni vendues, ni louées, ni partagées** avec qui que ce soit hors de la guilde.

## Combien de temps

Tant que vous ne les supprimez pas. La session expire après 30 jours ; les totaux de classement sont gardés 52 semaines.

## Voir, télécharger, supprimer

Sur le serveur Discord de la guilde, la commande **`/mes-donnees`** montre tout ce que le bot garde sur vous, vous en donne une copie (fichier JSON) et propose **« Supprimer mes données »**. Sur le PC, « Se déconnecter » efface le jeton de session. Désinstaller WAKEUP efface le reste : toujours pour la version du Microsoft Store, en cochant la suppression des données de l'application pour la version téléchargée sur GitHub.

## Aucun pistage

Aucune publicité, aucune mesure d'audience, aucun pistage. Pour afficher les images et les données publiques du jeu, WAKEUP les charge depuis GitHub, static.ankama.com, api.dofusdu.de, cdn.discordapp.com (avatars) et ganymede-app.com (images des guides) : comme pour toute page web, ces serveurs voient votre adresse IP.

## Contact

Le Meneur de la guilde Wake Up, sur le serveur Discord de la guilde.

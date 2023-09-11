# Spécifications API
Version 0.1

## Route Format

- /{section}/{action}

-------------

## Request Info

- Toutes les requêtes doivent inclure un token qui permet d'identifier l'utilisateur à l'origine de la requête et donc ses autorisations.

-------------

## Endpoints

**/user/**
- /user/new - Ajouter un nouvel utilisateur (ex: page d'inscription)
: - username:string - Nom d'utilisateur
: - email:string - Adresse e-mail
: - password:string - Mot de passe
: -> Returns: id:int - Identifiant de l'utilisateur créé. 
- /user/changeUsername - Modifier le nom d'utilisateur
: - newUsername:string - Nouveau nom d'utilisateur
- /user/changePassword - Modifier le mot de passe (la confirmation se fait côté client)
: - newPassword:string - Nouveau mot de passe de l'utilisateur
- /user/follow - Suivre une association
: - org:int - L'identifiant de l'association à suivre
: - mail:bool - Si true : Recevoir les mails d'info de l'association 
- /user/unfollow - Arrêter de suivre une association
: - org:int - L'identifiant de l'association 
- /user/toggleMail - Intervertir entre recevoir et ne pas recevoir les mails d'information d'une association
: - org:int - L'identifiant de l'association suivie
- /user/delete - Supprimer un utilisateur

**/theme/**
- /theme/new - Ajouter un thème
: - name:string - Nom du thème
: -> Returns: id:int - Identifiant du thème
- /theme/delete - Supprimer un thème 
: - id:int - Identifiant du thème
- /theme/changeName - Modifier le nom d'un thème 
: - id:int - Identifiant du thème
: - name:string - Nouveau nom du thème

**/org/**
- /org/new - Ajouter une association
: - name:string - Nom de l'association
: -> Returns: id:int - Identifiant de l'association ========! UTILE ?
- /org/changePicture - Modifie l'image de profil (ex: logo) de l'association
: - id:int - Identifiant de l'association
: - file:any - Fichier de l'image
- /org/changeName - Modifie le nom de l'association
: - id:int - Identifiant de l'association
: - name:string - Nouveau nom de l'association
- /org/changeEmail - Changer l'adresse e-mail de l'association
: - id:int - Identifiant de l'association
: - email:string - Nouvelle adresse e-mail
- /org/changeWebsite - Changer l'adresse du site principal de l'association
: - id:int - Identifiant de l'association
: - url:string - Nouvel URL
- /org/changeFunding - Changer l'adresse du site de financement de l'association
: - id:int - Identifiant de l'association
: - url:string - Nouvel URL
- /org/changePinned - Changer la vidéo qui est épinglée sur la page de présentation de l'association
: - id:int - Identifiant de l'association
: - vidId:int - Identifiant de la vidéo à épingler
- /org/changeMembersNumber - Changer le nombre de membres de l'association, affiché sur la page de présentation
: - id:int - Identifiant de l'association
: - number:int - Nombre de membres de l'association
- /org/changeDescriptionHeadline - Changer l'en-tête de la description de l'association
: - id:int - Identifiant de l'association
: - text:string - Texte de l'en-tête
- /org/changeDescriptionBody - Changer le corps de la description (longue) de l'association
: - id:int - Identifiant de l'association
: - text:string - Texte du corps de la description
- /org/changeTheme - Changer le thème de l'association
: - id:int - Identifiant de l'association
: - theme:int - Identifiant du thème

**/vid/**
- /vid/new - Ajouter une vidéo 
: - title:string - Titre de la vidéo
: - description:string - Description de la vidéo
: - org:int - Identifiant de l'association qui upload la vidéo
: - theme:int - Identifiant du thème de la vidéo (FACULTATIF)
: - file:any - Fichier de la vidéo
: - thumbnail:any - Miniature de la vidéo
: -> Returns: id:int - Identifiant de la vidéo
- /vid/changeTitle - Modifie le titre d'une vidéo
: - id:int - Identifiant de la vidéo
: - title:string - Nouveau titre de la vidéo
- /vid/changeDescription - Modifier la description de la vidéo
: - id:int - Identifiant de la vidéo
: - description:string - Nouvelle description 
- /vid/changeThumbnail - Modifier la miniature de la vidéo
: - id:int - Identifiant de la vidéo
: - thumbnail:any - Fichier de la miniature
- /vid/changeTheme - Modifier le thème de la vidéo
: - id:int - Identifiant de la vidéo
: - theme:int - Identifiant du nouveau thème
- /vid/delete - Supprimer une vidéo
: - id:int - Identifiant de la vidéo à supprimer

**/game/**
- /game/new - Ajouter un jeu
: - name:string - Nom du jeu
: - description:string - Description du jeu
: - org:int - Identifiant de l'association qui a les droits sur le jeu
: - thumbnail:any - Fichier de la miniature du jeu
: - game:any - Fichier du jeu
: - theme:int - Identifiant du thème (FACULTATIF)
: -> Returns: id:int - L'identifiant du jeu
- /game/changeName - Modifier le nom du jeu
: - id:int - L'identifiant du jeu
: - name:string- Nouveau nom du jeu
- /game/changeDescription - Modifier la description du jeu
: - id:int - L'identifiant du jeu
: - description:string - La nouvelle description du jeu
- /game/changeThumbnail - Modifier la miniature du jeu
: - id:int - L'identifiant du jeu
: - thumbnail:any - Le fichier de la miniature
- /game/changeTheme - Modifier le thème du jeu
: - id:int - L'identifiant du jeu
: - theme:int - L'identifiant du thème
- /game/delete - Supprimer un jeu
: - id:int - L'identifiant du jeu
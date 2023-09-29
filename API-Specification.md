# Spécifications API
Version 0.1

## Route Format

- /{section}/{action}

## Request Info

- Toutes les requêtes doivent inclure un token qui permet d'identifier l'utilisateur à l'origine de la requête et donc ses autorisations.

## Endpoints

**/user/**
- /user/new - Ajouter un nouvel utilisateur (ex: page d'inscription)<br>
: - username:string - Nom d'utilisateur<br>
: - email:string - Adresse e-mail<br>
: - password:string - Mot de passe<br>
: -> Returns: id:int - Identifiant de l'utilisateur créé. <br>
- /user/changeUsername - Modifier le nom d'utilisateur<br>
: - newUsername:string - Nouveau nom d'utilisateur<br>
- /user/changePassword - Modifier le mot de passe (la confirmation se fait côté client)<br>
: - newPassword:string - Nouveau mot de passe de l'utilisateur<br>
- /user/follow - Suivre une association<br>
: - org:int - L'identifiant de l'association à suivre<br>
: - mail:bool - Si true : Recevoir les mails d'info de l'association <br>
- /user/unfollow - Arrêter de suivre une association<br>
: - org:int - L'identifiant de l'association <br>
- /user/toggleMail - Intervertir entre recevoir et ne pas recevoir les mails d'information d'une association<br>
: - org:int - L'identifiant de l'association suivie<br>
- /user/delete - Supprimer un utilisateur<br>

**/theme/** <br>
- /theme/new - Ajouter un thème<br>
: - name:string - Nom du thème<br>
: -> Returns: id:int - Identifiant du thème<br>
- /theme/delete - Supprimer un thème <br>
: - id:int - Identifiant du thème<br>
- /theme/changeName - Modifier le nom d'un thème <br>
: - id:int - Identifiant du thème<br>
: - name:string - Nouveau nom du thème<br>

**/org/**<br>
- /org/new - Ajouter une association<br>
: - name:string - Nom de l'association<br>
: -> Returns: id:int - Identifiant de l'association ========! UTILE ?<br>
- /org/changePicture - Modifie l'image de profil (ex: logo) de l'association<br>
: - id:int - Identifiant de l'association<br>
: - file:any - Fichier de l'image<br>
- /org/changeName - Modifie le nom de l'association<br>
: - id:int - Identifiant de l'association<br>
: - name:string - Nouveau nom de l'association<br>
- /org/changeEmail - Changer l'adresse e-mail de l'association<br>
: - id:int - Identifiant de l'association<br>
: - email:string - Nouvelle adresse e-mail<br>
- /org/changeWebsite - Changer l'adresse du site principal de l'association<br>
: - id:int - Identifiant de l'association<br>
: - url:string - Nouvel URL<br>
- /org/changeFunding - Changer l'adresse du site de financement de l'association<br>
: - id:int - Identifiant de l'association<br>
: - url:string - Nouvel URL<br>
- /org/changePinned - Changer la vidéo qui est épinglée sur la page de présentation de l'association<br>
: - id:int - Identifiant de l'association<br>
: - vidId:int - Identifiant de la vidéo à épingler<br>
- /org/changeMembersNumber - Changer le nombre de membres de l'association, affiché sur la page de présentation<br>
: - id:int - Identifiant de l'association<br>
: - number:int - Nombre de membres de l'association<br>
- /org/changeDescriptionHeadline - Changer l'en-tête de la description de l'association<br>
: - id:int - Identifiant de l'association<br>
: - text:string - Texte de l'en-tête<br>
- /org/changeDescriptionBody - Changer le corps de la description (longue) de l'association<br>
: - id:int - Identifiant de l'association<br>
: - text:string - Texte du corps de la description<br>
- /org/changeTheme - Changer le thème de l'association<br>
: - id:int - Identifiant de l'association<br>
: - theme:int - Identifiant du thème<br>

**/vid/**<br>
- /vid/new - Ajouter une vidéo == NEEDS REVIEW <br>
: - title:string - Titre de la vidéo<br>
: - description:string - Description de la vidéo<br>
: - org:int - Identifiant de l'association qui upload la vidéo<br>
: - theme:int - Identifiant du thème de la vidéo (FACULTATIF)<br>
~~: - file:any - Fichier de la vidéo~~<br>
: - thumbnail:any - Miniature de la vidéo<br>
: -> Returns: id:int - Identifiant de la vidéo<br>
- /vid/upload - Utilisé par le client pour uploader un fichier vidéo == NEEDS REVIEW<br>
: - file:any - Le fichier<br>
- /vid/changeTitle - Modifie le titre d'une vidéo<br>
: - id:int - Identifiant de la vidéo<br>
: - title:string - Nouveau titre de la vidéo<br>
- /vid/changeDescription - Modifier la description de la vidéo<br>
: - id:int - Identifiant de la vidéo<br>
: - description:string - Nouvelle description <br>
- /vid/changeThumbnail - Modifier la miniature de la vidéo<br>
: - id:int - Identifiant de la vidéo<br>
: - thumbnail:any - Fichier de la miniature<br>
- /vid/changeTheme - Modifier le thème de la vidéo<br>
: - id:int - Identifiant de la vidéo<br>
: - theme:int - Identifiant du nouveau thème<br>
- /vid/delete - Supprimer une vidéo<br>
: - id:int - Identifiant de la vidéo à supprimer<br>

**/game/**<br>
- /game/new - Ajouter un jeu<br>
: - name:string - Nom du jeu<br>
: - description:string - Description du jeu<br>
: - org:int - Identifiant de l'association qui a les droits sur le jeu<br>
: - thumbnail:any - Fichier de la miniature du jeu<br>
: - game:any - Fichier du jeu<br>
: - theme:int - Identifiant du thème (FACULTATIF)<br>
: -> Returns: id:int - L'identifiant du jeu<br>
- /game/changeName - Modifier le nom du jeu<br>
: - id:int - L'identifiant du jeu<br>
: - name:string- Nouveau nom du jeu<br>
- /game/changeDescription - Modifier la description du jeu<br>
: - id:int - L'identifiant du jeu<br>
: - description:string - La nouvelle description du jeu<br>
- /game/changeThumbnail - Modifier la miniature du jeu<br>
: - id:int - L'identifiant du jeu<br>
: - thumbnail:any - Le fichier de la miniature<br>
- /game/changeTheme - Modifier le thème du jeu<br>
: - id:int - L'identifiant du jeu<br>
: - theme:int - L'identifiant du thème<br>
- /game/delete - Supprimer un jeu<br>
: - id:int - L'identifiant du jeu<br>
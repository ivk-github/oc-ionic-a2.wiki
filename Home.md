# Énoncé
Vous allez enrichir l'application que vous avez créée dans l'activité précédente.  

## Voici les fonctionnalités que vous allez ajouter :
* L'utilisateur devra être authentifié pour accéder à l'application.
* L'utilisateur pourra également se déconnecter de l'application.
* L'utilisateur pourra ajouter le nom de la personne qui emprunte l'élément, quand il choisit de le prêter. Le nom apparaîtra également dans page de liste correspondante et sera supprimé quand l'élément est rendu.
* Toutes les données seront récupérées et sauvegardées automatiquement dans l'appareil, avec la possibilité de les sauvegarder et les récupérer depuis un backend.
L'authentification et la base de données seront intégrées avec Firebase et la sauvegarde des données dans l'appareil avec ionic-storage. L'ajout du nom de la personne qui a emprunté l'élément se fera par formulaire, au choix réactif ou template. Dans tous les cas, le champ de nom sera requis au moment de prêter un élément. Vous ajouterez un bouton de validation aux pages de prêt qui permettra d'enregistrer l'état de l'élément sélectionné et qui fermera le modal (si ce n'était pas déjà le cas).

## Structure de l'application
Votre application devra présenter la structure suivante :

* Vous ajouterez :
  * Soit une page pour l'inscription d'un nouvel utilisateur et une page pour la connexion d'un utilisateur existant.
  * Soit une seule page pour gérer l'authentification avec un paramètre "mode" qui lui sera passé au moment de la navigation.

* L'ajout du nom de la personne, à qui l'élément est prêté, se fera dans le Modal LendBook ou LendCd.
Les List View seront modifiés pour afficher le nom de la personne qui a emprunté l'élément, uniquement si l'élément est prêté.
* L'authentification sera gérée par un service AuthService.
* La gestion des données se fera dans le service existant.
* La sauvegarde et la récupération des données du backend se fera depuis la page de réglages.
* La sauvegarde des données dans le device se fera automatiquement à chaque modification (y compris la récupération depuis le serveur).
* La récupération des données du device se fera automatiquement au démarrage de l'application.

# Livrable
Le dossier de votre projet devra être déposé sur un repo public Git (Github, Gitlab etc). Vous mettrez ensuite le lien vers ce Git dans un fichier texte. Enregistrez ce fichier au format pdf, compressez-le et déposez le .zip sur la plateforme. N’oubliez pas que le CLI vous crée automatiquement un repo local !

Pour plus d’informations sur l’utilisation de Git et de Github, n’hésitez pas à consulter le cours à ce sujet.

# Compétences évaluées
Cette activité permet de mettre en œuvre les compétences suivantes. Votre activité sera évaluée par vos pairs en fonction des critères associés à chaque compétence.

## Intégrer le native storage d'Ionic
### _Critères d'évaluation_
* La sauvegarde et la récupération des données dans le native storage sont automatiques et fonctionnent correctement.

## Communiquer avec le storage Firebase
### _Critères d'évaluation_
* Les méthodes de sauvegarde et de récupération des données dans Firebase fonctionnent correctement et utilisent un signal visuel (loader, toast…) pour confirmer les opérations à l'utilisateur.

## Implémenter un formulaire dans une application Ionic
### _Critères d'évaluation_
* Le formulaire pour ajouter le nom de la personne qui a emprunté l'élément, fonctionne correctement.

## Gérer l'authentification Firebase dans une application Ionic
### _Critères d'évaluation_
* L'utilisateur peut s'inscrire, se connecter et se déconnecter de l'application.
* L'utilisateur n'a accès aux parties fonctionnelles de l'application que s'il est connecté.

## Intégrer Firebase à une application Ionic
### _Critères d'évaluation_
* Le projet est bien créé sur Firebase et l'application est configurée correctement.

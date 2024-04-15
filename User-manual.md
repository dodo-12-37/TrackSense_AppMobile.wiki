# Fonctionnement de l'application
L'application mobile permet de récupérer un trajet à partir de l'application embarquée et d'envoyer ce trajet vers l'API pour qu'il soit sauvegardé dans la base de données. Enfin, elle permet de consulter les trajets effectués.

## Page principale
Les trajets enregistrés dans la base de données sont affichés sur la page d'accueil. Chaque trajet est affiché dans un rectangle contenant des informations sommaires sur le trajet (date, distance, nom du trajet planifié).

Pour récupérer les trajets enregistrés dans la base de données, il suffit de tirer l'écran vers le bas.

Si aucun trajet n'est présent dans la base de données ou si vous n'êtes pas connecté à internet, aucun trajet ne pourra s'afficher.

![pageNoData](https://github.com/dodo-12-37/TrackSense_AppMobile/assets/97980855/6f537e51-ce7b-48ac-888c-ecffccb31b45)


Dans la barre d'outils, un bouton nommé TrackSense permet de passer à la page de connexion au TrackSense. Un autre bouton permet d'accéder aux paramètres de l'application.

## Page de connexion Bluetooth
Cette page est accessible en appuyant sur le bouton TrackSense de la page d'accueil. Dès la navigation, un scan d'une durée de une seconde est effectué, à l'issu duquel les appareil TrackSense à proximité sont affichés.

En cliquant sur un appareil, on peut s'y connecter. Si la connexion est établie, l'application mobile retourne à la page d'accueil.

Si un trajet a été effectué et est enregistré dans la mémoire du TrackSense, il sera envoyé automatiquement vers l'application mobile. Un bandeau s'affichera sur la page d'accueil le temps du transfert afin de demander à l'utilisateur de ne pas éteindre son TrackSense.

![pullingConnexionBT](https://github.com/dodo-12-37/TrackSense_AppMobile/assets/97980855/49d711a5-d710-4780-90c4-9dcaedf23c9d)


## Détails d'un trajet
En appuyant sur un trajet depuis la page d'accueil on navigue vers la page **Statistiques** qui permet de consulter des informations détaillées sur le trajet sélectionné.

![pageDetailsTrajet](https://github.com/dodo-12-37/TrackSense_AppMobile/assets/97980855/b32ff9aa-42a0-4898-90db-88ae2bc4d64b)

## Paramètres
La page **Paramètres** permet de configurer l'appareil TrackSense et l'application mobile

![settings](https://github.com/dodo-12-37/TrackSense_AppMobile/assets/97980855/842a426a-a769-49be-b431-d6d66b20b257)

### Modifier le lien de l'API

L'option "Modifier URL d'API" vous permet d'ajouter l'URL de votre API. 
- Si vous hébergez l'API en ligne, vous devrez renseigner votre url sous le format suivant : `https://[votre url]/api`
- Si vous hébergez l'API en local seulement, vous devrez renseigner votre adresse IP sous le format suivant : `http://[votre adresse IP]/api`

Vous pourrez ensuite créer un compte grâce à l'option "Créer un compte".

![changeAPIURLDemo2](https://github.com/dodo-12-37/TrackSense_AppMobile/assets/97980855/51b4ff8f-0d73-42bc-b6bc-c95ee477e59a)

### Créer un compte

L'application TrackSense ne permet pas encore la création de compte utilisateur complet. Vous pouvez toutefois créer un compte dans l'API en renseignant simplement un nom d'utilisateur. Vous pourrez ainsi ajouter des trajets sous différents nom d'utilisateurs.

![image](https://github.com/dodo-12-37/TrackSense_AppMobile/assets/97980855/1ddacbe0-2927-470c-87ce-20726c009e3f)

### Changer de compte

Les fonctionnalités de connexion et de déconnexion n'ont pas encore été ajoutées à l'application. Vous pouvez toutefois changer de compte à partir de l'option **Changer de compte** de la page de paramètres.

![image](https://github.com/dodo-12-37/TrackSense_AppMobile/assets/97980855/7778de94-e8ae-4515-9917-e6c5e426bfba)

### Modifier l'orientation de l'écran du TrackSense

Vous pouvez modifier l'orientation de l'écran de votre appareil TrackSense à partir de la page de paramètres. Pour que les options s'affichent, vous devez d'abord [connecter l'appareil TrackSense](#page-de-connexion-bluetooth) à partir de l'application mobile.

![image](https://github.com/dodo-12-37/TrackSense_AppMobile/assets/97980855/bcf6d934-230e-4736-941e-beee710c12d8)

***

Vous pouvez passer à la suite [ici](https://github.com/dodo-12-37/TrackSense/wiki#5-manuel-dutilisation).

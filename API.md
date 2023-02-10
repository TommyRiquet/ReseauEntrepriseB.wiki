## Choix technologies backend
### NodeJS

<img width="50" alt="etape1" src="https://user-images.githubusercontent.com/99193770/217792715-99898d17-6414-4ac4-bc83-cf93940b328a.png">

NodeJs est une plateforme libre en javascript.
Nous avons choisi d’utiliser NodeJs car nous connaissons tous cette technologie et nous savons tous utiliser le langage javascript. 
Voici quelques avantage de NodeJS :
-	**Evolutif** car il est capable de gérer un grand nombre de connexions simultanées avec un débit élevé.
-	**Paquets**, il existe beaucoup de paquets Node.js open source qui peut simplifier le travail.
-	**Solide**, Node.js est écrit en C et C++, cela le rend rapide et ajoute des fonctionnalités tel que le support réseau.
-	**Asynchrone**, cela permet d’éviter les attentes et que plusieurs requêtes soient lancée en parallèles

### Express Js
<img width="200" alt="etape1" src="https://user-images.githubusercontent.com/99193770/217793574-a845d616-1b6c-4f95-b4b5-7a541cf2d9bf.png">

Express.js est une plateforme full stack étant donné qu'elle permet d’utiliser un seul langage pour le front-end et le back-end.

### Express validor

<img width="125" alt="etape1" src="https://user-images.githubusercontent.com/99193770/217794022-c39ddf0b-bf59-476e-bdb6-442ca3696a6c.png">

Nous avons utilisé express validator. Cela peut aider à améliorer la sécurité, la qualité et l’expérience utilisateur de l’application en permettant une validation efficace et flexibilité des données d’entrée.<br>

Quelques avantages : <br>
 - Valider les données  des requêtes http pour s’assurer qu’elles sont valides et conformes à certaines règles définies. Cela permet de prévenir certaines erreurs et vulnérabilité de sécurité qui pourraient arriver si les données d’entrée ne sont pas bien validées. <br>
- Il peut envoyer des messages d’erreur pour informer l’utilisateur des erreurs dans le formulaire soumis

## Documentation API
|Méthode | / |  Description |
| ------------- | ------------- | ------------- |
| GET  | /users | Récupère l'entiereté de la table users |
| GET  | /users/updateFormer  | Récuperer les utilisateurs avec le role waiting  |
| GET  | /users/authentification  | Authentifie les users qui se connecte au site  |
| GET  | /formations | Récupérer toutes les formations  |
| GET  | /formations/:id | Récupère une formation en fonction de son id |
| PUT | /updateFormer | Attribue le rôle 'former' à un utilisateur  |
| PUT | /updateStudent | Attribue le rôle 'student' à un utilisateur   |
| POST| /users/register| Inscrit un nouvel user dans la table users|
| POST| /formations/postFormations| Créer une nouvelle formation dans la table formations |


## Descriptions API

* /users

Cette requête utilise la méthode GET et ne demande aucun paramètres pour être appelée.
Elle fait un "SELECT *" dans la table "users".


* /users/authentification

Cette requête utilise la méthode GET. Elle récupere le nom utilisateur et le mot de passe
dans le frontend (formulaire). Elle les compare ensuite avec les noms et mots de passe dans 
la table users. Si ces derniers ne sont pas trouvé, un message d'erreur s'affiche, sinon, en 
cas de confirmation, une session est créé en générant un sessionUUID associé au nom d'utilisateur
dans la table sessions.


* /users/register

Cette requête utilise la méthode POST. Elle récupère le nom utilisateur, le mot de passe et l'adresse mail.
Son ID est générer automatiquement (serial) lors du submit. Il va pouvoir demander a être étudiant 
ou formateur lors de l'inscription. Dans le cas de l'etudiant, il recevra directement le role "student"
, alors que dans le second cas, il rececvra le role "waiting" qui necessitera la supervision d'un "admin"
pour recevoir le role voulu.


* /users/formerValidation

Cette requête utilise la méthode GET. Elle ne demande aucun paramètres pour être appelée.
Elle fait un "SELECT" dans la table "users" pour récuperer l'id le nom et le mail des utilisateurs
dont le role est "waiting".


* /users/updateStudent

Cette requête utilise la méthode PUT. Elle récupère l'id utilisateurs dans le frontend (body) et 
défini son role comme "student" sauf si son role actuel est admin, dans quel cas il sera immuable.


* /users/updateStudent

Cette requête utilise la méthode Put. Elle récupère l'id utilisateurs dans le frontend (body) et 
défini son role comme "former" sauf si son role actuel est admin, dans quel cas il sera immuable.


* /formations

Cette requête utilise la méthode GET et ne demande aucun paramètres pour être appelée.
Elle fait un "SELECT *" dans la table "formations".


* /formations/:id

Cette requête utilise la méthode GET. Elle nécéssite l'id de la formation pour être appelée.
Elle fait un "SELECT *" dans la table "formations" pour celle qui a l'id recherché.


* /formations/postFormations

Cette requête utilise la méthode POST. Elle nécéssite le nom du formateur ainsi que le titre et le contenu
de la formation pour créer une nouvelle formation dans le tableau 'formations'. Au moment de la création, une
id est générée automatiquement (serial).




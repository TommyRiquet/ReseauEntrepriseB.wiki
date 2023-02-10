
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
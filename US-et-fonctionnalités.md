
## 1) en tant qu'utilisateur non enregistré j'aimerais me créer un compte étudiant.

fonctionnalité qui fournit un formulaire avec une adresse email, un pseudo et un mot de passe. Après cela l'utilisateur appuie sur le bouton submit et sera redirigé vers la page d'accueil.

### critère d'acceptation

- l'utilisateur à bien accès à la bibliothèque après inscription.
- l'utilisateur non enregistré arrive sur une page connexion/inscription en premier lorsqu'il accède au site.

## 2) en tant qu'utilisateur non enregistré j'aimerais me créer un compte formateur.

fonctionnalité similaire à la fonctionnalité 1, il faudra en plus préciser via un checkbox si l'utilisateur désire bénéficier du statut de formateur à faire valider par l'admin.

### critères d'acceptations

- L'utilisateur après pression du bouton submit est renvoyé sur une page "en attente de validation" en attendant la validation de l'admin. 
- Une fois que l'administrateur à validé l'inscription, l'utilisateur est redirigé vers la page d'accueil.


## 3) en tant qu'administrateur j'aimerais valider un compte formateur.

Fonctionnalité qui permet à l'administrateur de validé l'inscription d'un formateur (lorsqu'un utilisateur s'inscrit en cochant le checkbox "formateur"). Il aura accès à une page "formateur en demande" avec le nom et le mail et un bouton de validation.

### critères d'acceptations

- L'administrateur est prévenu (par mail) lorsque un formateur souhaite se créer un compte (il voit quelle est l'adresse mail de ce formateur et détermine si il est bien légitime).
- Grâce à un bouton "valider l'inscription", il peut valider l'inscription de ce formateur et ce dernier disposera donc d'un compte formateur.

## 4) en tant qu'utilisateur(étudiant, formateur, administrateur) j'aimerais me connecter à mon compte.

fonctionnalité qui permet à un utilisateur inscrit d'accéder à une page d'entrer son pseudo et son mot de passe afin d'avoir accès à la page bibliothèque.

### critères d'acceptations

- l'utilisateur accède à la page en cliquant sur l'onglet "connexion".
- L'utilisateur entre son pseudo et son mot de passe et clique sur "submit".
- Si le pseudo n'existe pas dans la DB, un message d'alerte est envoyé "cette utilisateur n'existe pas".
- Si le mot de passe est incorrecte, un message d'alerte est envoyé "mot de passe incorrect".
- Une fois le bouton "submit" pressé, l'utilisateur est redirigé vers la page "bibliothèque". 

## 5) en tant qu'utilisateur (étudiant, formateur, administrateur) j'aimerais accéder à l'ensemble des créations des autres utilisateurs via une bibliothèque.

Fonctionnalité qui consiste en une page contenant tous les documents créé par les formateurs. Chacune de ces création identifie son créateur et le titre . En cliquant sur un titre il aura accès au document.

### critères d'acceptations

- L'utilisateur doit être redirigé vers cette page après s'être connecté.
- L'utilisateur peut également accéder à cette pa

## 6) en tant que formateur et administrateur j'aimerais pouvoir poster un(des) écrit(s) afin de compléter la bibliothèque du site accessible aux autres utilisateurs.

cette fonctionnalité permet à un formateur/administrateur d'ajouter un "livre" à une bibliothèque (sur la page bibliothèque). une fois l'outil de création ouvert il pourra ajouter un titre, et écrire le contenu avant de le valider via un bouton submit.

### critère d'acceptation

- une fois le bouton submit appuyer l'utilisateur est renvoyé à la page d'accueil et il peut bien consulter son oeuvre à partir de la bibliothèque.
- une fois le bouton "ajout" à été sélectionné, j'ai bien accès à une page avec 2 champs, 1 pour le titre et un autre pour le texte ainsi qu'un bouton submit.

## 7) en tant qu'utilisateur j'aimerais pouvoir revenir sur la page d'accueil (bibliothèque) une fois ma consultation finie.

cette fonctionnalité offre un bouton "revenir à la page d'accueil" sur une page de formation afin de finir la consultation.

### critères d'acceptations

-une fois le bouton appuyer, je reviens bien sur la page d'accueil.
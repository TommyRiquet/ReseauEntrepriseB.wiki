<p align="center">
    ![schema DB](https://github.com/TommyRiquet/ReseauEntrepriseB/blob/web/images/schemaDB.png)
</p>


## Decription du schéma de la base de données.

* Sur le site Brainwash, les utilisateurs doivent choisir un pseudo, un mot de passe et une adresse mail. De plus un role (admin / student / former) leur sera attribué par l'administrateur et un id sera généré à la création du compte.


* Un formateur (role = former) sera apte à poster une ou plusieurs formations. Ces formations devront avoir un id, le pseudo de l'auteur de la formation, un titre et le contenu.

* Un dernier tableau est nécessaire pour la création de session contenant un pseudo et un sessionUUID généré automatiquement.
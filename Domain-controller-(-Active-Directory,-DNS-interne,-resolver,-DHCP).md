# Mise en place du Domain controller

Le Domain Controller sera ne charge de plusieurs services : l'Active Directory, le DNS interne, le resolver et DHCP. Le DC sera mis en place à base d'un Windows server dont l'iso est disponible en ligne. Nous avons dans notre cas utilisé le fichier d'évaluation SERVER_EVAL_x64FRE_en-us.iso disponible [ici](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2022). Nous avons mis en place une nouvelle machine virtuelle sur ProxMox et avons lancé le boot du serveur pour le configurer.


Une fois le boot effectué nous allons sélectionner dans la sélection d'OS "Windows server _____ standard _____ (Desktop Expérience)".  Desktop experience nous permets d'avoir une interface graphique pour configurer notre machine. Ce sera de cette manière beaucoup plus visuelle. Il faut ensuite lire et accepter les conditions d'utilisations, choisir l'option "Upgrade" et choisir l'emplacement d'installation de l'OS. Suite à l'installation il faudra fournir un mot de passe pour le compte administrateur du serveur. Attention à la disposition du clavier !

[Screens wiki admin 3]

## Configuration du Windows server


Une fois l'installation terminée nous devons : 
- Changer le nom de la machine
- Modifier la date et l'heure
- Configurer l'adresse IPv4, la passerelle par défaut et le serveur DNS


### 1. Changer le nom de la machine

1) Se connecter à la machine.
2) Faire un clique-droit sur la barre de tâches et cliquer sur "System".
3) Dans "About", cliquer sur "Rename this PC"
4) Mettre le nom voulu (__rem__ : Les points ne sont pas autorisés dans les noms de PC).

<details>
<summary>  <h1>📷</h1> </summary>
<br>

![Capture d'écran_20221109_141221](https://user-images.githubusercontent.com/92374656/200845954-213c4399-6fdf-4aa5-a195-2aeb1526458c.png)   
 
![Capture d'écran_20221109_141231](https://user-images.githubusercontent.com/92374656/200845959-87c13c13-b1b3-438f-a76f-4174f7e354cb.png)  

![Capture d'écran_20221109_141237](https://user-images.githubusercontent.com/92374656/200845962-7c291b6c-7941-4411-92f6-3ae55c3c9d74.png)  
   
![Capture d'écran_20221109_141259](https://user-images.githubusercontent.com/92374656/200845965-78b9f8f0-4607-489f-8b80-cc6767dd84bf.png)

![Capture d'écran_20221109_141323](https://user-images.githubusercontent.com/92374656/200845967-bd0fa8ea-63be-47a6-841e-375c7b8d5f5c.png) 

</details> 

### 2. Modifier la date et l'heure

Cette étape est très importante et peut poser de gros problèmes si pas fait correctement. L'AD utilise un système de communication sécurisée avec Kerberos. Ce système utilise un "Ticket Granting Server" (TGS) qui utilise un timeout pour jeter les demandes trop anciennes (environs 5 minutes). En configurant l'heure et la date de manière différente sur les différentes machines les requêtes seront directement jetées. 

1) Dans les paramètres Windows, aller dans "Date & time".
2) Modifier le fuseau horaire selon notre choix. On devra utiliser ce même fuseau horaire pour les autres machines.

<details>
<summary>  <h1>📷</h1> </summary>
<br>

 
![Capture d'écran_20221109_142043](https://user-images.githubusercontent.com/92374656/204506291-5cc8eadb-eccb-415b-8424-1bfb69472148.png)
![Capture d'écran_20221109_142101](https://user-images.githubusercontent.com/92374656/204506296-7d9378f2-f94b-478e-bbd7-a94793d23357.png)
![Capture d'écran_20221109_142119](https://user-images.githubusercontent.com/92374656/204506298-d1657618-6d34-4c21-bcc3-1f7aa446a298.png)
![Capture d'écran_20221109_142136](https://user-images.githubusercontent.com/92374656/204506299-63e09c34-dcd2-45aa-9408-6f93c5364c06.png)


</details> 

### 3. Configurer l'adresse IPv4, la passerelle par défaut et le serveur DNS.

1) Dans les paramètres Windows, aller dans "Network and Internet".
2) Cliquer sur "Show available Networks".
3) Faire un clique-droit sur la connexion Ethernet disponible et cliquer sur "Properties".
4) Sélectionner "Internet Protocole Version 4" et cliquer sur "Properties".

![image](https://user-images.githubusercontent.com/93135833/204388155-b8fdae71-7063-4839-99fc-4caff484f8b8.png)

5) Introduire l'adresse IP en respectant le document d'adressage qui nous a été fourni.
6) Mettre comme passerelle par défaut 10.0.120.254.
7) Mettre comme premier choix de serveur DNS l'adresse localhost (1.1.1.1). On fait ça car l'AD servira de DNS pour le domaine qu'il gère.![image]https://user-images.githubusercontent.com/93135833/218051641-5f3ec5fe-3330-4f36-a68e-3f5832b68a69.png)
 

<details>
<summary>  <h1>📷</h1> </summary>
<br>
accéder aux Properties de la connexion Ethernet : 

  
![image](https://user-images.githubusercontent.com/93135833/204387566-3530abc8-276e-4946-ba62-0e71cf55fb3a.png)  

![image](https://user-images.githubusercontent.com/93135833/204387842-7191f07f-66fd-4bee-b41d-d00a028ba867.png)  

![image](https://user-images.githubusercontent.com/93135833/204387958-21611cac-534e-4f02-985b-df08eb1276c5.png)  

</details> 



## Configuration du Domain Controller sur le Windows Server

Après l'installation du serveur Windows, nous devons configurer le contrôleur de domaine. Pour ce faire, depuis l'application "Server Manager", cliquez sur "Manage" > "Add Roles And Features". Dans notre cas, sélectionnez la première option car nous voulons un "Domain Controller". Dans les server rôles, choisissez les différents services que nous voulons mettre en place : 
- Active Directory Domain Services
- DHCP server
- DNS server

Pour Active Directory et DNS une fenêtre va s'ouvrir, cochez la case qui inclue les outils de management, ceux-ci nous permettront de plus facilement gérer le serveur DNS. Après avoir coché les différents services appuyez sur "next".

Il faut ensuite promouvoir le serveur en tant que domain controller, cliquez sur le drapeaux jaunes et sur "Promote server to domain controller".



[/!\ captures]


[Ajout de la foret]
## Installation de l'AD
On a été dans Add Roles and Features et on a installer l'AD. Le DNS s'installera en même temps.
On a créé une nouvelle fôret et on a mit un domain brainwash.local


# Active Directory

## Gestion de l'AD avec la console ADUC
### Ajouter un utilisateur
On va dans Tools->Active Directory Users and Computers et on clique sur Create an user  
![image](https://user-images.githubusercontent.com/93135833/218057446-0389940c-0887-4681-ab6c-ba09998a5840.png)  
On note différentes informations.  
![image](https://user-images.githubusercontent.com/93135833/218058276-cca5f39f-8954-4f3d-8302-cdaab02d1eaf.png)  
![image](https://user-images.githubusercontent.com/93135833/218058331-06599bf8-3246-4dac-b24c-80ddd71157de.png)  
### Ajouter un groupe 
On clique sur Create a group.  
![image](https://user-images.githubusercontent.com/93135833/218058738-6d2cfbd7-d7b6-40b5-80f2-ed082195f370.png)  
### Pour ajouter un utilisateur à un groupe  
On fait un clic droit sur un utilisateur et on fait **Add to a group**.  
![image](https://user-images.githubusercontent.com/93135833/218059074-479d65dc-5849-43fd-b3cb-9d4137dddf43.png)  








## Script d'automatisation de création d'utilisateurs

<details>
<summary>  <h3> 📁 Script Powershell </h3> </summary>

```ps1

#Dans le path des scripts : powershell ./addUsers.ps1 'C:\Scripts_et_csv_TP\csvScripts\addUsers.csv'

# import du module Active Directory pour pouvoir lancer des commandes AD 
Import-Module ActiveDirectory


$users = Import-Csv -Path $args[0] -Header "username","firstname","lastname","password"

 
# Boucle qui, pour chaque utilisateur défini dans le csv ....
foreach($user in $users){

    # On récupère les différentes données
    $username = $user.username
    $firstname = $user.firstname
    $lastname = $user.lastname
    $password = $user.password


    # On vérifie s'il n'y a pas déjà un utilisateur existant avec ce nom
    if(Get-ADUser -Filter {samAccountName -eq $username}){
        Write-Host "Il existe déjà un utilisateur $username"
    }

    # Si aucun utilisateur avec ce nom d'utilisateur existe
    else{
        New-ADUser `
            -Name "$lastname $firstname" `
            -SamAccountName $username `
            -GivenName $firstname `
            -SurName $lastname `
            -Enabled $true `
            -DisplayName "$lastname $firstname" `
            -Path "OU=utilisateurs, DC=l1-3, DC=lab" `
            -AccountPassword (ConvertTo-SecureString $password -AsPlainText -Force) `
            -PasswordNeverExpires $true `
            -ChangePasswordAtLogon $false

        Write-Host "L'utilisateur $username a été créé."

    }
}

```

</details> 

Ce script va chercher des données concernant des utilisateurs dans un fichier .csv et il les utilisera pour créer de nouveaux utilisateurs dans l'AD. Dans ce script nous mettons dans le fichier .csv le nom d'utilisateur, le prénom, le nom de famille et le mot de passe utilisé pour se connecter au compte.

On lance ce script dans l'invite de commande en indiquant le path du fichier .csv à utiliser en tant que paramètre : 
```ms-dos
powershell ./<PATH-SCRIPT> <PATH-CSV>
```

Déroulement du script : 
1. On importe le module ``activedirectory`` pour pouvoir utiliser des commandes AD dans le script.
2. On récupères les données dans le fichier .csv en utilisant ``Import-CSV``. On fourni son path via le premier (et seul) paramètre de la commande. On indique également les headers via le paramètre ``-Headers`` à utiliser pour repérer quelle donnée correspond à quoi. On stocke les données dans une variable ``$users``.
3. On utilise une boucle "foreach" pour cibler les différents utilisateurs, présent dans ``$users``, à créer.
4. On stocke les différentes données dans des variables pour pouvoir les réutiliser plus facilement plus tard.
5. On vérifie si l'utilisateur qu'on veut créer n'existe pas déjà en vérifiant si un utilisateur possède déjà le nom d'utilisateur qu'on veut utiliser. On fait cela grâce à la commande ``Get-ADUser``. Cette commande nous permet de chercher un utilisateur dans l'active directory. On ajoute un filtre à la recherche pour récupérer l'utilisateur avec le même nom d'utilisateur : ``Get-ADUser -Filter {samAccountName -eq $username}``. Si un utilisateur avec ce samAccountName existe déjà, on n'en crée pas un nouveau (si on essayait, on aurait une erreur).
    >_rem : le samAccountName d'un utilisateur AD est unique_
6. Si aucun utilisateur n'existe avec ce samAccountName, on le crée avec la fonction ``New-ADUser``. On indique le nom du compte, prénom, nom de famille, samAccountName ainsi que : 
- le DisplayName : Le nom du compte affiché sur l'écran de connexion.
- le fait qu'il soit activé : ``ps1 -Enabled $true``
- le fait que l'utilisateur ne devra pas modifier son mot de passe la première fois qu'il se connecte : ``ps1 -ChangePasswordAtLogon $false ``
- le fait que le mot de passe n'expire pas : ``ps1 PasswordNeverExpires $true ``
- l'endroit où doit être créé l'utilisateur : ``ps1 -Path "OU=utilisateurs, DC=l1-3, DC=lab" ``. Ici on crée l'utilisateur dans l'Organizational Unit "utilisateurs" dans le domaine "l1-3.lab".
- le mot de passe qu'on convertit d'un String vers un SecureString : ``ps1  -AccountPassword (ConvertTo-SecureString $password -AsPlainText -Force) ``

<details>
<summary>  <h3> 📁 exemple de fichier .csv pour le script 1 </h3> </summary>

```csv
"jLeblanc","Juste","Leblanc","LePetitChevalDeManege123"
"Doneux","Alexandre","Doneux","User123"
"jFlemal","Jarod","Flemal","User123"
"kKeurvels","Kevin","Keurvels","User123"

```

On définit une ligne par utilisateur qu'on veut créer. On indique dans l'ordre : le nom d'utilisateur qu'on veut utiliser, le prénom puis le nom de famille et ensuite le mot de passe.


</details> 


Nous allons mettre une automatisation pour la création d'utilisateurs. Nous allons faire en sorte que le script 1 se lance toutes les heures en allant chercher chercher le fichier .csv et en créant les utilisateurs présents pas encore créés.

1. Rendez-vous dans le planificateur de taches Windows ("Task Scheduler") et cliquez sur "Create task" à droite de la fenêtre.

<img width="389" alt="Capture d’écran 2023-01-05 à 14 01 54" src="https://user-images.githubusercontent.com/94830560/210815671-67656a40-fc9a-4e36-aa1e-65fb36261575.png">

2. Dans l'onglet "General" donnez un nom et une description à la tache et choisissez ``Windows Server 2022`` pour l'option "configure for".

<img width="626" alt="Capture d’écran 2023-01-05 à 13 44 43" src="https://user-images.githubusercontent.com/94830560/210816014-e8ee9fe9-3758-4254-98e8-e666dd66bbc1.png">

3. Dans l'onglet "Triggers" créer un nouveau trigger/déclencheur. Par défaut le trigger est le moment présent. On n'y touche pas. Cochez "Repeat task every :" et choisir une heure.

<img width="588" alt="Capture d’écran 2023-01-05 à 13 48 28" src="https://user-images.githubusercontent.com/94830560/210816187-8e86fa79-2f82-4bd2-922c-cd6ddee12bd3.png">

4. Dans l'onglet "Actions" créer une nouvelle action. On choisit de lancer un programme : le PowerShell. On va donc dans la première case aller chercher l'exécutable de PowerShell (``C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe``). Dans la case "And arguments" on va mettre la commande Powershell qu'on veut lancer : `` <path du script> <path du fichier csv>``. Référez-vous à la partie plus haut concernant le script 1.

<img width="445" alt="Capture d’écran 2023-01-05 à 15 32 29" src="https://user-images.githubusercontent.com/94830560/210818493-6cdd297a-9994-41d0-b479-91a248dea084.png">

5. Dans l'onglet "Conditions" cochez "Start only if the following network connection is available:" et sélectionnez le domaine adéquat. Vous pouvez laisser le reste comme il est. 

<img width="622" alt="Capture d’écran 2023-01-05 à 13 57 35" src="https://user-images.githubusercontent.com/94830560/210819495-cd61f178-e3b9-44d9-aac4-856a59a62cff.png">

6. Dans l'onglet "Settings" cochez "Stop the task if it runs longer than:" et sélectionnez une heure. Cela évitera qu'une tache reste bloquée alors qu'une nouvelle instance de a tache est démarrée. Vous pouvez laisser le reste comme il est.

<img width="627" alt="Capture d’écran 2023-01-05 à 13 56 40" src="https://user-images.githubusercontent.com/94830560/210820312-8bd4cb1b-f12d-4632-9f30-08706f592bb4.png">


Terminez ensuite la configuration. Vous pourrez voir dans la liste des taches définies quand est la prochaine fois qu'elle est sensée être lancée. Vous pouvez tester la tache en sélectionnant la tache dans la liste et cliquer sur "Run" dans la liste d'actions à droite de la fenêtre.

<img width="1127" alt="Capture d’écran 2023-01-05 à 16 44 35" src="https://user-images.githubusercontent.com/94830560/210821650-05dedf34-0416-4722-aefe-72ea469fff68.png">



# DNS interne
## Ajouter un hôte dans le DNS interne
Pour cela, on va dans la config du DNS (Manage->DNS). On fait un clic droit sur le nom du domaine et on ajout un hôte.
![image](https://user-images.githubusercontent.com/93135833/218052190-a0d76649-d393-4bd5-a7eb-3af605e597d4.png)   
![image](https://user-images.githubusercontent.com/93135833/218052234-fcfa9fe9-56f1-4a6b-99a3-2ef5fb624b94.png)  

# Relai SMTP
Ceci est assez simple une fois que le serveur mail fonctionne et est opérationnel.
Vu le manque de temps pour rédiger le rapport, je mets le lien vers ce merveilleux tuto qui le montre très bien:  
https://rdr-it.com/installation-configuration-serveur-smtp-windows-server/   
Il faut juste aller dans le DC, installer les services Accès à distance et Serveur SMTP. Puis on fait Next, Next, Next. Ensuite, on trouve **Gestionnaire des services Internet (IIS) 6.0**. On indique plusieurs infos (le nombre max de caractères,... . Finalement, on doit indiquer le nom du serveur mail (son FQDN). Voilà, cela devrait fonctionner.
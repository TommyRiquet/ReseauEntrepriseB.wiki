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




## Ajouter un hôte dans le DNS interne
Pour cela, on va dans la config du DNS (Manage->DNS). On fait un clic droit sur le nom du domaine et on ajout un hôte.
![image](https://user-images.githubusercontent.com/93135833/218052190-a0d76649-d393-4bd5-a7eb-3af605e597d4.png)   
![image](https://user-images.githubusercontent.com/93135833/218052234-fcfa9fe9-56f1-4a6b-99a3-2ef5fb624b94.png)  


# Active Directory

## Gestion de l'AD avec la console ADUC


## Connecter un ordinateur à l'AD


# DNS interne



# Resolver



# DHCP
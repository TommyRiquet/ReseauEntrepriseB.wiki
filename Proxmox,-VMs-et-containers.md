# Proxmox
## Installation physique de proxmox :

Les 2 servers Proxmox sont configurés de la meme façon, nous n'allons donc spécifier qu'une seule configuration.

## Configuration du server : 

L'OS est installé sur 2 disques en RAID1 pour assurer une redondance en cas de panne.

4 autres disques servent pour le stockage et sont configurés en RAID5 

un nouvel utilisateur a ete créé dans le BIOS avec le identifiants suivants : 

username: GroupeB

password: BrainWash

## Shéma logique : 

![PVE](https://user-images.githubusercontent.com/64018210/218048884-00f26ff7-7148-4da0-a15d-397f5eea0fd7.png)


## Explication du shéma : 

Le port de management est sur VMBR0 qui est mapé sur ENO1 et permet d'acceder a l'interface de gestion de proxmox sur l'IP 10.0.101.2

Le port ENO2/VMBR1 connecte le edge router au premier firewall pfSense 

Le port ENO3/VMBR2 fait passer toutes les Vlans de la zone User vers le switch 


# VM Zones

# PfSense
## Configuration sur proxmox
### Création des interfaces
![image](https://user-images.githubusercontent.com/93135833/217488034-e1b2c29b-ce34-421c-a78f-651bcc64ae5f.png)

### Ajout image ISO
![image](https://user-images.githubusercontent.com/93135833/217484885-05ceeb4a-661a-4c42-9103-0a3502da7eba.png)
### Création VM
![image](https://user-images.githubusercontent.com/93135833/217485320-8e6a9d2f-fbd0-4c34-b9a4-1f39394f846a.png)
![image](https://user-images.githubusercontent.com/93135833/217485548-2ebf0b55-13af-4a3e-8e3e-066bec384fd6.png)
![image](https://user-images.githubusercontent.com/93135833/217485872-f1fa606d-38ff-446d-b99d-f60f34f24aa4.png)
![image](https://user-images.githubusercontent.com/93135833/217486058-215e1555-6eff-4424-93fe-15180aa13bad.png)

## Configuration du firewall
### Création des Vlans 
Dans un premier temps, nous allons sur pfsense dans la partie interface Vlans. Dans celle-ci, nous créons les différentes Vlan que nous aurons besoin dans notre infrastructure comme le Vlan IT, Direct, etc. Lors de la configuration des Vlans, nous leur donnons une description, un tag, mais aussi l'interface sur laquelle elle se trouve.  

![image](https://user-images.githubusercontent.com/71373028/218042135-0016c872-6ea0-4f16-b789-8e1ac131c2e1.png)

###Configuration des interface
Ensuite, nous devons associer ces Vlans à des interfaces logiques du firewall. Pour ça, dans Interface Assignments, nous ajoutons une interface pour toutes les Vlan que nous avons créée avant. Nous les modifierions après pour leur donner des IP et les ouvrir pour la communication. Une fois qu'on est dans une interface, on commence par l'activer pour ensuite lui donner une description. Pour donner une adresse ip V4, on la définie en tant que statique V4 et on lui donne l'adresse décidée qui sera la gateway de la Vlan ainsi que son mask.

![image](https://user-images.githubusercontent.com/71373028/218055834-9e555e43-ddf5-4600-8f08-482ef99c6885.png)
![image](https://user-images.githubusercontent.com/71373028/218055844-dc238590-dade-439b-b2ca-5da02f0df9eb.png)
![image](https://user-images.githubusercontent.com/71373028/218055855-02d77fb3-8c95-4a70-8112-45b14d469275.png)

### Configuration du vpn ipsec intersite

Nous avons créé un vpn entre les site France et Canada afin de permettre la communication entre ceux-ci. Pour ça, nous avons commencé par créer une liaison entre les deux sites. Ensuite, nous avons écrit tous les tunnels vers les différents Vlan de l'autre site afin qu'on puisse communiquer avec toute l'infrastructure. Dedans, nous avons indiqué l'IP concernée, le protocole et une adresse pour tester la connexion.
Ensuite, nous avons rajouté des règles au firewall pour permettre au différentes IP de communiqué entre les sites.
Et pour finir nous avons ouvert la connexion entre les sites pour permettre la communication  

![image](https://user-images.githubusercontent.com/71373028/218060649-ee2c9e13-2f96-4432-a7b8-ae4e4c4d0adb.png)
![image](https://user-images.githubusercontent.com/71373028/218060825-98d50104-e489-4580-b95a-f790d6cc2330.png)
![image](https://user-images.githubusercontent.com/71373028/218060856-83373da0-d3db-42b0-8e20-07f127636972.png)
![image](https://user-images.githubusercontent.com/71373028/218060874-cd9f8304-0ea3-4b3e-98fe-e9e86e1674f3.png)


# Containers
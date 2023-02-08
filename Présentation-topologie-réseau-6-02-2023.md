Présentation du schéma de topologie réseau auprès de M. Schalkwijk.

### Topologie physique
La topologie physique n'est pas terminée au moment de la réunion avec Monsieur Schalkwijk.  
Elle sera mise en priorité lors du daily meeting du mardi 07-02.  

### Topologie physique
Le routeur nommé ISP soit être renommé car c'est nous qui le gérons. Implémentation d'un routeur Cisco
qui aura pour adresse IP celle qui nous a été allouée.  
À partir de là, les 2 vlans, un pour la France et un pour le Canada seront créés.  
Pour plus de grnaularité, il faut créer autant de vlans que de sous réseaux.  

### Proxmox
Nous avons un interface WAN, un autre MANAGEMENT.  
Il faut déterminer ce que l'on fera des 2 interfaces restants.  

### Firewall
Nous n'avons qu'un firewall qui subit la communication inter-vlan, la communication vers et depuis Internet.  
Il faut dès lors prévoir un deuxième firewall qui se trouvera après le premier.  
Le premier devant la DMZ qui contient le Reverse Proxy et les serveurs suivants : 
- Relais SMTP
- External Web Server
- External SOA

Le deuxième est placé après le premier et devant la zone Trusted et Users. 
Un troisième firewall devant la zone Users uniquement n'est pas nécessaire car il n'y a pas d'infos sensibles.  
Comme les 2 firewalls sont mis en cascade, ils doivent être de types différents.  

### Switches
Il n'est pas nécessaire de mettre un switch L3 dans la Trusted Zone ni dans la DMZ. Un switch L2 suffit car gérer les acces lists côté switch n'a pas de sens, le firewall peut le faire et de manière plus précise.  

### DNS
Bind est le logiciel choisi pour le service DNS.  

### Apache vs Nginx
Apache est un logiciel qui crée un thread par requête tandis que Nginx a une architecture qui permet de gérer plusieurs requêtes en un seul thread. Il évolue en fonction du nombre de tâches.  
Le choix se fera quand nous aurons décidé entre virtualisation ou conteneurisation.  

### DB
Une deuxième DMZ est nécessaire pour contenir la DB.

### Table d'adressage
La table d'adressage n'a pas été présentée. Elle sera finalisée ce mardi 07-02.
# Gestion de projet

## Rôles internes à l'équipe

Ces rôles servent à définir la ou les personnes responsables d'un aspect précis du projet. Elle ne sera pas seule à travailler dessus mais sera en charge de l'organisation et de l'avancement de cet aspect.

### Responsable coordinateur de projet 

> **<u>Coordinatrice:</u>** Marina Quadu

**<u>Assistant Coordinateur:</u>** Thomas Deceuninck 

### Responsable sécurité

Supervise tous les aspects liés à la sécurité des systèmes et du réseau. Il gèrera entre autres le Firewall, le VPN, l'anti-virus, etc.

> **<u>Responsable Sécurité:</u>** Arnaud Meunier 

### Responsable mail

Mise en place et configuration de l'infrastructure mail (service de messagerie, trafic mail, relais SMTP, spam, etc.).

> **<u>Responsable Mail:</u>** Maxime Momin 

### Responsable services accessibles depuis internet

Gestion de l'accès à internet, mise en place et configuration du service DNS interne et externe.

> **<u>Responsable Internet:</u>** Firmin Moyen

### Responsable ressources informatiques

Responsable de l'installation et la configuration des serveurs (? -> tous ? LDAP, file sharing, ... ?)

> **<u>Responsable Ressource Informatique:</u>** Louis Lombaert

### Responsable des rapports

> **<u>Responsable Rapport:</u>** Alexandre Doneux 

### Gestionnaire du temps

> **<u>Gestionnaire de temps:</u>** Keurvels Kevin 

### Responsable de la bonne collaboration entre les équipes

> **<u>Responsable Collaboration:</u>** Sebastien botty

### Responsable timesheet

> **<u>Responsable TimeSheet:</u>** Tommy Riquet

### Responsable état des lieux

> **<u>Responsable état des lieux:</u>** Brice Ronald 

### Responsable photos

> **<u>Responsable Photo:</u>** Pauline Vanderhulst 

### Responsable Github

> **<u>Responsable Github:</u>** Tommy Riquet


## Rôles lors des réunions (internes et avec d'autres équipes)

### Animateur

Gère la parole au sein d'une réunion en faisant attention à ce que tout le monde participe et que chacun soit écouté quand il parle. Il gère également les sujets traités et fait en sorte que la discussion ne s'éloigne pas trop de ceux-ci. En cas baisse de motivation il aura pour devoir de relancer la discussion.

### Gestionnaire de temps

Veille à la bonne répartition du temps au cours de la réunion. Il faut assigner à chaque élément de discussion un temps approprié en fonction du temps disponible. La personne responsable de la gestion du temps aura comme responsabilité de prévenir l'équipe si on risque de manquer de temps et indiquer qu'il faut accélérer le tempo.


### Scribe

Aura comme rôle de noter des idées et/ou schémas sur un support visuel (tableau, projection, etc.) pour aider à la bonne compréhension et aider à suivre les différentes idées abordées au fil de la réunion.


### Secrétaire

Responsable des notes durant la réunion. Il est responsable de noter l'ensemble des remarques, idées et informations intéressantes survenant dans la réunion pour en garder une trace. Il aura comme devoir de renseigner ses notes dans le wiki de manière propre et lisible. Il renseignera à chaque membre de la réunion où trouver les notes.

### Porte parole

Représente le groupe et ses idées ....


### Chargé de communication


### Chargé des taches à faire


---

### Liste des rôles : 
- Coordinatrice : Marina Quadu
- Assistant Coordinateur : Thomas Deceuninck 
- Responsable Mail : Maxime Momin 
- Responsable Sécurité : Arnaud Meunier 
- Responsable Rapport : Alexandre Doneux 
- Responsable Internet : Firmin Moyen
    - Assistants : Mathieu Leclerq, Pauline Vanderhulst 
- Responsable Ressource Informatique : Louis Lombaert
    - Assistants : Quentin Roeland, Brice Ronald 
- Gestionnaire de temps : Keurvels Kevin 
- Responsable Collaboration : Sebastien botty 
- Responsable TimeSheet : Tommy Riquet
- Responsable état des lieux : Brice Ronald 
- Responsable Photo : Pauline Vanderhulst 
- Responsable Github : Tommy Riquet
    - Assistant : Delannoit Gregoire


### Liste des rôles de Réunion :
- Animateur : Change à chaque réunion (se référer à la page de la réunion voulue)
- Gestionnaire de temps : Keurvels Kevin 
- Scribe : Change à chaque réunion (se référer à la page de la réunion voulue)
- Secrétaire : Marina Quadu, Alexandre Doneux 
- Porte Parole : Alexandre Doneux, Marina Quadu 
- Chargé de Communication : Sebastien botty 
- Chargé liste à faire : Pauline Vanderhulst



## Règlement interne

Chacun s’engage à être présent quotidiennement de 8h30-17h30.

Un daily meeting est prévu tous les jours à 9h.

Un evening meeting est prévu tous les jours à 17h.

Le temps de midi se déroule de 12h45 à 14h.

Un serveur Discord est mis à la disposition des membres de l’équipe
pour permettre la communication.

Le gestionnaire de temps Clockify permet de définir le temps passé
sur chaque tâche de manière optimale.

Le gestionnaire de ressources Github permet de centraliser tout le
projet.


## Etapes à suivre:

1. [x] La virtualisation choisie est Proxmox
2. [x] Réfléchir aux différents services et serveurs à mettre en place
3. [x] Définir et décider la topologie du réseau comme si c’était un réseau classique
4. [x] Adapter la topologie à la situation (deux serveurs physiques)
5. [ ] Mettre en place un firewall en frontend et vérifier l’accès Internet
6. [ ] Mettre en place les accès distants
7. [ ] Mettre en place la connectivité interne de base (ex. AD-LDAP, DNS interne…)
8. [ ] Mettre en place les services demandés (ex. DNS externe, web, BD…)
9. [ ] Mettre en place la connectivité intersites
10. [ ] Mettre en place tout autre service additionnel 
11. [ ] Sécuriser l'infrastructure
12. [ ] Dessiner l'infrastructure finale

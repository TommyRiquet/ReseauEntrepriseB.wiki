Présentation du schéma de topologie réseau auprès de M. Schalkwijk.

---

# Notes brutes

```txt
Présentation schéma topologie physique, logique, table d'adressage : 
==========================================================

Topologie physique : 
-------------------
N'a pas été fini pour le moment.

Topologie logique : 
-------------------
Routeur n'est pas ISP si c'est nous qui le gérons. -> Ce serait bien de mettre un CISCO, c'est qu'on mets l'IP publique qu'on a reçue. A partir de là on a deux VLANs (France, Canada)

ProxMox :  interface WAN, interface management : plusieurs interfaces
-> deux interfaces restent ? -> Qu'en faire ?


Un seul Firewall -> subit communication inter-VLAN, vers internet et depuis internet => trop

Deuxième Firewall au moins : un devant DMZ, un devant la trusted zone et les users
Firewall devant zone Users uniquement : pas besoin on a pas d'infos là-bas.

Firewall de deux natures/types différents (quand on les mets en cascade).



Autant de VLANs que de sous-réseaux => plus de granularité ?


Switch L3 dans trusted zone et DMZ ? PK ?
-> Gérer access liste coté switch -> pas de sens, le firewall peut le faire, parfois plus précisément. Mettre un Switch L2.


OS de DNS : Bind


Apache VS NGNIX
Apache -> monotache
NGNIX -> nombre de process grandit quand le nombre de taches augmentent
=> Le choix se fera en fonction de si on veut virtualiser ou conteneuriser....


Virtualisation VS Conteneurisation ???
=> choisir

DB avec deuxième DMZ ou deuxième Firewall

Table d'adressage :
-------------------
// n'a pas été présenté

```



# Notes mises au propre


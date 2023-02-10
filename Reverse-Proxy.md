Nous avons tenté de créer un reverse proxy sous ngninx afin d'augmenter les performances de notre service web ainsi que sa sécurité. Malheureusement, par manque de temps et une arrivée tardive de l'infrastructure, nous n'avons pas eu le temps de finir. 

Nous voulions configurer un reverse proxy pour les raisons ci-dessous : 

- Masquer l'existence et leurs caractéristiques des serveurs web d'origine et donc réduire leur exposition. 
- Réaliser le chiffrement TLS et ainsi nous permettre de gagner du temps en ne réalisant qu'une seule configuration et de réduire la charge des serveurs web
- Faire du balancement de charge
- Mettre en place des mécanismes de sécurité comme un anti-Dos
- Faire de l'accélération web en faisant de la cache


## Règles 

### Interface Wan 

- Tout bloquer venant de l'extérieur 
- Rediriger le port 143 pour l'IMAP vers le port 993 pour l'IMAP over TLS/SSL
- Autoriser le trafic IMAP over TLS/SSL (port 993)
- Rediriger le port 80 pour l'HTTP vers le port 443 pour l'HTTPS
- Autoriser le trafic HTTPS (port 443)
- Autoriser le trafic DNS (port 53)

### Interface Lan 

- Tout autoriser (dans un monde idéal)
- Pas de règles particulières mais il ne faut pas faire confiance même dans le réseau interne. Ainsi les règles ressembleront à celles du Wan avec un peu plus de libertés

# TP6 : Sécurisation du service web public 

# 1. Refactorisation du docker-compose.yml

(voir repo)

# 2. Sécurisation serveur

Vérification d'usage (cfr TP3)

# 3. Sécurisation des données 

3.1. Isolation de la base de données 

```
services:
  nginx: 
    ...    
    networks:
      - dmz

  php:
    ...
    networks:
      - dmz
      - db_net

  mariadb:
    ...
    networks:
      - db_net

networks:
  dmz:
  db_net:
```




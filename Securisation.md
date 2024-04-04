
# TP6 : Sécurisation du service web public 

# 1. Refactorisation du docker-compose.yml

(voir repo)

# 2. Sécurisation serveur

Vérification d'usage (cfr TP3)

# 3. Sécurisation des données 

## 3.1. Isolation de la base de données 

Adapter le docker-compose:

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

## 3.2. Configuration d’un utilisateur non privilégié 

Ajouter un utilisateur non privilégié:

```
CREATE USER 'wt-user'@'php' IDENTIFIED BY 'wt-pwd';
GRANT SELECT ON `woodytoys`.* TO 'wt-user'@'php';
```

Pour que ça marche bien, permettre à mariadb de reconnaitre de quel container vient la demande php:

```
[mariadb]
disable-skip-name-resolve=1
```

## 3.3. Backup de la DB 

D'abord s'assuer que la DB est bien en dehors du container (en montant /var/lib/mysql sur un volume)

Ensuite, exporter la DB dans un fichier à un endroit sécurisé

```
$ docker exec tp6compose-mariadb-1 mariadb-dump --all-databases -uroot -p"$MARIADB_ROOT_PASSWORD"'  > ./dbbackup/all-databases.sql
```

# 4. Sécurisation des communications avec HTTPS 

## 4.1. HTTPS via un certificat auto-signé 

Pour tester:

(on voit que Chrome/Firefox reconnaisse que le certificat présenté par le nginx n'est que self-signed)

## 4.2. Obtention automatique d’un certificat Let’s Encrypt pour le site www

Avec le challenge HTTP-01


![Letsencrypt](
https://github.com/MonsieurLoki/TP_Admin/blob/c0325abd2b5747f7903539bc50be98f5c9f3de35/tp6/lets-encrypt-certificate.png
)


## 4.3. Obtention manuelle d’un certificat pour le domaine 

Avec le challenge DNS-01

```
; Name servers
@       IN      NS      ns.l2-4.ephec-ti.be.
; A Records
@       IN      A       54.37.13.151
www     IN      A       54.37.13.151
_acme-challenge.l2-4.ephec-ti.be. TXT "xH5zRNiJtAqwm4D7zgKsDC2RRR8pviAWd-w6Tg51nIA"
gaspard.www  IN      A       54.37.13.151

www2    IN      CNAME   www.l2-4.ephec-ti.be.
www3    IN      CNAME   www.l2-4.ephec-ti.be.
ns      IN      A       54.37.13.151
```

![Letsencrypt](
https://github.com/MonsieurLoki/TP_Admin/blob/c0325abd2b5747f7903539bc50be98f5c9f3de35/tp6/lets-encrypt-wildcard-certificate2.png
)



![letsencrypt](
  https://github.com/MonsieurLoki/TP_Admin/blob/c0325abd2b5747f7903539bc50be98f5c9f3de35/tp6/lets-encrypt-wildcard-certificate.png
)















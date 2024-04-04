
# configuration nginx


# TP5 : Configuration du service web public 

## 1. Configuration de base d’un serveur web 

Configuration de base.

```
events {
}
http {
	server {
	    listen          80;
	    server_name     www.l2-4.ephec-ti.be;
	    index           index.html;
	    root            /var/www/html/www/;
	}
}
```

Pour tester:

```html
$ curl www.l2-4.ephec-ti.be
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mon Site Web</title>
</head>
<body>
    <h1>Bienvenue sur mon site web !</h1>
    <p>Numéro de groupe : groupe 4</p>
</body>
</html>
```


## 1.2. Virtual Hosting 

Création d'un 2e virtual host www2.

Pour tester:

```html
$ curl www2.l2-4.ephec-ti.be
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mon Site Web</title>
</head>
<body>
    <h1>Bienvenue sur mon site web !</h1>
    <p>Numéro de groupe : groupe 4</p>
    <p>hote : www2</p>
</body>
</html>
```

## 1.3. Logging 

Adaptation du header dans notre nginx.conf (voir repo)


```
log_format log_per_virtualhost '[$host] $remote_addr [$time_local]  $status '
			'"$request" $body_bytes_sent';
```

Pour tester:

```
$ docker logs nginx 
...
2024/04/04 09:56:02 [error] 28#28: *2265 "/etc/nginx/html/index.html" is not found (2: No such file or directory), client: 167.94.138.50, server: _, request: "GET / HTTP/1.1", host: "54.37.13.151"
[www.l2-4.ephec-ti.be] 192.168.80.1 [04/Apr/2024:09:57:19 +0000] 200 "GET / HTTP/1.1" 288
192.168.80.1 - - [04/Apr/2024:09:58:15 +0000] "GET / HTTP/1.1" 301 169 "-" "curl/7.64.0"
[www.l2-4.ephec-ti.be] 192.168.80.1 [04/Apr/2024:09:59:20 +0000] 200 "GET / HTTP/1.1" 288
[www.l2-4.ephec-ti.be] 192.168.80.1 [04/Apr/2024:09:59:24 +0000] 200 "GET / HTTP/1.1" 288
[www2.l2-4.ephec-ti.be] 192.168.80.1 [04/Apr/2024:10:02:29 +0000] 200 "GET / HTTP/1.1" 311
```


# 2. Site web dynamique

## 2.1. Installation de la DB 

Sur base du container standard mariadb.

Pour tester:

```
$ docker exec -ti mariadb bash
root@c7338dbb8264:/# mariadb -u root -p
Enter password: 
[...]
MariaDB [(none)]> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
| woodytoys          |
+--------------------+
5 rows in set (0.009 sec)

MariaDB [(none)]> use woodytoys;
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
MariaDB [woodytoys]> select * from products;
+----+-------------------------------+---------------+
| id | product_name                  | product_price |
+----+-------------------------------+---------------+
|  1 | Set de 100 cubes multicolores |         50.00 |
|  2 | Yoyo                          |         10.00 |
|  3 | Circuit de billes             |         75.00 |
|  4 | Arc à flèches                 |         20.00 |
|  5 | Maison de poupées             |        150.00 |
+----+-------------------------------+---------------+
5 rows in set (0.004 sec)
```

## 2.2. Premier script PHP 

Creation d'un container séparé pour gérer php, sur base du container standard 

```
FROM php:8.3-fpm 
RUN docker-php-ext-install mysqli
```

Adaptation de nginx.conf:

```
server {
	listen 80;
	server_name www.l2-4.ephec-ti.be;
	index index.html;
	root /var/www/html/www/;
	location ~* \.php$ {
		fastcgi_pass [IP du container PHP]:9000;
		include fastcgi_params;
		fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
	}
}
```

## 2.3. Connexion entre l’application web et la base de données 

Adaptation de products.php (voir repo)

Pour tester:

```
lynx www.l2-4.ephec-ti.be/products.php

                                                                                                                                       Catalogue WoodyToys
                                                                   Catalogue WoodyToys

   Numéro de produit          Descriptif            Prix
   1                 Set de 100 cubes multicolores 50.00
   2                 Yoyo                          10.00
   3                 Circuit de billes             75.00
   4                 Arc à flèches                 20.00
   5                 Maison de poupées             150.00



Commands: Use arrow keys to move, '?' for help, 'q' to quit, '<-' to go back.
  Arrow keys: Up and Down to move.  Right to follow a link; Left to go back.
 H)elp O)ptions P)rint G)o M)ain screen Q)uit /=search [delete]=history list 
```

## 2.4. Docker Compose 

Organisation des 3 containers (nginx, php, mariadb) dans un docker-compose.yml (voir repo)

Pour tester: il faut que tous les tests précédents marchent encore ;-)






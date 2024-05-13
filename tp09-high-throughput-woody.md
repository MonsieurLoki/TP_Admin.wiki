
# TP9 : High Throughput Woody 

# 1. Docker Stack


# 1.1 Adaptation  du docker-compose pour le stack

- ajout d'une directive `image` pour indique où les différents(es) services/containers/répliques devront aller chercher leur image
- vérification qu'il n'y a pas de directives `volume` qui devraient être convertie en `COPY` dans le Dockerfile
- adaptation du fichier build_push.sh pour rebuilder les images nécessaires et les pousser vers Docker Hub


([voir repo](https://github.com/MonsieurLoki/TP_Admin/tree/master/l2-3/tp9.1/services))



# 1.1 Woodytoys sur Swarm

Ce qu'on essaie d'implémenter, c'est ce service, composé de
- une base de donnée mysql
- une application Flask gérant les points d'accès et les connexions avec la db
- un web serveur nginx pour servir les pages statiques
- un reverse-proxy nginx pour répartir les requêtes http entre le web serveur et l'application Flask


![notre service](
https://epheclln.github.io/admin-II/img/woody_base.png
)

(@ephec)

Vérification que notre stack tourne bien:
```
docker stack ls
NAME      SERVICES
mystack   4
```

On vérifie que nos 4 VPS sont bien dans notre swarm:

```
docker node ls
ID                            HOSTNAME       STATUS    AVAILABILITY   MANAGER STATUS   ENGINE VERSION
jyhtb96aigcsqe6tbbkg59jff     vps-79ed7e90   Ready     Active         Reachable        25.0.3
lpss7lvwygbyy8xe50147eufx     vps-15225ca6   Ready     Active         Reachable        26.0.0
0tbkn6v16x33v3vwzoqte7y43 *   vps-Gaspard    Ready     Active         Leader           26.1.0
ncdknx9rlbtzz5dqrvh5dgspu     vps-d4894e76   Ready     Active         Reachable        25.0.3
```



Parfois il arrive qu'un des noeuds est surchargé, auquel cas on peut le retirer momentanément des workers actifs :

```
docker node update --availability drain vps-15225ca6
```

On voit que le noeud en question est maintenant en mode _drain_ ce qui veut dire qu'il laisse sa charge de travail aux autres:

```
docker node ls
ID                            HOSTNAME       STATUS    AVAILABILITY   MANAGER STATUS   ENGINE VERSION
jyhtb96aigcsqe6tbbkg59jff     vps-79ed7e90   Ready     Active         Reachable        25.0.3
lpss7lvwygbyy8xe50147eufx     vps-15225ca6   Ready     Drain          Reachable        26.0.0
0tbkn6v16x33v3vwzoqte7y43 *   vps-Gaspard    Ready     Active         Leader           26.1.0
ncdknx9rlbtzz5dqrvh5dgspu     vps-d4894e76   Ready     Active         Reachable        25.0.3
```

On le réactive de cette façon:

```
docker node update --availability active vps-15225ca6
```


# 2. Mise en place d’une cache 

Certaines informations dans notre système sont plus stables que d'autres qui sont plus volatiles.

Par exemple notre api /api/misc/heavy offre un service coûteux en ressources mais dont la validité est de plusieurs dizaines de secondes.  Pas de besoin absolut d'exécution en temps réel donc.

On choisit donc d'implémenter une cache pour ces informations plus stables, et pour cela on va utilise redis.

Redis est une base de donnés qui fonctionne principalement en mémoire, d'où ses performances très élevées.  On choisit de _caché_ le résultat du service /api/misc/heavy pendant un certain temps (30 secs par exemple).  Si le résultat n'a pas encore été calculé, on appelle la fonction gourmande en ressource pour le calculer et on stocke ce résultat dans redis avant de renvoyer le résultat au service qui a fait la demande initial.  Par contre, si le résultat se trouve dans redis (et si sa durée de validé n'a pas été dépassée), alors /api/misc/heavy renvoie le résultat immédiatement.

On ajoute donc un service redis dans notre docker-compose, basé sur l'image standard redis.

Si on installe redis-cli (`sudo apt install redis-tools`) on peut monitorer en temps réel les accès par notre service à la base redis, puisque le container redis expose par defaut sa db sur le port 6379


```
$ redis-cli
127.0.0.1:6379> monitor
OK
1715506148.361571 [0 10.0.1.40:37984] "GET" "truc"
1715506153.363972 [0 10.0.1.40:37984] "SET" "truc" "Woody -truc- Woody" "EX" "30"
```

Dans notre code, dans le service api, on initialise une connexion vers le service redis qui tourne dans le dernier service/container qu'on a ajouté à notre stack:

```
redis_db = redis.Redis(host='redis', port=6379, db=0)
```

Ensuite, dans la fonction gérant l'api d'une information valide pendant un certain temps, on vérifie si c'est donnée est déjà en cache, et sinon, on la recalcule:

```
    r = redis_db.get(name)
    if r == None:
        r = woody.make_some_heavy_computation(name)
        redis_db.set(name, r, 30)
```

## Impact sur la performance 

Les performances d'un service comme "Heavy Computation" sont fortement améliorées puisque pendant toute la durée de validité de la cache, le résultat de la requête est retourné immédiatement.

![image](https://github.com/MonsieurLoki/TP_Admin/assets/128710477/27fa9b2d-5300-484b-8245-ec874f02ac00)

On a ici une latence de 5,11s à la première requête et à la seconde 53ms parce que l'information était déjà stoker dans la cache.

On peut implémenter le même principe pour le service "Get Last Product".

# 3. CDN

Pour améliorer la récupération par le navigateur des utilisateurs de certains éléments statiques (images, videos, librairies, etc), la solution CDN (Content Distribution Network) offre du caching de ses éléments, sur de nombreux serveurs répartis géographiquement :

![notre service avec un CDN](
 https://epheclln.github.io/admin-II/img/woody_cdn.png
)

(@ephec)

Gcore offre un service gratuit de CDN.

Nous nous enregistrons sur ce site, ce qui nous permet d'obtenir une url qui est le point d'accès de cette cache.  Les ressources qui seront demandées sur cette url seront servie immédiatement, parce que cachée, et si elles ne sont pas encore disponibles en cache, elles sont récupérées sur notre site et distribuées dans les différents serveurs de ce CDN:

Nous définissons dont dans notre zone DNS une nouvelle entrée, cdn.woody, sachant que notre service woody aura une url de type woody.l2-4.ephec-ti.be :

```
woody     IN      A       54.37.13.151
cdn.woody IN CNAME cl-glfxxxxc7c.gcdn.co.
```

A partir de maintenant, une ressource, commme une image par exemple, qui aura comme url `http://cdn.woody.l2-4.ephec-ti.be/mon-image.jpg` sera immédiatement service par la cache géante que représente le CDN, grâce au CNAME établissant la correspondance entre notre sous-domaine cdn.woody.l2-4.ephec-ti.be et la cache de gcore, et au pire cette ressrouce sera rafraîchie de temps en temps à partir de `http://woody.l2-4.ephec-ti.be/mon-image.jpg`

Nous mettons donc à jour nos ressources statiques, comme par exemple la volumineuse image de notre home page :

```
<img style="position: absolute ; top:0 ; left: 0; z-index: -100;" src="http://cdn.woody.l2-4.ephec-ti.be/5mo.jpg" alt="image"/>
```

voici ce que ça donne dans le dev tools:

![image](https://github.com/MonsieurLoki/TP_Admin/assets/128710477/1339bca3-358c-4429-930f-26c90e711d01)


## Impact sur la performance 

L'impact sur la performance est impressionnant sur notre site, puisque la limitation artificielle de 300k sur la bande passante du reverse proxy imposait un chargement de cette image de fond d'environ 15 secondes, alors que maintenant, après le chargement initial dans le CDN, le page est disponible pratiquement immédiatement pour le navigateur la demandant.


# 4. Database

La database est un bottleneck, car on ne peut pas en créer des replicas sous peine d'avoir des incohérences dès qu'on va ajouter des données, puisqu'on ne pourrait pas savoir à l'avance dans quelle db la requête va arriver.

Ca ne pose cependant pas de problème pour tout ce qui est lecture, à partir du moment toutes les données lues restent cohérentes, et où il y a une certaine flexibilité permettant que les données lues ne soient pas absolument à jour à la microseconde près.

On peut donc imaginer un système où un service avec une seule replique permet de mettre la base de donnée à jour, en parallèle avec de nombreuses répliques servant une copie de la base de données maitre.

Il reste alors à trouver le moyen de synchroniser les bases en lecture seule avec la base maitre, avec des techniques aussi simples que celle vue au TP10 (messages asynchrones) ou plus sophistiquées.

![notre service avec un CDN](
https://epheclln.github.io/admin-II/img/woody_cqrs.png
)

(@ephec)

## Impact sur la performance 

Vu que cette partie n'a pas été implémentée, on n'a pas pu mesurer objectivement les impacts sur la performance.

On peut cependant aisément imaginer l'importance de cet impact, puisque le temps de lecture de la base de donnée, en cas d'un très grand nombre de clients, devrait être proportionnellement inverse au nombre de repliques de base de données read-only.


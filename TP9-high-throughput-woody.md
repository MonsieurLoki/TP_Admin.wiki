
# TP9 : High Throughput Woody 

# 1. Docker Stack


# 1.1 Adaptation  du docker-compose pour le stack

- ajout d'une directive `image` pour indique où les différentes services/containers/répliques devront aller chercher leur image
- vérification qu'il n'y a pas de directives `volume` qui devraient être convertie en `COPY` dans le Dockerfile
- adaptation du fichier build_push.sh pour rebuilder les images nécessaires et les pousser vers Docker Hub


(voir repo)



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

Certaines informations dans notre système sont stables que d'autres qui sont plus volatiles.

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



# 3. CDN



# 4. Database






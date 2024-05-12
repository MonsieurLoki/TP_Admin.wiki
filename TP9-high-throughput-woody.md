
# TP9 : High Throughput Woody 

# 1. Docker Stack


# 1.1 Adaptation  du docker-compose pour le stack

- ajout d'une directive `image` pour indique où les différentes services/containers/répliques devront aller chercher leur image
- vérification qu'il n'y a pas de directives `volume` qui devraient être convertie en `COPY` dans le Dockerfile
- adaptation du fichier build_push.sh pour rebuilder les images nécessaires et les pousser vers Docker Hub



(voir repo)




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




# 1.1 Woodytoys sur Swarm


# 2. Mise en place d’une cache 


# 3. CDN



# 4. Database




![Letsencrypt](
https://github.com/MonsieurLoki/TP_Admin/blob/c0325abd2b5747f7903539bc50be98f5c9f3de35/tp6/lets-encrypt-certificate.png
)


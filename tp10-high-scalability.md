# TP10 : High Scalability on Woodytoys 

# 1. Microservices

Une façon d'augmenter la performance et la scalabilité de notre système est de séparé notre services en "micro-services", gérables de façon plus fine.

Dans notre cas, nous choisissons de séparer les api statiques (les /api/misc) des autres, en particulier celles gérant les accès base de données.

On aura donc une application Flask pour les /api/misc, et une autre pour les autres /api.  C'est notre reverse-proxy qui s'occupera de l'aiguillage : 

```
  location /api/misc {
    proxy_pass http://api_misc:5000;
  }

  location /api {
    proxy_pass http://api:5000;
  }

  location / {
    proxy_pass http://front:80;
```

Pour commencer simplement, il suffira donc de 
- copier le folder  complet api vers api_misc
- adapter la configuration du reverse-proxy
- ajouter ce nouveau service dans le docker compose
- ajouter le nouveau service au script build_push.sh


# 2. Communication asynchrone

Pour découpler encore plus les microservices et les rendre plus résilients à des perturbations du système, on peut établir des zones tampons entre eux, des queues de messages, qui entre autres absorberont les pics d'activités mais aussi s'assureront qu'aucune requête de se perd, au prix d'une petite perte synchronisation parfaite entre les différents services.

![rabbitmq](
https://epheclln.github.io/admin-II/img/woody_rabbit.png
)
(@ephec)


Notre service complet se présente donc sous cette forme maintenant:

```
docker stack ps mystack -f "desired-state=running"
ID             NAME                  IMAGE                            NODE           DESIRED STATE   CURRENT STATE               ERROR     PORTS
nvmxnehe2emy   mystack_api.1         drapsag/woody_api:latest         vps-Gaspard    Running         Running 23 minutes ago                
umzt0hb0783u   mystack_api.2         drapsag/woody_api:latest         vps-79ed7e90   Running         Running 4 minutes ago                 
u3nvo3jpr72w   mystack_api.3         drapsag/woody_api:latest         vps-15225ca6   Running         Running 4 minutes ago                 
o9rz2xscczfk   mystack_api.4         drapsag/woody_api:latest         vps-d4894e76   Running         Running 4 minutes ago                 
sbxopjhllksk   mystack_api_misc.1    drapsag/woody_api_misc:latest    vps-Gaspard    Running         Running 23 minutes ago                
nhwhfvx234dg   mystack_api_misc.2    drapsag/woody_api_misc:latest    vps-15225ca6   Running         Running 48 seconds ago                
lgwkjsvlgi4e   mystack_api_misc.3    drapsag/woody_api_misc:latest    vps-79ed7e90   Running         Running 48 seconds ago                
8677985wzoit   mystack_api_misc.4    drapsag/woody_api_misc:latest    vps-d4894e76   Running         Running 48 seconds ago                
q4n1zrh5061l   mystack_api_order.1   drapsag/woody_api_order:latest   vps-Gaspard    Running         Running 22 minutes ago                
nzfc9i6imt7j   mystack_api_order.3   drapsag/woody_api_order:latest   vps-15225ca6   Running         Running 8 seconds ago                 
uwx2lwaurak2   mystack_api_order.4   drapsag/woody_api_order:latest   vps-79ed7e90   Running         Running 8 seconds ago                 
isrs86jt37hs   mystack_db.1          drapsag/woody_db:latest          vps-Gaspard    Running         Running about an hour ago             
w09ck83d0s22   mystack_front.1       drapsag/woody_front:latest       vps-Gaspard    Running         Running 7 minutes ago                 
fr81mtyse1li   mystack_front.2       drapsag/woody_front:latest       vps-79ed7e90   Running         Running 3 minutes ago                 
36vir3iw19bz   mystack_front.3       drapsag/woody_front:latest       vps-15225ca6   Running         Running 3 minutes ago                 
23n2kxg0c75p   mystack_front.4       drapsag/woody_front:latest       vps-d4894e76   Running         Running 3 minutes ago                 
s0i1ou42qygj   mystack_rabbitmq.1    rabbitmq:latest                  vps-Gaspard    Running         Running 22 minutes ago                
dygg1kx0wmlj   mystack_redis.1       redis:latest                     vps-Gaspard    Running         Running about an hour ago             
l9bqq1zslwsw   mystack_reverse.1     drapsag/woody_reverse:latest     vps-Gaspard    Running         Running 23 minutes ago                
citikx158onf   mystack_reverse.2     drapsag/woody_reverse:latest     vps-79ed7e90   Running         Running 3 minutes ago                 
8q9ati3bjvnm   mystack_reverse.3     drapsag/woody_reverse:latest     vps-79ed7e90   Running         Running 3 minutes ago                 
mb2ux3b15fxw   mystack_reverse.4     drapsag/woody_reverse:latest     vps-15225ca6   Running         Running 3 minutes ago  
```



# 3. API Gateway


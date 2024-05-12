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




# 3. API Gateway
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

## Impact sur la scalabilité

L'impact de la séparation en microservice sur la scalabilité est important et s'explique par le fait qu'on peut scaler les micro-services autant que l'on veut en fonction de leurs besoins respectifs, ce qui n'est pas le cas quand tous les microservices sont implémentés dans un service de granularité moins élevée, auquel cas on est obligé de les scaler tous ensemble du même facteur.


# 2. Communication asynchrone

Pour découpler encore plus les microservices et les rendre plus résilients à des perturbations du système, on peut établir des zones tampons entre eux, des queues de messages, qui entre autres absorberont les pics d'activités mais aussi s'assureront qu'aucune requête de se perd, au prix d'une petite perte synchronisation parfaite entre les différents services.

![rabbitmq](
https://epheclln.github.io/admin-II/img/woody_rabbit.png
)
(@ephec)

Nous ajoutons donc un nouveau service, basé sur un container offrant le service de messages asynchrones RabbitMQ.

Une de nos fonctionalités se prête particulièrement à l'utilisation de messages asynchrones, à savoir le passage d'une commande.  Le client veut la garantie rapidement que sa commande est bien enregistrée, mais le traitement lui-même prend un certain temps, pendant lequel on ne veut pas faire attendre le client.

On implémente donc une queue de message contenant les commandes, et celles-ci sont traîtées dès que possible par des containers spécialisés dans le traitement des commandes (api_order), dont le nombre peut facilement être adapté aux besoins du moment.

Le service /api/order qui auparavant appelait directement le service de traitement de la commande envoie maintenant un message via RabbitMQ dans un queue d'où elle sera consommée par le premier conteneur disponible de type api_order :

Dans /api/order on se connecte au service RabbitMQ et en particulier à la queue dédiée aux commandes :

```
    connection = pika.BlockingConnection(pika.ConnectionParameters(host='rabbitmq'))
    channel = connection.channel()

    channel.queue_declare(queue='woody_order_queue')
```

Ensuite on envoie un message spécifique sur cette queue dès qu'on reçoit une commande :

```
    channel.basic_publish(
        exchange='',
        routing_key='woody_order_queue',
        body=f'{product}|{order_id}'
        )
```

Dès qu'un container de type api_order est disponible, il consommme le message et lance le traitement de la commmande correspondante :
```
    channel.queue_declare(queue='woody_order_queue')


    def callback(ch, method, properties, body):
            decoded_string = body.decode('utf-8')
            values = decoded_string.split("|")
            product = values[0]
            order_id = values[1]
            print(f'product:{product} and order:{order_id}')
            process_order(order_id, product)

    channel.basic_consume(queue='woody_order_queue', on_message_callback=callback, auto_ack=True)

    channel.start_consuming()
```

## Impact sur la scalabilité

L'impact sur la scalabilité d'utiliser des messages asynchrones est importantes car on découple encore plus qu'avec le passage des macro- aux micro-services les services entre eux.  De plus, les queues de messages assurent une fonction de "buffering" qui devrait autrement être implémentée par chacun des micro-services individuellement.


De plus, le gain est terme de vitesse telle que perçue par l'utilisateur est importante, tout en garantissant que la commande sera bien traitée.


# 3. API Gateway

Pour limiter les abus d'utilisation de nos services, nous ajoutons quelques configurations au niveau du reverse proxy:
- limitation du nombre de requêtes par secondes par client (avec des exceptions possibles par zone)
- limitation du type de requête http possible par zone


On crée une zone en mémoire pour stocker les informations sur les connections et on définit les règles de base en matière de nombre de requêtes par seconde:

```
http {
    # woody tp10:
    # on définit une zone mémoire partagée pour stocker le nombre de requête par seconde 
    # pour chaque client (ip)
    # on limit de base à 10 requêtes par sec
    limit_req_zone $binary_remote_addr zone=my_zone:10m rate=10r/s;    
    ...
}

```
Et on specifie les limites particulières à certaines zones:

```
  location /api/misc {

    limit_except GET {
        deny all; 
    }
    
    # dans cette zone-ci on permet des pics de requêtes un peu plus élevé que pour le reste des zones
    limit_req zone=my_zone burst=20;

    proxy_pass http://api_misc:5000;
  }

```

## Impact sur la scalabilité

L'impact sur la scalabilité est moins évident dans le cas de la technique implémentée ici, car il s'agit moins d'augmenter celle-ci que de protéger les services contre une utilisation abusive.  On peut cependant argumenter que si on voulait obtenir le même niveau de protection et de résilience sans utiliser cette technique de "throttling", on devrait considérablement augmenter le nombre de repliques capables de répondre à toutes les  requêtes potentiellement reçues, ce qui aurait un rôle négatif sur la scalabilité effective du système.

# 4. Le service final


Notre service complet se présente donc sous cette forme maintenant, au niveau des services de notre stack et des nodes qui composent notre swarm:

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


Le prototype du service final ressemble à ceci pour l'utilisateur :

![Woody service final](
https://github.com/MonsieurLoki/TP_Admin/blob/58068705da08542858ca80efaeaa67ccc1babb0c/l2-3/tp9.1/woody-final.png
)

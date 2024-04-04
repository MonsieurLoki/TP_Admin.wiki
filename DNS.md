
# DNS

## Déployer un service DNS

## Mise en d'un service bind9 standard
````
docker run \
		-d \
        --name=dns \
        -p 53:53/udp \
        -p 53:53/tcp \
        internetsystemsconsortium/bind9:9.18
````
Pour tester:
````
dig @localhost www.google.com
````



## Mise en d'un service autoritaire

- configurer named.conf (voir repo)
- configurer fichier de zone (voir repo)

Pour tester :

````
dig @localhost www.l2-4.ephec-ti.be +short
54.37.13.151
````

## Délégation de la zone

RR envoyé à l'école :

````
l2-4    IN    NS    ns.lx2-4.ephec-ti.be. 
ns.lx-y IN    A     54.37.13.151
````

Pour tester:


````
$ dig www.l2-4.ephec-ti.be +short
54.37.13.151
````

## Validation serveur autoritaire

https://www.zonemaster.net/en/run-test


![Zone master test](https://github.com/toto240325/data/blob/86c8ebc4e7845dd615aaee2e4a2025efc689a097/images/smart_fan.jpg)Welcome to the data wiki!


![Zone master test](https://github.com/MonsieurLoki/TP_Admin/blob/7f972796a1e3747a1e2a6b47c9f77e51cd60ae46/tp4/test-zone-master.png) test


tp4/test-zone-master.png


# DNSSEC


- ajouter dans fichier de zone :
```
  inline-signing yes;
  dnssec-policy default;
```

- trouver les clés générées ici (dans container) : /var/cache/bind
- générer le record DS pour notre zone 

```
dnssec-dsfromkey Kl2-4.ephec-ti.be.+013+03350.key
l2-4.ephec-ti.be. IN DS 3350 13 2 3D0FA0D7D44CE18AE76BF3BCE08BEFD11E8C17A0024A4DEA3F0ECA99246AEA7B
```


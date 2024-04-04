
# DNS

# 1. Déployer un service DNS

## 1.1Mise en place d'un service bind9 standard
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

## 1.2 Mise en place d'un service autoritaire

- configurer named.conf (voir repo)
- configurer fichier de zone (voir repo)

Pour tester :

````
dig @localhost www.l2-4.ephec-ti.be +short
54.37.13.151
````

## 1.3 Délégation de la zone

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

## 1.4 Validation serveur autoritaire

https://www.zonemaster.net/en/run-test

Résultat:

![Zone master test](https://github.com/MonsieurLoki/TP_Admin/blob/7f972796a1e3747a1e2a6b47c9f77e51cd60ae46/tp4/test-zone-master.png) 



# 2. DNSSEC

## 2.1. Génération des clés et signature de la zone 

- ajouter dans fichier de zone :
```
  inline-signing yes;
  dnssec-policy default;
```

## 2.2. Validation de la clé publique via la zone parente 

- trouver les clés générées ici (dans container) : /var/cache/bind
- générer le record DS pour notre zone 

```
dnssec-dsfromkey Kl2-4.ephec-ti.be.+013+03350.key
l2-4.ephec-ti.be. IN DS 3350 13 2 3D0FA0D7D44CE18AE76BF3BCE08BEFD11E8C17A0024A4DEA3F0ECA99246AEA7B
```

## 2.3. Tester la sécurisation d’une zone DNS 

Avec cet outil:

https://dnssec-analyzer.verisignlabs.com/

Résultat:
![Zone master test](https://github.com/MonsieurLoki/TP_Admin/blob/071c430c7a131505552a3afc8385a775974f23a8/tp4/test-dnssec-avec-verisign.png)



## 2.4. Configurer un résolveur pour valider le DNSSEC 

Dans ses versions les plus récentes, Bind9 active la validation DNSSEC par défaut. 


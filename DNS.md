
# configuration DNS

- configurer named.conf
- configurer fichier de zone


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


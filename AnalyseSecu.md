# Contre-Mesures pour Chaque Menace/Vulnérabilité

## VPS

### Hacking

  - Mettre en place une authentification forte pour l'accès SSH.
  - Surveiller les journaux d'accès et la mise en place d'alertes pour détecter les tentatives d'accès qui ne sont pas autorisées.

### DDoS

  - Utiliser des services de protection DDoS ou des pare-feu anti-DDoS.
  - Répartir la charge sur plusieurs serveurs pour réduire l'impact des attaques DDoS.

### Virus

  - Installaler un logiciel antivirus sur le serveur et faire des mises à jour régulière de l'antivirus.
  - Mettre en place des restrictions strictes sur les types de fichiers autorisés à être téléchargés ou exécutés.

### Bonne pratique
  - Il est important de faire une mise à jour régulière de l'os, on réduit les chances d'exploitation des failles connues.
  - On peut changer le port d'écoute ssh, on diminue les attaques automatisées qui ciblent souvenet les ports par défaut.
  - Utiliser un utilisateur avec des droits restreints pour réduire l'impact des compromissions potentielles.
  - Configurer un firewall pour réduire la surface d'attaque et protéger contre les intrusions.
  - Installer et configurer Fail2ban pour dissuader les attaques par force brute en bloquant automatiquement les adresses IP suspectes.

## DNS
  
### Spoofing
  - Générer des clés et la signature de la zone DNSSEC pour garantir l'authenticité des réponses DNS en signant numériquement les enregistrements de zone.
  - Configurer un résolveur pour valider le DNSSEC ce qui nous assure que les réponses DNS sont fiables et pas altérées.

### Cache poisoning
  - Mettre en place des mécanismes de validation des réponses DNS pour détecter les données malveillantes dans le cache.
  - Limiter l'autorité des réponses DNS mises en cache pour éviter les attaques malveillantes.

### Tunneling DNS
  - Utiliser des outils de surveillance du trafic DNS pour détecter les tentatives de tunneling DNS.

### Man-in-the-Middle
  - Valider la clé publique via la zone parente enforce la chaîne de confiance DNS et évite les attaques de type Man-in-the-Middle.

## Serveur Web

### Injection SQL
  - Mettre en place des pare-feu d'application web pour filtrer les requêtes malveillantes.

### Cross-site Scripting (XSS)
  - Implémenter une validation stricte des entrées utilisateur pour bloquer les scripts malveillants.
  - Utiliser des bibliothèques sécurisés qui offrent des protections contre le XSS.

### Contrôle d'accès
  - Il faut appliquer le principe du moindre privilège en attribuant des autorisations strictement nécessaires à chaque utilisateur.
  - Mettre en place une authentification à plusieurs facteurs pour renforcer la sécurité des comptes.

### Bonne pratique
  - Isoler la base de données pour limiter les attaques potentielles sur d'autres services.
  - HTTPS via un certificat auto-signé ou Let's Encrypt pour protéger la confidentialité des données qui transitent entre le serveur et les utilisateurs ce qui assure leur intégrité et leur confidentialité.
  
## Serveur Mail

### Spoofing

  - Implémenter DMARC pour valider l'authenticité des emails.
  - Utiliser SPF pour spécifier les serveurs autorisés à envoyer des emails pour notre domaine.
  - Configurer DKIM pour signer numériquement les emails sortants.

### DoS

  - Utiliser des solutions de filtrage de trafic pour bloquer les requêtes malveillantes.
  - Configurer des seuils de limitation de connexion pour détecter et bloquer les connexions qui sont excessives.

### Spam

  - Activer SpamAssassin pour filtrer les spams réduit l'exposition des utilisateurs à des emails malveillants et nuisibles.

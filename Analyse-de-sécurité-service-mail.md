## Identification des biens à protéger 

- Les informations personnelles identifiables (PII) : Il s'agit de toute information permettant d'identifier une personne physique, telle que le nom, l'adresse, le numéro de téléphone, l'adresse e-mail, le numéro de sécurité sociale, etc. Les PII doivent être protégées contre les violations de la confidentialité.

- Les informations financières : Il s'agit de toutes les informations relatives aux transactions financières, telles que les numéros de carte de crédit, les numéros de compte bancaire, les informations fiscales, les déclarations de revenus, etc. Les informations financières doivent être protégées contre les fraudes et les violations de la sécurité.

## Identification des menaces

- Menaces sur la confidentialité:
- Menaces sur l'intégrité:
- Menaces sur la disponibilité:
- Le Spam:

## Classification des menaces en fonction du risque

### Menaces sur la confidentialité :

- L'hameçonnage (phishing) : élevé
- L'interception de message : élevé
- L'usurpation d'identité : élevé
- L'accès non autorisé au compte : élevé
- La divulgation d'informations sensibles : élevé

### Menaces sur l'intégrité :

- Les virus et les logiciels malveillants : élevé
- La falsification de l'expéditeur : modéré
- La falsification du contenu : modéré
- Menaces sur la disponibilité :

### Menaces sur la disponibilité :

- Le spam : modéré
- Les attaques par déni de service (DDoS) : élevé
- Les pannes de serveur : modéré

## Identification des contre-mesures

Les contre-mesures d'un service de messagerie électronique peuvent inclure les éléments suivants:

Authentification: les services de messagerie électronique peuvent utiliser des protocoles tels que SPF, DKIM et DMARC pour vérifier l'authenticité des courriels et empêcher les courriels frauduleux ou usurpés de parvenir à leur destination.

- Cryptage: les services de messagerie électronique peuvent utiliser le cryptage des données pour protéger les courriels en transit contre l'interception et la lecture non autorisée.

- Filtrage de spam: les services de messagerie électronique peuvent utiliser des filtres de spam pour bloquer les courriels indésirables ou malveillants avant qu'ils n'atteignent leur destination.

- Gestion des listes noires: les services de messagerie électronique peuvent maintenir des listes noires de domaines ou d'adresses IP connues pour envoyer du spam ou du courrier indésirable, et bloquer les courriels provenant de ces sources.

- Limite de la taille de la boîte de réception: les services de messagerie électronique peuvent limiter la taille de la boîte de réception de l'utilisateur pour éviter que les utilisateurs ne stockent de grandes quantités de courriels malveillants.

- Mise à jour régulière des logiciels: les services de messagerie électronique doivent être régulièrement mis à jour pour protéger contre les vulnérabilités de sécurité connues.

- Surveillance du trafic: les services de messagerie électronique peuvent surveiller le trafic pour détecter les activités suspectes ou malveillantes et prendre des mesures pour les arrêter.

## La mise en place des contre-mesures

- La mise en place des contre-mesures pour le service mail peueut varier en fonction de la taille et de la complexité du système existant. Cependant, voici les étapes générales qui peuvent être suivies pour mettre en place ces contre-mesures :

- Évaluation des besoins : Il est important de déterminer les besoins spécifiques du service de messagerie électronique, y compris les exigences de sécurité et de conformité. Cela peut impliquer une analyse des risques pour identifier les menaces potentielles et les vulnérabilités.

- Planification : En fonction des besoins identifiés, un plan peut être établi pour mettre en place les contre-mesures appropriées. Cela peut impliquer l'élaboration d'une feuille de route pour la mise en place des mesures de sécurité, y compris les délais et les coûts.

- Mise en place de l'authentification : Les enregistrements DNS SPF, DKIM et DMARC peuvent être configurés pour l'authentification. Les propriétaires de domaine peuvent également configurer des enregistrements CNAME pour fournir des informations de vérification supplémentaires.

- Mise en place du cryptage : Le cryptage peut être mis en place en utilisant des protocoles tels que TLS pour chiffrer les communications entre les serveurs de messagerie électronique. Les utilisateurs peuvent également être informés de la nécessité d'utiliser des logiciels de chiffrement de bout en bout pour protéger leurs courriels.

- Mise en place du filtrage de spam : Les logiciels de filtrage de courrier indésirable peuvent être installés et configurés pour bloquer les courriels indésirables ou malveillants.

- Mise en place de la gestion des listes noires : Les services de listes noires tels que Spamhaus peuvent être configurés pour bloquer les courriels provenant de domaines ou d'adresses IP connus pour envoyer du spam ou du courrier indésirable.

- Mise en place de la limitation de la taille de la boîte de réception : Les quotas de stockage peuvent être configurés pour limiter la quantité de courriels que les utilisateurs peuvent stocker dans leur boîte de réception. Les messages plus anciens peuvent être archivés ou supprimés pour libérer de l'espace.

- Mise en place de la mise à jour régulière des logiciels : Les outils de gestion de configuration tels que Puppet ou Ansible peuvent être utilisés pour automatiser les mises à jour des logiciels sur les serveurs de messagerie électronique.

- Mise en place de la surveillance du trafic : Les outils de surveillance tels que Nagios ou Zabbix peuvent être utilisés pour surveiller les serveurs de messagerie électronique en temps réel. Des alertes peuvent être mises en place pour informer les administrateurs du service de messagerie électronique en cas de comportement suspect.

## Documentation des risques résiduels
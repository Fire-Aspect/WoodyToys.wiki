## Identification des biens à protéger 
***

### Configuration du Résolveur : 
- Les fichiers de configuration sont le cœur du fonctionnement du serveur. Si il advenait que les paramètres soient changer, des gros risques d'attaques dans le reste du système et pour les utilisateurs eux-mêmes peuvent se produire. 

### Infrastructure : 
- Le lien avec le serveur SOA est essentiel pour que les requêtes interne atteignent le web , et que les requêtes externes soient redirigées vers les services en question. Ce liens est donc d'une grande importance pour la disponibilité des services, ce qui entacherait aussi la réputation de l'entreprise .

## Identification des menaces
***

### ID Spoofing : 
- Si une machine A veut communiquer avec une machine B, la machine A a obligatoirement besoin de l'adresse IP de la machine B. Cependant, il se peut que A possède uniquement le nom de B. Dans ce cas, A va utiliser le protocole DNS pour obtenir l'adresse IP de B à partir de son nom.
Une requête DNS est alors envoyée à un serveur DNS, déclaré au niveau de A, demandant la résolution du nom de B en son adresse IP. Pour identifier cette requête une numéro d'identification (en fait un champs de l'en-tête du protocole DNS) lui est assigné. Ainsi, le serveur DNS enverra la réponse à cette requête avec le même numéro d'identification. L'attaque va donc consister à récupérer ce numéro d'identification (en sniffant, quand l'attaque est effectuée sur le même réseau physique, ou en utilisant une faille des systèmes d'exploitation ou des serveurs DNS qui rendent prédictibles ces numéros) pour pouvoir envoyer une réponse falsifiée avant le serveur DNS. Ainsi, la machine A utilisera, sans le savoir, l'adresse IP du pirate et non celle de la machine B initialement destinatrice. Le schéma ci-dessous illustre simplement le principe du DNS ID Spoofing :

![](https://www.securiteinfo.com/gfx/dnspoof2.gif)

### Empoisonnement de cache DNS : 
- Les serveurs DNS possèdent un cache permettant de garder pendant un certain temps la correspondance entre un nom de machine et son adresse IP. En effet, un serveur DNS n'a les correspondances que pour les machines du domaine sur lequel il a autorité. Pour les autres machines, il contacte le serveur DNS ayant autorité sur le domaine auquel appartiennent ces machines. Ces réponses, pour éviter de sans cesse les redemander aux différents serveurs DNS, seront gardées dans ce cache. Le DNS Cache Poisoning consiste à corrompre ce cache avec de fausses informations. Pour cela le pirate doit avoir sous son contrôle un nom de domaine (par exemple fourbe.com) et le serveur DNS ayant autorité sur celui-ci ns.fourbe.com. L'attaque se déroule en plusieurs étapes :

. Le pirate envoie une requête vers le serveur DNS cible demandant la résolution du nom d'une machine du domaine fourbe.com (ex.: www.fourbe.com)

. Le serveur DNS cible relaie cette requête à ns.fourbe.com (puisque c'est lui qui a autorité sur le domaine fourbe.com)

. Le serveur DNS du pirate (modifié pour l'occasion) enverra alors, en plus de la réponse, des enregistrements additionnels (dans lesquels se trouvent les informations falsifiées à savoir un nom de machine publique associé à une adresse IP du pirate)

. Les enregistrements additionnels sont alors mis dans le cache du serveur DNS cible

. Une machine faisant une requête sur le serveur DNS cible demandant la résolution d'un des noms corrompus aura pour réponse une adresse IP autre que l'adresse IP réelle associée à cette machine.

### Déni de service : 
- Une saturation de DNS est un type d'attaque par déni de service distribué DDoS dans lequel un pirate submerge les serveurs DNS d'un domaine particulier pour tenter de perturber la résolution du DNS pour ce domaine. Si un utilisateur ne parvient pas à trouver le répertoire, il ne peut pas rechercher l'adresse nécessaire pour appeler une ressource particulière. En perturbant la résolution du DNS, une attaque par saturation de DNS mettra en péril la capacité d'un site web, d'une API ou d'une application web à répondre au trafic légitime.

### Le tunneling DNS : 
- Le DNS peut également servir de support pour le contournement de Firewall. Comme le trafic DNS est considéré comme du traffic sans transport de données, il est souvent autorisé à traverser les firewalls.  Les attaquants peuvent du coup se servir de ces messages en apparence inoffensifs pour établir des communications avec des machines infestées derrière le firewall.  Pour éviter cette attaque, il faut renforcer le contrôle et la surveillance du trafic DNS.

## Classification des menaces en fonction du risque
***

### Déni de service : 
- Impact : fort => Rend nos services potentiellement indisponibles.

- Probabilité : faible

- Risque : moyen

### ID Spoofing : 
- Impact : moyen => compromet la sécurité de nos utilisateurs.

- Probabilité : moyen

- Risque : moyen

### Empoisonnement de cache DNS : 
- Impact : fort => Peut saturer le cache du serveur et compromettre la sécurité de nos utilisateurs. 

- Probabilité : moyen

- Risque : fort

### Tunneling DNS : 
- Impact : fort => peut compromettre la sécurité de tous notre système.

- Probabilité : moyen

- Risque : fort

## Identification des contre-mesures
***

### Pour ID Spoofing et empoisonnement de cache DNS : 
- Mettre à jour les serveurs DNS (pour éviter la prédictibilité des numéros d'identification et les failles permettant de prendre le contrôle du serveur)
Configurer le serveur DNS pour qu'il ne résolve directement que les noms des machines du domaine sur lequel il a autorité
Limiter le cache et vérifier qu'il ne garde pas les enregistrements additionnels.
Ne pas baser de systèmes d'authentifications par le nom de domaine : Cela n'est pas fiable du tout.
- Il faut aussi mettre en place le système d'authentification DNSSEC pour permettre l'utilisation de la cryptographie asymétrique et permettre l'authenticité et l'intégriter des échanges.
- Implémenter TLS permet de donner de la confidentialité en chiffrant les échanges.

### Tunneling DNS : 
- Il existe deux méthodes générales pour détecter une mauvaise utilisation du DNS : l’analyse de la charge utile et l’analyse du trafic.

Avec l’analyse de la charge utile, les défenseurs examinent les données inhabituelles qui sont envoyées dans les deux sens : des noms d’hôtes étranges, un type d’enregistrement DNS qui n’est pas utilisé très souvent, et des jeux de caractères inhabituels qui peuvent être repérés par des techniques statistiques.

Dans une analyse de trafic, les défenseurs examinent le nombre de requêtes vers un domaine DNS et le comparent à l’utilisation moyenne. Les pirates qui exécutent le tunneling DNS créeront un trafic très important vers le serveur. En théorie, bien plus qu’un échange DNS normal. Et ça devrait être détectable !

On peut alors utiliser des outils de surveillance du DNS comme dnsHunter ou reassemble_dns pour détecter des tunneling.

### Pour déni de service : 
- Pour ce qui est du DOS , cela se résout plus par de la prévention, passer par un hébergeur cloud avec des sécurité de détection de DOS est avisé. Dans le cas d'une attaque , bien analyser les log après coup pour bloqué les sources suspecte.


## La mise en place des contre-mesures
***

### Implémenter le DNSSEC au résolveur en effectuant la validation des records qu'ils reçoivent, et refuser ceux dont la validation n'aboutit pas grace à un système s'access list.

## Documentation des risques résiduels
***

- Pour la menace de DOS, nous ne pouvons pas faire grand chose à l'echelle de l'entreprise. Nous nous reposons sur la sécurité fournie par notre hébergeur pour ce qui est de la détection et protection contre des DOS.

- Nous n'avons pas l'intention de mettre de mettre en place le TLS car ce n'est pas encore très bien supporté sur les serveurs DNS donc les échanges ne seront pas chiffré.
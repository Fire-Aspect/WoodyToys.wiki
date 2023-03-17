_Groupe_   | _Auteur_
---------- | ----------
2TM1-1     | Antoine Moens Pennewaert


## Identification des fonctionnalités et demandes liée au service

- Site vitrine statique publique.
- Site b2b dynamique pour revendeurs.
- Site dynamique de gestion interne non publique.
- Solution sécurisé dans ses transactions.
- Solution dans une démarche de développement durable.

## Identification des besoins techniques découlant de l'étape précédente

- Un ou plusieurs serveur web pouvant héberger les sites : l'entrepise possède 3 sites que l'on va devoir héberger.
- Peut comprendre le PHP, l'HTML et CSS : le site statique est fait en html/css , et les sites dynamique en PHP.
- Permet de la communication avec une base de donnée MySQL : les 2 sites dynamique doivent pouvoir communiquer avec une base de donnée en MySQL.
- Permet d'intégrer de la sécurité : la sécurité est de mise car on va communiquer avec le publique et la base de donnée, on doit donc avoir des moyens efficace de chiffrer les transaction et restreindre les accès aux différent service du web et de la base de donnée.

## Identification des choix architecturaux à poser

Pour de ce qui est de l'architecture, nous devons identifier comment disposer notre infrastructure web 
   - ### Discussion des alternatives possibles
        - 1 seul serveur web en DMZ pour héberger les 3 sites
        - 1 serveur web en DMZ hébergeant les sites publiques et 1 serveur web en interne pour héberger le site intranet
        - 3 serveurs web pour chacun des sites

   - ### Justification du choix posé
        - Avoir le sites pour les internes et la db possiblement disponible pour le publique n'est pas sécurisé, mais un serveur pour chaque sites n'est pas nécessaires, nous préférerons une séparation entre les sites publiques et internes avec 2 serveurs, un dans la DMZ avec les sites publiques et un autre dans l'intranet de l'entreprise, la db serra aussi dans l'intranet mais dans une zone séparée pour que l'on puisse d'un coté empêcher un maximum de problèmes de sécurité venant du public et d'un autre coté limiter les ressources accessible par la trusted zone.  

   - ### Traduction du choix d'architecture en schéma réseau


## Choix des solutions logicielles

   - ### Détermination des critères de choix en regard des demandes du client
        - Peut traiter l'IPV6
        - Permet d'héberger des sites vitrines statique en HTML/CSS
        - Permet d'héberger des sites dynamiques en PHP avec de la communication vers une DB
        - Compatible Linux
        - Compatible avec du virtual hosting
        - Performances non primordiale car peut de visites espérées
        - Permet implémentation de sécurité (https)
        - Open Source pour rester dans la démarche de développement durable  

   - ### Identification des solutions possibles
        - Apache : possibilité de désactiver des modules pour performance, bon support d'IPV6, grande stabilité du à l'ancienneté et énorme documentation, grande communauté, bonne sécurité disponible avec proxy possible, supporte le PHP nativement et permet de l'interpréter.
        - Tomcat : écrit en java et utiliser pour faire tourner du java , est une déclinaison d'Apache.
        - NGINX : léger, permet de faire de la répartition de ressource, IPV6, utiliser pour les grande nombre de connections, supporte le PHP mais ne l'interprète pas. 
        - Caddy : chiffrement HTTPS automatique, IPV6, facile d'utilisation.
        - Lighttpd : rapide et efficace , plus économe, parfait si soucis de mémoire ou de puissance de calcul.
     
   - ### Classification des solutions identifiées en regard des critères
        - Apache
        - NGINX
        - Caddy
        - Lighttpd
        - Tomcat

   - ### Présentation du choix et justification de la solution sélectionnée
**APACHE:**
- En vue des besoins de l'entreprise, nous avons décider d'utilier Apache pour notre solution web. Le choix était serré avec NGINX car la majorité des critères sont remplit par les deux, mais nous préférons la stabilité d'Apache. De plus, Apache permet de directement interpreter le PHP, alors que NGINX sert simplement de proxy inverse pour diriger les demandes vers un serveur FastCGI qui exécute le code PHP et renvoie les résultats à NGINX pour qu'ils soient servis au client. 


## Bibliographie
  - Will M., (13/7/2022). Best web servers for windows and linux. https://www.elegantthemes.com/blog/wordpress/best-web-servers-for-windows-and-linux 
  - ChatGPT version 3 pour aider avec le choix de la solution logiciel. https://chat.openai.com/chat
  - Erdem Y., (2/1/2023). 7 Best Web (HTTP) Servers for Linux of 2023. https://cloud7.news/hosting/open-source-web-servers-linux/
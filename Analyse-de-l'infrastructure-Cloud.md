_Groupe_   | _Auteur_
---------- | ----------
2TM1-1     | Carlos Antonio Iglesias Garcia


## Identification des besoins fonctionnels pour l'hébergement des containers

- Flexibilité pour migrer les données
- Sécurisé
- Infrastructure sur base des conteneurs
- Avoir un focus sur le developpement durable

## Identification des besoins techniques découlant de l'étape précédente
- Flexibilité
- Fiabilité
- Sécurité
- Developpement durable
- (Prix)

## Identification des choix architecturaux à poser
   - ### Discussion des alternatives possibles

   - ### Justification du choix posé



   - ### Traduction du choix d'architecture en schéma réseau


## Choix des solutions d'hébergement

   - ### Détermination des critères de choix en regard des besoins

- Flexibilité :
Tout d'abord, parlons des autres alternatives qui ont été trouvées.
Bien qu'Amazon offre une certaine flexibilité dans ses services (comme le choix des systèmes d'exploitation Linux ou Windows) ou qu'il s'agisse d'une "Platform as a Service" (PaaS), cela semble être un avantage par rapport aux autres options du marché. Heroku utilise l'infrastructure d'Amazon pour offrir ses services, la flexibilité est donc la même. Et comme AWS, il s'agit d'une "plateforme en tant que service" (PaaS). Azure offre plus de flexibilité pour migrer et ses serveurs sont basés sur Windows.

- Fiabilité :
La fiabilité des services AWS est assez bonne, lorsqu'une zone tombe en panne, une autre zone prend le relais pour éviter de remarquer l'indisponibilité du serveur ; à cet égard, les autres services adoptent une stratégie similaire, il n'y a donc pas de préférence en termes de fiabilité.

- Sécurité :
En ce qui concerne la sécurité des services d'Amazon (et donc aussi de Heroku) et d'Azure, ces serveurs sont toujours exposés à divers types d'attaques telles que l'"attaque DOS", qui oblige à redémarrer ou à arrêter les serveurs concernés.

- Développement durable :
Les services Amazon, Heroku et Azure sont réputés être "100 % verts".

   - ### Identification des solutions possibles

- Amazon AWS
- Microsoft Azure
- Digital Ocean
- Heroku


   - ### Classification des solutions identifiées en regard des critères

     <img src="https://user-images.githubusercontent.com/92795126/224505574-95d04f97-d926-4fd5-b183-658dd3cebb40.png" width="100"/>

1. Digital Ocean 


2. Amazon AWS
3. Heroku
4. Microsoft Azure 

   - ### Présentation du choix et justification de la solution sélectionnée

- Flexibilité :
Digital Ocean n'est pas à la traîne, même s'il est vrai que seuls les systèmes d'exploitation Linux peuvent être utilisés pour les serveurs, dans le cadre de ce projet, le système d'exploitation sur lequel le serveur sera basé n'est pas si pertinent. Il convient de noter que pour utiliser les services Azure, il faut payer un supplément pour la licence et par personne. Nous essayons de mettre en place l'hébergement du serveur et, en même temps, de réduire certains coûts pour l'entreprise.

- Fiabilité :
La fiabilité des services AWS est assez bonne, lorsqu'une zone tombe en panne, une autre zone prend le relais pour éviter de remarquer l'indisponibilité du serveur ; à cet égard, les autres services adoptent une stratégie similaire, il n'y a donc pas de préférence en termes de fiabilité.

- Sécurité :
Bien que Digital Ocean soit également exposé, il est assez bien protégé, même si une attaque DDoS se produit sur le centre de données, les sites peuvent toujours être utilisés normalement. Et bien sûr, vous pouvez utiliser des mesures de sécurité supplémentaires comme le pare-feu, cloudflare ; ces dernières options peuvent être mises en œuvre sur les autres services bien sûr, mais vous devez tenir compte de la sécurité des centres de données et de la fiabilité de ceux-ci.

- Développement durable :
Digital Ocean, en plus d'avoir un impact positif grâce à l'utilisation d'énergies renouvelables, accorde également des subventions à un large éventail d'organisations. Il sensibilise également à la compréhension de l'empreinte carbone et identifie d'importants domaines environnementaux et sociaux.

- (Bonus) Prix :
Parmi toutes les options mentionnées ci-dessus, Digital Ocean a un prix abordable, à partir de 5 $ par mois, ce qui est un bon point de départ pour les startups. Ce qui est une bonne chose, pour notre client, car de cette manière il peut également réduire ses coûts.

## Synthèse de la solution finale et de son architecture


## Bibliographie
https://www.digitalocean.com/impact
https://www.digitalocean.com/blog/aws-vs-digitalocean-cloud-platform
https://www.digitalocean.com/community/questions/does-digital-ocean-have-a-dos-protection-stragegy
https://clockwise.software/blog/amazon-web-services-introduction-largest-cloud-services-provider/
https://hostadvice.com/tools/web-hosting-comparison/digital-ocean-vs-microsoft-azure/

_Groupe_   | _Auteur_
---------- | ----------
2TM1-1     | Carlos Antonio Iglesias Garcia


## Identification des besoins fonctionnels pour l'hébergement des containers

- Flexibilité pour migrer les données
- Sécurisé
- Infrastructure sur base des conteneurs
- Avoir un focus sur le developpement durable

## Identification des besoins techniques découlant de l'étape précédente

## Identification des choix architecturaux à poser
   - ### Discussion des alternatives possibles
## Amazon AWS

#### Infrastructure mondiale

Amazon AWS compte des centaines de milliers de clients dans plus de 190 pays. Les serveurs AWS sont situés dans le monde entier, les emplacements sont composés de régions, et chaque région a plusieurs emplacements isolés. Les zones de disponibilité sont connectées par des liaisons à faible latence, de sorte que l'accès aux serveurs ne prend que peu de temps. Des générateurs de secours sont également utilisés pour réduire les points de défaillance.

#### Sécurité 

Le Cloud AWS est l'un des environnements informatiques en nuage les plus flexibles et les plus sûrs qui existent. Il est extrêmement évolutif, très fiable et permet aux clients de déployer des applications et des données très rapidement et en toute sécurité.

#### Compute/ Services d'hébergement flexibles

Avec Amazon Compute Cloud, il est facile pour les développeurs et les administrateurs de systèmes de faciliter la scalabilité du web. Et vous pouvez faire des économies parce que vous pouvez payer exactement pour les ressources que vous utilisez, de sorte que les coûts de maintenance peuvent être inférieurs. En outre, le taux de paiement est faible pour la capacité de calcul que vous consommez.
Vous pouvez choisir parmi différents types d'instances, de systèmes d'exploitation, etc. Vous pouvez donc configurer votre serveur comme vous le souhaitez et, en fonction du budget, vous pouvez modifier les composants que vous utiliserez pour le serveur. 

#### Évolutivité

Les serveurs Amazon permettent d'augmenter ou de réduire la capacité en quelques minutes, la mise en service de plusieurs instances de serveur est possible, tout cela est contrôlé par l'API du service web, de sorte que l'application peut évoluer automatiquement, ce qui pourrait être utile à l'avenir compte tenu de la croissance de l'entreprise.

#### Fiabilité

Amazon EC2 offre un environnement très fiable où le remplacement des instances peut se faire rapidement, de sorte que le serveur reste toujours opérationnel. Si la charge du réseau est faible, la capacité diminue automatiquement, et si la charge du réseau est élevée, la capacité augmente en fonction des demandes de trafic.

## Microsoft Azure

#### Flexibilité hybride

Vous pouvez migrer un serveur Windows vers Azure et gagner en agilité et en efficacité. De cette manière, vous maintenez la cohérence entre les environnements en nuage. Microsoft Azure offre les trois types d'informatique en nuage (SaaS, PaaS, Iaas).

#### Facilité de déploiement

Possibilité de migrer des applications/pages existantes sans modifications. Azure est une solution sans maintenance. Lorsqu'une application est déployée, Microsoft s'occupe du logiciel, des correctifs et des sauvegardes.

#### Évolutivité

L'évolutivité d'Azure est bonne. Si l'application/le serveur web grandit et compte de nombreux utilisateurs ou consomme une quantité massive de données. Dans ce cas, l'ajout de machines supplémentaires avec Azure est aussi simple que la modification d'une valeur dans le fichier de configuration.

#### Compute/ Services d'hébergement flexibles

L'équilibrage de la charge sur une application Azure est assez facile. Si la charge augmente ou diminue, une requête peut augmenter ou réduire le nombre d'instances. Et comme le service est facturé à l'heure pour chaque instance, il n'y a qu'un paiement pour la capacité utilisée.

## Heroku
À propos d'Heroku, il n'y a pas grand-chose à dire, car il utilise les instances d'Amazon pour exécuter ses services.
Cependant, il existe quelques différences, par exemple :
- Heroku est une plate-forme cloud basée sur des conteneurs offrant (PaaS), tandis qu'AWS est une plate-forme de services cloud sécurisée fournissant IaaS, PaaS et SaaS.
- Il est assez facile de commencer à utiliser Heroku, et le prix de ses services est un peu moins élevé que celui d'Amazon.

   - ### Justification du choix posé



   - ### Traduction du choix d'architecture en schéma réseau


## Choix des solutions d'hébergement

   - ### Détermination des critères de choix en regard des besoins
- Flexibilité
- Fiabilité
- Sécurité
- Developpement durable
- (Prix)

- Développement durable :
Les services Amazon, Heroku et Azure sont réputés être "100 % verts".

   - ### Identification des solutions possibles

- Amazon AWS
- Microsoft Azure
- Digital Ocean
- Heroku


   - ### Classification des solutions identifiées en regard des critères

1. Amazon AWS

2. Heroku

3. Microsoft Azure 

4. Digital Ocean

   - ### Présentation du choix et justification de la solution sélectionnée


## Synthèse de la solution finale et de son architecture


## Bibliographie
- Impact Overview | DigitalOcean. (n.d.). https://www.digitalocean.com/impact
- AWS vs DigitalOcean: Which cloud platform is the best fit for you? (n.d.). https://www.digitalocean.com/blog/aws-vs-digitalocean-cloud-platform
- Does Digital Ocean have a DOS Protection Stragegy?  | DigitalOcean. (2020, January 24). https://www.digitalocean.com/community/questions/does-digital-ocean-have-a-dos-protection-stragegy
- Merenych, S. (2022, April 29). Digitalocean vs AWS vs Google Cloud vs Heroku vs Azure: Comparison - Clockwise Software. https://clockwise.software/blog/amazon-web-services-introduction-largest-cloud-services-provider/
- Cohen, I. (2021, October 27). Digital Ocean vs Microsoft Azure 2023 - There’s a clear winner. HostAdvice. https://hostadvice.com/tools/web-hosting-comparison/digital-ocean-vs-microsoft-azure/
- Varia, J., & Mathew, S. (2014). Overview of amazon web services. Amazon Web Services, 105.
- Gupta, B., Mittal, P., & Mufti, T. (2021, March). A review on Amazon web service (AWS), Microsoft azure & Google cloud platform (GCP) services. In Proceedings of the 2nd International Conference on ICT for Digital, Smart, and Sustainable Development, ICIDSSD 2020, 27-28 February 2020, Jamia Hamdard, New Delhi, India.
- Azure, M. (2016). Microsoft azure. línea]. Available: https://docs. microsoft. com/es-es/azure/virtual-machines/linux/quick-createportal.[Último acceso: 10 Diciembre 2017].
- Gandhi, V. A., & Kumbharana, C. K. (2014). Comparative study of Amazon EC2 and Microsoft Azure cloud architecture. International Journal of Advanced Networking & Applications, 117-123.
- Taylor, D. (2023, February 25). Heroku vs AWS: What is the Difference? Guru99. https://www.guru99.com/heroku-vs-aws.html
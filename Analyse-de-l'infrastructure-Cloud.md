_Groupe_   | _Auteur_
---------- | ----------
2TM1-1     | Carlos Antonio Iglesias Garcia


## Identification des besoins fonctionnels pour l'hébergement des containers

- Flexibilité pour migrer les données
- Sécurisé
- Infrastructure sur base des conteneurs
- Avoir un focus sur le developpement durable

## Identification des besoins techniques découlant de l'étape précédente

Flexibilité pour migrer les données : Pour répondre à ce besoin, il est important d'avoir une infrastructure cloud qui permet la migration facile des données. Cela pourrait nécessiter une solution de stockage de données avec une intégration facile et une capacité d'expansion rapide, ainsi que des outils de migration de données automatisés pour faciliter le processus de migration.

Sécurisé : Pour répondre à ce besoin, il est important de s'assurer que l'infrastructure cloud est hautement sécurisée. Cela pourrait nécessiter des fonctionnalités de sécurité avancées, telles que la détection des menaces, la prévention des intrusions, le cryptage des données et l'authentification à deux facteurs.

Infrastructure sur base des conteneurs : Pour répondre à ce besoin, il est important d'avoir une plateforme cloud qui prend en charge l'utilisation de conteneurs. Cela pourrait nécessiter une infrastructure cloud compatible avec les technologies de conteneurs comme Docker.

Avoir un focus sur le developpement durable : Pour répondre à ce besoin, il est important de choisir une infrastructure cloud qui prend en compte les questions environnementales. Cela pourrait inclure l'utilisation de centres de données alimentés par des sources d'énergie renouvelable, ainsi que la mise en place de politiques et de pratiques durables pour minimiser l'impact environnemental.

En somme, pour répondre aux besoins fonctionnels énoncés, il est important de choisir une infrastructure cloud flexible, hautement sécurisée, compatible avec les technologies de conteneurs et qui prend en compte les préoccupations environnementales.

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

## Digital Ocean

Simplicité d'utilisation : DigitalOcean offre une interface utilisateur claire et concise qui permet de créer rapidement et facilement des instances de serveur. Les utilisateurs peuvent facilement naviguer dans le tableau de bord et effectuer des tâches telles que la création de serveurs, l'ajout de stockage et la gestion de réseaux.

#### Flexibilité en termes de choix de configuration

Les utilisateurs peuvent choisir parmi une variété de tailles de serveurs, de distributions Linux et de régions de datacenters, ce qui permet de personnaliser l'infrastructure en fonction des besoins spécifiques de l'entreprise. Cette flexibilité permet également de s'adapter aux pics de trafic et à la croissance future de l'entreprise.

#### Haute disponibilité

Les serveurs de DigitalOcean sont situés dans des centres de données de haute qualité et la plateforme offre des garanties de disponibilité élevées pour assurer la disponibilité des applications et des données. Les temps de réponse rapides et la bonne connectivité réseau offrent une expérience utilisateur fluide et efficace.

#### Abordable

DigitalOcean est une option abordable pour les petites et moyennes entreprises qui cherchent à héberger leurs applications ou sites web sur le cloud. Les tarifs sont compétitifs, avec une tarification simple et transparente qui permet aux utilisateurs de prévoir facilement leurs coûts.

#### Serveurs performants

DigitalOcean utilise des serveurs performants et modernes avec des disques SSD pour offrir des temps de chargement rapides et une expérience utilisateur fluide.

#### Service à la clientèle

DigitalOcean propose un service à la clientèle réactif et efficace, avec un support disponible 24 heures sur 24 et 7 jours sur 7 par chat en direct et par courrier électronique.

   - ### Justification du choix posé
Dans l'analyse du choix d'une infrastructure pour l'hébergement cloud, il est crucial de prendre en compte différents facteurs tels que la fiabilité, la sécurité, l'évolutivité et la flexibilité de la plateforme. Dans ce contexte, Amazon AWS est un choix judicieux par rapport à d'autres fournisseurs de services cloud tels que Microsoft Azure, Heroku et Digital Ocean.

Tout d'abord, Amazon AWS offre une gamme complète de services cloud qui couvre tous les aspects de l'infrastructure, allant du stockage et du calcul à la sécurité et à l'analyse des données. Cette gamme de services est plus large et plus profonde que ce que les autres fournisseurs offrent.

Ensuite, Amazon AWS est hautement évolutif, ce qui signifie que vous pouvez facilement ajuster la capacité de l'infrastructure en fonction de la croissance de votre entreprise. Cela permet de répondre rapidement aux changements du marché ou aux pics de trafic, sans avoir à investir dans de nouveaux équipements coûteux.

De plus, Amazon AWS est hautement sécurisé, avec des mesures de sécurité intégrées à tous les niveaux de l'infrastructure. Les données sont stockées dans des centres de données sécurisés et conformes aux normes de l'industrie, et la plateforme offre une large gamme d'options de sécurité pour répondre aux besoins de votre entreprise.

Enfin, Amazon AWS offre une grande flexibilité en termes de personnalisation de l'infrastructure pour répondre aux besoins spécifiques de votre entreprise. Vous pouvez choisir parmi plusieurs types d'instances et de configurations pour trouver la solution qui convient le mieux à vos besoins.

En conclusion, si vous recherchez une plateforme cloud fiable, évolutive, sécurisée et flexible pour votre entreprise, Amazon AWS est le choix judicieux par rapport à Microsoft Azure, Heroku et Digital Ocean.

![image](https://github.com/Fire-Aspect/WoodyToys/assets/92795126/a0b48eca-9faa-4017-a2af-d2af2c9ba328)
Tableau : "Cloud pricing based on On-Demand rates" (Gil, 2023)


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
Amazon AWS est l'un des fournisseurs de services cloud les plus populaires sur le marché, et il y a de bonnes raisons pour lesquelles il est souvent préféré à d'autres options telles que Microsoft Azure, Heroku et Digital Ocean. Voici quelques-unes des principales raisons pour lesquelles à tenir en compte pour choisir Amazon AWS :

Évolutivité : Amazon AWS est conçu pour être hautement évolutif, ce qui signifie qu'on peut facilement augmenter ou diminuer la capacité de l'infrastructure en fonction des besoins de l'entreprise. Cela vous permet de répondre rapidement aux changements du marché ou aux pics de trafic, sans avoir à investir dans de nouveaux équipements coûteux.

Large gamme de services : Amazon AWS offre une large gamme de services cloud, allant du stockage et du calcul à la sécurité et à l'analyse des données. Cela signifie qu'on peut trouver tous les services dont on a besoin sur une seule plate-forme, ce qui simplifie la gestion et la surveillance de l'infrastructure.

Flexibilité : Amazon AWS offre un haut niveau de flexibilité, ce qui signifie qu'on peut facilement personnaliser l'infrastructure pour répondre aux besoins spécifiques de l'entreprise. On peut choisir parmi plusieurs types d'instances et de configurations pour trouver la solution qui convient le mieux aux besoins.

Sécurité : Amazon AWS est hautement sécurisé, avec des mesures de sécurité intégrées à tous les niveaux de l'infrastructure. Cela va nous permettre de stocker et de traiter des données sensibles en toute sécurité, sans avoir à nous soucier des menaces potentielles.

Communauté active : Amazon AWS dispose d'une communauté active d'utilisateurs et de développeurs, ce qui signifie qu'on peut trouver rapidement des réponses aux questions et des solutions aux problèmes. Cette communauté est également une source d'inspiration et de nouvelles idées pour améliorer l'infrastructure cloud.

En fin de compte, Amazon AWS est un choix judicieux pour toute entreprise qui cherche à tirer parti de la puissance et de la flexibilité du cloud. Avec ses nombreux services, son évolutivité, sa sécurité et sa communauté active, Amazon AWS offre une solution complète et fiable pour toutes les exigences de l'entreprise.

## Synthèse de la solution finale et de son architecture

En conclusion, Amazon AWS s'avère être un choix judicieux pour les entreprises qui cherchent à utiliser le cloud pour leurs activités. Parmi les raisons qui justifient ce choix, on peut citer l'évolutivité de l'infrastructure, la large gamme de services offerts, la flexibilité de la plateforme, la sécurité hautement développée, ainsi que la communauté active d'utilisateurs et de développeurs. Avec ces avantages, Amazon AWS offre une solution complète et fiable pour toutes les exigences de votre entreprise.


## Bibliographie
- Impact Overview | DigitalOcean. (n.d.). https://www.digitalocean.com/impact
- AWS vs DigitalOcean: Which cloud platform is the best fit for you? (n.d.). https://www.digitalocean.com/blog/aws-vs-digitalocean-cloud-platform
- Does Digital Ocean have a DOS Protection Stragegy?  | DigitalOcean. (2020, January 24). https://www.digitalocean.com/community/questions/does-digital-ocean-have-a-dos-protection-stragegy
- Merenych, S. (2022, April 29). Digitalocean vs AWS vs Google Cloud vs Heroku vs Azure: Comparison - Clockwise Software. https://clockwise.software/blog/amazon-web-services-introduction-largest-cloud-services-provider/
- Cohen, I. (2021, October 27). Digital Ocean vs Microsoft Azure 2023 - There’s a clear winner. HostAdvice. https://hostadvice.com/tools/web-hosting-comparison/digital-ocean-vs-microsoft-azure/
- Varia, J., & Mathew, S. (2014). Overview of amazon web services. Amazon Web Services, 105.
- Gupta, B., Mittal, P., & Mufti, T. (2021, March). A review on Amazon web service (AWS), Microsoft azure & Google cloud platform (GCP) services. In Proceedings of the 2nd International Conference on ICT for Digital, Smart, and Sustainable Development, ICIDSSD 2020, 27-28 February 2020, Jamia Hamdard, New Delhi, India.
- Azure, M. (2016). Microsoft azure. línea]. Available: https://docs.microsoft.com/es-es/azure/virtual-machines/linux/quick-createportal.[Último acceso: 10 Diciembre 2017].
- Gandhi, V. A., & Kumbharana, C. K. (2014). Comparative study of Amazon EC2 and Microsoft Azure cloud architecture. International Journal of Advanced Networking & Applications, 117-123.
- Taylor, D. (2023, February 25). Heroku vs AWS: What is the Difference? Guru99. https://www.guru99.com/heroku-vs-aws.html
- Gil, L. (2023). Cloud Pricing Comparison: AWS vs. Azure vs. Google Cloud Platform in 2023. CAST AI – Kubernetes Automation Platform. https://cast.ai/blog/cloud-pricing-comparison-aws-vs-azure-vs-google-cloud-platform/
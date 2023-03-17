_Groupe_   | _Auteur_
---------- | ----------
2TM1-1     | Marwa Chennaoui


## Identification des besoins fonctionnels pour l'hébergement des containers

L’entreprise souhaite une délocalisation de ses services DNS, Web et mail dans le Cloud en proposant une solution d’hébergement qui conviennent au besoin:

## Identification des besoins techniques découlant de l'étape précédente

- Un cloud doit héberger toutes les services de l'entreprises et sera exploitée par plusieurs types d’utilisateurs c'est pour ça il doit contenir deux parties:

         ¤ une privé pour les employés de l’entreprise et les utilisateurs des services internes.

         ¤ l'autre public pour les Les clients de l’entreprise.

- l’intégration des critères "Développement Durable"  dans le choix effectué du cloud .

## Identification des choix architecturaux à poser

   - ### Discussion des alternatives possibles
Il existe plusieurs types de modèle de cloud computing tels que : 

#### Infrastructure en tant que service (Infrastructure as a Service, IaaS):
L'infrastructure en tant que service (IaaS) contient les blocs de construction fondamentaux de l'informatique dans le cloud et donne habituellement accès à des fonctionnalités de mise en réseau, à des ordinateurs (virtuels ou sur du matériel dédié) et à de l'espace de stockage de données.

#### Plate-forme en tant que service (PaaS)
Grâce au service PaaS, les entreprises n'ont plus besoin de gérer l'infrastructure sous-jacente (en règle générale, le matériel et les systèmes d'exploitation) et vous pouvez vous concentrer sur le déploiement et la gestion de vos applications. Vous êtes ainsi plus efficace, car vous n'avez pas à vous soucier de l'approvisionnement des ressources, de la planification des capacités, de la maintenance logicielle, de l'application de correctifs ou de toute autre charge indifférenciée liée à l'exécution de votre application.

#### Conteneurs as-a-service (CaaS)

Le CaaS (conteneurs as-a-service) est un service en paiement à l’utilisation basé sur le cloud qui donne aux entreprises le moyen de gérer leurs applications virtualisées, leurs clusters et leurs  afin de faciliter et d’accélérer les déploiements.



   - ### Justification du choix posé

Le Caas grâce à sa flexibilité de l’entreprise et la réduction des coûts  pour la développement durable et  parce que l’utilisation de CaaS permet à une organisation de ne payer que les services utilisés, tels que l’équilibrage des charges, la planification et les instances de calcul. Le CaaS peut également aider les clients à réduire les coûts d’infrastructure, de licences logicielles et d’exploitation.

   - ### Traduction du choix d'architecture en schéma réseau


## Choix des solutions d'hébergement

   - ### Détermination des critères de choix en regard des besoins

    • De bonnes vitesses de transfert.
    • Une synchronisation sur les différents appareils.
    • Un stockage en ligne fiable et sécurisé.
    • Une compatibilité .
    • Des fonctionnalités de partage rapides et simples.
   

   - ### Identification des solutions possibles

- Microsoft AZURE.
- AWS.
- Pcloud.
- Google Drive.
- OneDrive.

   - ### Classification des solutions identifiées en regard des critères

- Microsoft AZURE .
- AWS.
- Pcloud.
- OneDrive.
- Google Drive.

   - ### Présentation du choix et justification de la solution sélectionnée
#### Microsoft AZURE : 

Azure est la plateforme de cloud computing la plus puissante et la plus conviviale. De nombreuses organisations migrent vers cette plateforme en raison de sa facilité d’utilisation et de ses résultats rapides. Si vous êtes un administrateur Windows, vous pouvez utiliser Azure sans apprendre quoi que ce soit de nouveau, car il ne nécessite aucune nouvelle installation. Vous pouvez intégrer le serveur Windows aux instances en cloud pour créer des environnements hybrides. Azure fournit des outils merveilleux tels que la base de données SQL, Active Directory, etc. selon les besoins de l’utilisateur.

#### AWS: 

AWS est également une plateforme en cloud conviviale pour les utilisateurs. Mais elle est un peu plus complexe qu’Azure car l’utilisateur doit apprendre de nouvelles configurations et fonctionnalités du système. De plus, l’utilisateur doit installer de nouvelles installations et comprendre tous les paramètres d’un système. 

#### Pcloud:

pCloud permet d’obtenir 10 Go gratuitement. Cet espace peut être rapidement doublé :   en parrainant des amis ou de la famille (1 Go par personne),  en suivant un tutoriel (3 Go),  ou en synchronisant vos comptes sur différents réseaux sociaux.

En ce qui concerne les offres payantes, pCloud propose 500 Go pour 3,99 $, 1 To pour 7,99 $, et à partir de 5 To pour les utilisateurs professionnels. Il n’y a pas de restriction sur la taille des fichiers. 

#### Google Drive :

Google Drive constitue actuellement l’épicentre des différents services de Google. La création d’un compte Google permet de disposer de 15 Go d’espace gratuit. Les utilisateurs de Gmail ou de YouTube bénéficient donc directement d’un compte Google Drive. L’achat d’un Chromebook permet de bénéficier de 100 Go gratuits pendant 2 ans. Il en va de même pour certains appareils Android.

#### OneDrive :

Le compte basique OneDrive offre 5Go de stockage gratuit. Un abonnement à Office 365 permet de bénéficier d’un espace de 1To.

Ce service utilise le design Modern UI de Microsoft. Les lignes sont nettes, l’interface épurée. L’utilisateur peut choisir entre un système de tri par boîtes ou une arborescence plus traditionnelle. Les fichiers et dossiers peuvent être créés sur le web, y compris les formats Office et OneNote grâce à l’intégration d’Office Online.

## Synthèse de la solution finale et de son architecture

Je vais finalement choisir Azure parce qu’il garde un œil proactif sur les performances des conteneurs et leur disponibilité.
Certaines des fonctionnalités populaires qu'il offre :

    • Interagit directement avec Docker, ce qui supprime la complexité et les API supplémentaires inutiles

    • Fournit une sécurité de niveau entreprise à exécuter Linux moderne et traditionnel ou des applications Windows dans un conteneur docker

    • Donne une distribution Linux personnalisée pour la meilleure expérience docker

    • Fonction d'auto-nettoyage et de guérison pour les conteneurs inutilisés et insalubres

    • Exécute le script docker-diagnose pour informer le personnel de support de docker si un problème est rencontré dans le rapport de bogue

    • Prend en charge les applications et les micro-services traditionnels
## Bibliographie

https://www.leanix.net/en/wiki/saas/iaas-vs-paas-vs-saas?utm_term=&utm_source=adwords&utm_medium=ppc&utm_campaign=EMEA-BENELUX_BE+%7C+SMP+%7C+SaaS+Management+%7C+DSA+%7C+ENG&hsa_ver=3&hsa_cam=15353229040&hsa_grp=133953173670&hsa_acc=9751618594&hsa_kw=&hsa_mt=&hsa_net=adwords&hsa_src=g&hsa_tgt=dsa-1465784135448&hsa_ad=563932871951&gclid=Cj0KCQiAx6ugBhCcARIsAGNmMbiMIiKKlOQRE57OJ0xR-bXEx0WbV1ONDUK551aGfVkRlbG0J3NQ3hoaAsP1EALw_wcB : IaaS vs. PaaS vs. SaaS

https://www.hpe.com/fr/fr/what-is/caas.html : pourquoi Caas?

https://aws.amazon.com/fr/types-of-cloud-computing/#:~:text=Le%20service%20IaaS%20offre%20le,d%C3%A9veloppeurs%20sont%20aujourd'hui%20familiaris%C3%A9s.

https://www.lebigdata.fr/top-10-meilleurs-cloud : les 10 meilleurs cloud.

https://geekflare.com/fr/docker-hosting-platforms/ : pourquoi azure est le meilleur


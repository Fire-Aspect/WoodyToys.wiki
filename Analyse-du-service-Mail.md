_Groupe_     | _Auteur_
---------- | ----------
2TM1-1     | Désiré Saucez


## Identification des fonctionnalités et demandes liée au service

* Une adresse mail par employé, sous la forme nom.prenom@woodytoys.be
* Une adresse mail générique - contact@woodytoys.be - redirigé vers la secrétaire
* Une adresse mail générique - b2b@woodytoys.be - redirigé sur les commerciaux
* Les employés doivent pouvoir lire et envoyer des mails via un client mail classique (aussi bien sur les postes de l'entreprise que sur leurs machines personnelles)

## Identification des besoins techniques découlant de l'étape précédente

Les besoins techniques découlant des fonctionnalités citées ci-dessus seront :
* Un nom de domaine public qui sera ici "woodytoys.be"
* Un serveur de messagerie pour héberger les comptes de messagerie électronique et leurs données relatives
* Une base de données pour stocker les informations relatives aux comptes de messagerie
* Compatibilité des différents clients de messagerie utilisés par les employés

Il faut donc : 
* Réserver le nom de domaine
* Choisir l'agencement physique sur le schéma réseau global de l'entreprise et configurer le/les serveur(s) de messagerie
* Choisir une architecture pour la gestion des entités utilisateurs et le stockage des boites mails
* Créer les comptes de messagerie des employés
* Configurer les clients sur les postes de l'entreprise et tester la compatibilité avec les clients se trouvant sur les machines personnelles

## Identification des choix architecturaux à poser

   - ### Discussion des alternatives possibles

**Gestion des entités utilisateurs [1] :**
1. Base de données : les informations sur les utilisateurs et leurs comptes sont stockées dans une base de données.
2. Annuaire OpenLDAP : utilise le protocole LDAP et permet de centraliser la gestion des comptes utilisateurs et des groupes (open source - Linux).
3. Active Directory : service de gestion d'identité, permet également de centraliser la gestion des comptes utilisateurs et des groupes (propriétaire - Windows).
4. Services Cloud : les fonctionnalités de gestion d'utilisateurs et de groupe se retrouvent directement sur le service cloud (AWS par exemple).

**Stockage des boites mails [2] :**
1. Stockage local sur le client : les emails sont stockés directement sur le device de l'utilisateur.
2. Stockage sur le serveur de messagerie : les boites mails des utilisateurs sont stockés sur un serveur dédié (souvent géré par l'entreprise).
3. Stockage sur un serveur de messagerie dans le cloud : idem qu'au dessus, sauf que le serveur est sur un cloud (géré par un fournisseur de services cloud).
4. Stockage hybride : solution mêlant plusieurs des solutions ci-dessus. Par exemple la seconde et la troisième.

   - ### Justification du choix posé

**Gestion des entités utilisateurs :**

En ce qui concerne la gestion des entités utilisateurs, nous avons choisis de nous diriger vers la solution d'annuaire OpenLDAP **[3]**.

En effet, pour commencer, sur les quatre possibilités, l'une d'entre-elle s'est vue directement écartée : Active Directory. Cette solution est principalement adaptée aux systèmes d'exploitation Windows **[4]**. Or le cahier des charges du projet nous demande de proposer une solution finale qui repose sur de la conteneurisation des services basée sur le système d'exploitation Linux. Il existe cependant des conteneurs Windows qui pourraient permettre la conteneurisation des fonctionnalités d'Active Directory, mais par soucis de non compatibilité avec les conteneurs Linux, cette solution reste non viable.

Les services cloud ont été la seconde solution écartée. Il est vrai que cette solution aurait apportée une certaine facilité de déploiement et de gestion - ainsi qu'une adaptation plus aisée en cas de croissement important du nombre d'utilisateurs dans l'entreprise. Néanmoins, elle crée une forte dépendance au fournisseur de services d'un point de vue disponibilité, sécurité et confidentialité. Notamment en cas de panne ou de violation de sécurité par exemple, il s'agit tout de même des données des utilisateurs (dont leurs mots de passe). De plus, il n'est pas toujours si évident de procéder à une migration des données qui sont hébergées directement sur un cloud. Or, rappelons-le, le cdc nous demande justement de procéder à une infrastructure de conteneurisation dans le but de faciliter au maximum la migration.

Le choix a été moins évident entre la solution DB et l'annuaire OpenLDAP. En effet toutes deux présentent des critères de sélection assez similaires que ce soit d'un point de vue performance, fonctionnant sous Linux, pouvant être conteneurisées, présentant des coûts très faibles (voir gratuits). Le critère permettant sans doute de les départager semble être le nombre d'utilisateurs dont il faut effectuer la gestion. Utiliser une base de données permet une meilleure gestion d'un très grand nombre d'utilisateurs tandis que l'annuaire OpenLDAP semble être plus adapté aux petites et moyennes entreprises (ce qui est donc le cas de WoodyToys).

Notre solution présente également un dernier avantage, étant une base de données spéciale "annuaire" son accès en lecture est optimisé et permet de ce fait de plus grande performance. Cela est rendu possible au fait que les données utilisateurs sont assez persistantes et sont peu sujettes à des modifications en écriture **[5]**.

**Stockage des boites mails :**

En ce qui concerne le stockage des boites mails, nous avons choisi de nous diriger vers la solution de stockage hybride **[6]**.

La première solution - celle du stockage local - a vite été écartée pour des raisons évidentes de stockage des différents devices : on ne peut imposer aux employés de stocker toute leur boite mail sur leur téléphone ou ordinateur personnel !

Les solutions 2 et 3 - celles du stockage sur serveur dédié et du serveur cloud - sont toutes les deux intéressantes et c'est pour quoi nous nous sommes dirigés vers la solution hybride.

En effet, la combinaison d'un stockage sur un serveur dédié et sa synchronisation avec un stockage dans le cloud, permet une très grande disponibilité du service. Les utilisateurs peuvent accéder à leurs emails en utilisant un client configuré pour accéder au serveur de messagerie de l'entreprise via le réseau intranet, tout en ayant également accès à leurs emails à distance via un client configuré pour accéder au serveur de messagerie cloud.

C'est parfaitement ce qui rempli nos besoins, étant donné que le cdc mentionne la demande de pouvoir avoir accès à ses mails professionnels depuis n'importe quel endroit tout en garantissant au système d'être toujours fonctionnel en cas d'absence de connexion internet ou de panne de l'un des deux serveurs (pour le cas où c'est le serveur intranet qui est en panne. Si c'est le serveur cloud qui est en panne, seuls les employés présents sur place peuvent toujours profiter du service via le serveur intranet.)

   - ### Traduction du choix d'architecture en schéma réseau

![Mail Network Diagram](https://user-images.githubusercontent.com/16897042/225782510-2afa750d-73cc-4f14-82e0-ade1feb46b8c.png)

## Choix des solutions logicielles

   - ### Détermination des critères de choix en regard des demandes du client et du choix d'architecture

      - Peut être conteneurisé sous Linux
      - Supporte les trois protocoles liés à l'envoi et à la réception de mail
      - Supporte l'IPv6 (optionnel)
      - Supporte la sécurité SSL (optionnel)
      - Permet une authentification via un annuaire LDAP (en lien avec le choix d'architecture)
      - Open Source (généralement plus durable d'un point de vue environnement et coûts moindres pour l'entreprise)

   - ### Identification des solutions possibles

      - Apache James
      - Dovecot
      - IBM Lotus Domino
      - Microsoft Exchange Server
      - Postfix
      - Sendmail
      - Zimbra

   - ### Classification des solutions identifiées en regard des critères [7]

|   | Linux  | Windows  |  MacOS | SMTP  | POP3  | IMAP  |  IPv6 |  SSL | Database _(authentification)_ | LDAP _(authentification)_  | License |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Apache James | X | X | X | X | X | X | ? | X | X | X | Open Source |  
| Dovecot | X |  | X | X | X | X | X | X | X | X | Open Source |   
| IBM Lotus Domino | X | X |   | X | X | X | X | X | X | X | Propriétaire |   
| Microsoft Exchange Server |  | X |  | X | X | X | X | X |  | X | Propriétaire |   
| Postfix | X |   | X | X |   |   | X | X | X | X | Open Source |   
| Sendmail | X |   | X | X |   |   | X | X | X | X | Open Source |   
| Zimbra | X |   | X | X | X | X | X | X | X | X | Mix (dépend de la version) |   

   - ### Présentation du choix et justification de la solution sélectionnée

Pour la solution logicielle, le choix se tourne vers Zimbra dans sa version open source **[8]**.

En effet, Zimbra étant développé pour être implémenté sous Linux, il sera facile de le conteneuriser et de le rendre compatible avec le reste des services mis en place. Il intègre directement le MTA et n'a pas besoin de combiner deux solutions différentes pour la mise en place du service de messagerie, prenant en charge les 3 protocoles nécessaires pour un service de messagerie : SMTP pour le transfert entre les serveurs de messagerie et POP3 ou IMAP pour la récupération et l'accès aux courriers électroniques par les utilisateurs. 

Pour la gestion des entités utilisateurs justement, il est autant compatible avec une base de données qu'avec un serveur jouant le rôle d'annuaire LDAP, ce qui rentre parfaitement dans l'architecture choisie plus haut.

On peut sans problème accéder à ses emails via un client de messagerie tel que Outlook, Apple Mail ou ThunderBird par exemple, ce qui respecte la demande du client.

## Synthèse de la solution finale et de son architecture
     
**Infrastructure de base :**
L'infrastructure de base comprendrait un serveur de messagerie Zimbra installé sur un serveur local, ainsi qu'un annuaire LDAP pour la gestion des utilisateurs et l'authentification. Le serveur de messagerie Zimbra serait configuré pour utiliser l'annuaire LDAP pour l'authentification des utilisateurs.

**Stockage hybride :**
Pour le stockage des boîtes aux lettres des utilisateurs, une solution hybride serait mise en place. Les boîtes aux lettres seraient stockées localement sur le serveur de messagerie Zimbra, mais seraient également synchronisées avec une solution de stockage cloud. Cette solution de stockage cloud fournirait une redondance de données pour les boîtes aux lettres des utilisateurs, assurant ainsi une haute disponibilité et une récupération en cas de panne de matériel.

**Gestion des utilisateurs :**
La gestion des utilisateurs serait effectuée via l'annuaire LDAP, qui stockerait les informations des utilisateurs, telles que les noms d'utilisateur, les mots de passe, les adresses e-mail et les quotas de stockage. Les administrateurs système pourraient utiliser l'interface d'administration de Zimbra pour gérer les comptes d'utilisateurs et définir des quotas de stockage.

**Sécurité :**
La sécurité serait une priorité pour le service de messagerie de l'entreprise. Les communications entre le client de messagerie de l'utilisateur et le serveur de messagerie Zimbra seraient cryptées à l'aide de certificats SSL, garantissant ainsi que les données des utilisateurs ne sont pas interceptées ou compromises en transit. En outre, des règles de pare-feu seraient mises en place pour restreindre l'accès aux ports SMTP, IMAP et POP3, assurant ainsi que seuls les utilisateurs autorisés ont accès au serveur de messagerie.

## Bibliographie

- [1] ChatGPT, https://chat.openai.com/, consulté le 15/03/2023 avec le prompt "Cite-moi les solutions principales pour la gestion des entités utilisateurs dans le cadre d'un service mail"
- [2] ChatGPT, https://chat.openai.com/, consulté le 15/03/2023 avec le prompt "Cite-moi les solutions principales pour le stockage des boites mails dans le cadre d'un service mail "
- [3] K. Lake, https://jumpcloud.com/fr/blog/difference-between-ldap-openldap-active-directory, 04/08/2022, consulté le 15/03/2023
- [4] ChatGPT, https://chat.openai.com/, consulté le 15/03/2023 avec le prompt "Comment est-il possible de déployer active directory dans un conteneur alors qu'il fonctionne sur l'OS Windows et non Linux ?"
- [5] Eni, https://www.editions-eni.fr/open/mediabook.aspx?idR=30dc1ab9d100d7e8d8b444e514276836, consulté le 15/03/2023 
- [6] Microsoft, https://www.microsoft.com/fr-be/microsoft-365/business-insights-ideas/resources/cloud-storage-vs-on-premises-servers, consulté le 15/03/2023
- [7] Wikipedia, https://en.wikipedia.org/wiki/Comparison_of_mail_servers, consulté le 15/03/2023
- [8] NetForChoice, https://www.netforchoice.com/blog/zimbra-for-small-business/,  consulté le 15/03/2023
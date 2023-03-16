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

**Gestion des entités utilisateurs :**
1. Base de données : les informations sur les utilisateurs et leurs comptes sont stockées dans une base de données.
2. Annuaire OpenLDAP : utilise le protocole LDAP et permet de centraliser la gestion des comptes utilisateurs et des groupes (open source).
3. Active Directory : service de gestion d'identité, permet également de centraliser la gestion des comptes utilisateurs et des groupes (propriétaire - Windows).
4. Services Cloud : les fonctionnalités de gestion d'utilisateurs et de groupe se retrouvent directement sur le service cloud (AWS par exemple).

**Stockage des boites mails :**


   - ### Justification du choix posé

   - ### Traduction du choix d'architecture en schéma réseau


## Choix des solutions logicielles

   - ### Détermination des critères de choix en regard des demandes du client

   - ### Identification des solutions possibles

   - ### Classification des solutions identifiées en regard des critères

   - ### Présentation du choix et justification de la solution sélectionnée


## Synthèse de la solution finale et de son architecture


## Bibliographie
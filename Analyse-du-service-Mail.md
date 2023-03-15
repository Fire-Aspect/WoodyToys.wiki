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
* Un serveur de messagerie pour héberger les comptes de messagerie électronique
* Une base de données pour stocker les informations relatives aux comptes de messagerie
* Compatibilité des différents clients de messagerie utilisés par les employés

Il faut donc : 
* Réserver le nom de domaine
* Choisir l'agencement physique sur le schéma réseau global de l'entreprise et configurer le serveur de messagerie --> Comment peut-on assurer la redondance pour la stabilité du service ?
* Créer les comptes de messagerie des employés
* Configurer les clients sur les postes de l'entreprise et assurer la compatibilité avec les clients des machines personnelles

## Identification des choix architecturaux à poser

   - ### Discussion des alternatives possibles

1. Architecture monolithique : il n'existe qu'un seul serveur qui gère tout le service mail et donc toutes ses fonctionnalités liées. La mise en place de ce fait en est simplifiée mais du à la centralisation de ce service sur un seul serveur, la maintenance (notamment en cas de panne) ainsi que l'éventuelle expansion de l'entreprise peut-être plus difficile à gérer.
2. Architecture client-serveur : dans cette architecture, le service de messagerie est divisé en deux parties. D'un côté le serveur de messagerie et de l'autre les clients de messageries (exemples : Outlook, Apple mail, etc...) qui se connectent au serveur afin de pouvoir envoyer ou recevoir des emails.
3. Architecture en nuage (cloud) : 
4. Architecture distribuée : 
5. Architecture hybride : 

   - ### Justification du choix posé

   - ### Traduction du choix d'architecture en schéma réseau


## Choix des solutions logicielles

   - ### Détermination des critères de choix en regard des demandes du client

   - ### Identification des solutions possibles

   - ### Classification des solutions identifiées en regard des critères

   - ### Présentation du choix et justification de la solution sélectionnée


## Synthèse de la solution finale et de son architecture


## Bibliographie
## DNS

## SOA

## Service Mail

### Dockerfile

![image](https://github.com/Fire-Aspect/WoodyToys/assets/95857346/d1847505-95b2-474c-a48f-f2613fc68328)


Explication 

Ce Dockerfile crée une image qui est construite à partir de la dernière version d'Ubuntu. Ensuite, la variable d'environnement DEBIAN_FRONTEND est définie sur "noninteractive" pour éviter toute interaction utilisateur lors de l'installation des paquets. Les référentiels de paquets sont mis à jour, garantissant l'utilisation des versions les plus récentes.

Ensuite, Postfix est installé sans les paquets recommandés pour réduire la taille finale de l'image. Deux utilisateurs, "user1" et "user2", sont ajoutés, chacun ayant un répertoire personnel. Cela permet de configurer des comptes de messagerie distincts pour les utilisateurs.

Le fichier de configuration "main.cf" est copié dans le répertoire "/etc/postfix/" de l'image. Ce fichier est essentiel car il contient les paramètres de configuration spécifiques à Postfix, tels que les domaines acceptés et les restrictions de relais.

### Organisation des fichiers 

#### main.cf

![image](https://github.com/Fire-Aspect/WoodyToys/assets/95857346/58270a9c-fb6f-471b-a014-f71b365acee5)

Explication 


#### dovecot.conf

### Maintenance mail

#### L'ajout d'un nouveau compte

#### La mise à jour

#### TroubleShooting

#### Les erreurs fréquentes



## Service web

## DB

### Dockerfile

![image](https://github.com/Fire-Aspect/WoodyToys/assets/95857346/34d0b94d-1254-49c2-99a4-11e56cf1ee27)

Explication

## Cloud
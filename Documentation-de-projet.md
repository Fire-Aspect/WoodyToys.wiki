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

Le fichier de configuration contient les paramètres nécessaires pour configurer le serveur de messagerie Postfix. Tout d'abord, nous définissons l'identité du serveur en spécifiant le nom d'hôte "mail.woodytoys.lan" et le domaine "woodytoys.lan". Cela permet au serveur de se présenter correctement lors des échanges de courrier électronique.

Ensuite, nous définissons "myorigin" comme le domaine d'origine pour les e-mails sortants, qui est défini sur la valeur de "mydomain". Cela garantit que les e-mails sortants auront une adresse source appropriée.

Nous spécifions également les destinations pour lesquelles le serveur acceptera les livraisons de courrier local. Cela inclut le nom d'hôte du serveur lui-même, les noms d'hôte localhost et le domaine "woodytoys.lan". Les e-mails destinés à ces destinations seront acceptés et traités localement.

Le paramètre "smtpd_banner" définit la bannière SMTP affichée lors de la connexion au serveur. Elle est configurée pour afficher le nom d'hôte du serveur, suivi de "ESMTP" et du nom du logiciel de messagerie.

Nous spécifions également les réseaux autorisés à se connecter au serveur SMTP à travers le paramètre "mynetworks". Dans notre configuration, les adresses IP de la plage 192.168.3.0/24, la boucle locale 127.0.0.0/8 et l'adresse IPv6 "::1" sont autorisées à se connecter.

Le paramètre "smtpd_relay_restrictions" indique les restrictions de relais pour les connexions SMTP entrantes. Dans notre cas, nous autorisons les connexions en provenance des réseaux spécifiés dans "mynetworks", et nous rejetons toutes les autres connexions.

Enfin, nous configurons le fichier de journalisation pour enregistrer les activités du serveur de messagerie dans "/var/log/postfix.log". 

#### dovecot.conf

Le service POP-IMAP tournant sous Dovecot, la configuration de ce service fera via le fichier dovecot.conf et se trouvant dans le répertoire /etc/dovecot.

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
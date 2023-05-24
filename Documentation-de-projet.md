## DNS

## SOA

options {
    directory "/var/cache/bind";
	
	allow-query {
		127.0.0.1/32;
		192.168.3.0/24;
	};
    allow-recursion { none; };
	recursion no;

    // Configure the IPs to listen on here.
    listen-on port 53 {any;};
    listen-on-v6 { none; };
    #pid-file "/var/run/named/named.pid";
    allow-transfer { none; };
	
};
zone "." IN {
    type hint;
    file "/usr/share/dns/root.hints";
};
zone "127.in-addr.arpa" IN {
        type master;
        file "db.127";
    allow-update { none; };
        notify no;
};
zone "localhost" IN {
    type master;
    file "db.local";
    allow-update { none; };
    notify no;
};
zone "woodytoys.lan" IN {
    type master;
	file "/etc/bind/woodytoys.lan";
	allow-update { none; };
    notify no;
};

zone "3.168.192.in-addr.arpa" IN {
    type master;
	file "/etc/bind/db.192.168.3.0";
	allow-update { none; };
	notify no;
};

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

Dans le container user il faut taper : adduser "nom" et définir un mot de passe et fournir d'autres informations requises pour le nouvel utilisateur.

#### La mise à jour

- Il faut effectuer une sauvegarde du fichier de configuration principal de Postfix, "main.cf", situé dans le répertoire "/etc/postfix". Il est également recommandé de sauvegarder tout le répertoire de configuration de Postfix pour une plus grande sécurité et apres il faut désinstaller et installer postfix.

#### TroubleShooting

 il faut accéder aux logs de conteneur et  consulter les logs et identifier d'éventuelles erreurs ou problèmes .


#### Les erreurs fréquentes
- les conflits liés à l'utilisation des mêmes noms d'utilisateur et mots de passe .

Solution : mettre des noms d'utilisateur et des mots de passe différents , en veillant à ce qu'ils respectent les exigences de sécurité.



## Service web

## DB

### Dockerfile

![image](https://github.com/Fire-Aspect/WoodyToys/assets/95857346/c1f83fe5-ddd6-4d29-8008-c671bd1f0f44)


Explication

Ce Dockerfile utilise l'image MySQL pour créer un conteneur Docker contenant un serveur de base de données MySQL. Voici un paragraphe explicatif que vous pouvez présenter à votre professeur :

Ce Dockerfile est utilisé pour créer une image Docker contenant un serveur de base de données MySQL 8.0. L'image de base "mysql" est utilisée, ce qui garantit que nous utilisons une version stable et prête à l'emploi du serveur MySQL.

Nous définissons ensuite plusieurs variables d'environnement pour configurer l'instance MySQL dans le conteneur. La variable "MYSQL_USER" définit le nom d'utilisateur pour l'accès à la base de données, tandis que "MYSQL_PASSWORD" définit le mot de passe correspondant.

La variable "MYSQL_ROOT_PASSWORD" est utilisée pour définir le mot de passe de l'utilisateur root, qui dispose de tous les privilèges sur le serveur MySQL.

De plus, nous définissons la variable "MYSQL_DATABASE" pour créer une nouvelle base de données avec le nom spécifié.

Enfin, nous exposons le port 1527, en utilisant la commande "EXPOSE". Cela permet aux autres conteneurs ou applications d'accéder au serveur MySQL.

## Cloud
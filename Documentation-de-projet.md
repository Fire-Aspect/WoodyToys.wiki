## DNS

### Ajout d'une zone dans le fichier de configuration :

IL faut accéder au fichier de configuration du résolveur et ajouter la directive "zone" pour définir la zone. Cette directive doit spécifier le nom de la zone ("woodytoys.lan"), le type de requête (par exemple, "type forward") et les serveurs forwarders qui seront utilisés pour résoudre les requêtes DNS pour cette zone.

![image](https://github.com/Fire-Aspect/WoodyToys/assets/95857346/8ad8fd11-7ec8-412b-82ee-ae56500b8c15)

Explication

"woodytoys.lab" est le nom de la zone, "type forward" indique que les requêtes DNS pour cette zone seront acheminées vers d'autres serveurs, et "forwarders { 192.168.3.5; }" spécifie l'adresse IP du serveur forwarder à utiliser. La directive "forward only" indique que le résolveur DNS doit uniquement effectuer des requêtes de résolution DNS et ne pas agir en tant que serveur d'autorité pour cette zone.


### Ajout d'une zone dans le fichier de configuration :

## SOA

![image](https://github.com/Fire-Aspect/WoodyToys/assets/95857346/98fb9cf0-1c84-4077-a86f-a4768417e3ce) 

Explication: 

ce Dockerfile crée une image personnalisée contenant les fichiers de configuration spécifiés et lance un conteneur Bind9 avec ces configurations préchargées. 

### Ajout d'une zone dans le fichier de configuration :

1. Pour ajouter une zone dans le fichier de configuration du SOA il faut ajouter la directive "zone" pour définir la zone. Cette directive doit spécifier le nom de la zone ("woodytoys.lan"), suivie du type "master" pour indiquer que ce serveur DNS est l'autorité principale pour cette zone. Par exemple :

![image](https://github.com/Fire-Aspect/WoodyToys/assets/95857346/b6694349-fed4-40db-bbf9-3bd1f96bd398)

Dans cet exemple, "woodytoys.lan" est le nom de la zone qu'on souhaite ajouter, et "type master" indique que ce serveur est l'autorité principale pour la zone. La directive "file" spécifie le chemin du fichier de zone qui contiendra les enregistrements spécifiques à cette zone.

2. Et apres on crée un fichier de zone pour "woodytoys.lan"

![image](https://github.com/Fire-Aspect/WoodyToys/assets/95857346/7c4870dc-29ab-4238-8517-c074759d27bd)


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

### Ajouter un site

![Dokerfile web publique](https://github.com/Fire-Aspect/WoodyToys/assets/93075494/2a78afd3-9e23-4ac2-ba9b-3808e3811f43)

- Pour chaque site nous créons un répertoire dans /usr/local/apache2/htdocs/ du nom du site. C'est ce qui va permettre à apache de voir les différents.

- Ensuite on copie le contenu des sites (html, css et autre ressources) dans leurs répertoires respectif dans htdocs. Le contenu d'un site se trouve dans  un directory dans le répertoire "publique" du projet avec ses ressources , comme site_www ci dessous : 

![Répertoire publique](https://github.com/Fire-Aspect/WoodyToys/assets/93075494/5060acc8-6824-4f59-ac2e-5ebaf7703298)

- Par après nous allons rajouter notre nouveau site "exemple" dans le fichier httpd.conf avec cette structure : 

![conf pour rajouter site](https://github.com/Fire-Aspect/WoodyToys/assets/93075494/15d1ccba-aa2d-4755-b19d-4dfbb180d81c)


- La dernière étape est de renseigner le site dans notre SOA pour le rendre accessible de l'extérieur.
On doit juste rajouter un record A avec cette structure : 

exemple IN A 15.188.20.120

### Maintenance

- Si l'on veut mettre à jour un site : 
  . D'abord s'assurer qu'il fonctionne bien et passe tout les test nécessaires 
  . Ensuite on peut mettre les changements dans le répertoire publique du site et redémarrer le container 
    web publique.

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
Il faut d'abord aller dans le panel de connexion AWS et cliquer sur "Connect"
![image](https://github.com/Fire-Aspect/WoodyToys/assets/92795126/8da0d2ad-9b19-4b02-a805-6f5b7fccb7f3)

Il y a moyen de se connecter directement ici:

![image](https://github.com/Fire-Aspect/WoodyToys/assets/92795126/ee310cb5-4799-419d-bd62-d941855e6cd8)

Une autre manière de se connecter c'est via SSH, Il faudra d'abord aller dans les options de sécurité dans le panel AWS, cliquer sur 'Key Pairs'

![image](https://github.com/Fire-Aspect/WoodyToys/assets/92795126/19b9e243-cfad-4909-87ef-f84a92a38b43)

Et puis créer une nouvelle clé avec le bouton 'Create Key Pair'

![image](https://github.com/Fire-Aspect/WoodyToys/assets/92795126/e62d3877-55af-4122-97a6-bf2f4c80d94a)

On rempli les informations pour la clé, et on choisi le format .pem (Le format pour se connecter via SSH)

![image](https://github.com/Fire-Aspect/WoodyToys/assets/92795126/c4aceae5-050b-46a5-9a82-3ef22a5224c0)


Avec la nouvelle clé créée on peut revenir sur l'instance EC2, cliquer encore une fois sur 'Connecter' et dans cette page il faut cliquer sur 'SSH Client'.

![image](https://github.com/Fire-Aspect/WoodyToys/assets/92795126/286f1a10-696f-41bd-8f05-db69319ed898)

Amazon nous donne directement les étapes à suivre pour se connecter via Linux

Pour une connexion via Windows quand on télécharge la clé, on ouvre PowerShell dans l'emplacement où on a téléchargé la clé. Il faut modifier les permissions du fichier avec les commandes suivantes :

`icacls.exe Woodytoys.pem /reset`

`icacls.exe Woodytoys.pem /grant:r "$($env:username):(r)"`

`icacls.exe Woodytoys.pem /inheritance:r`


Finalement on utilise la même commande qu'Amazon nous a donné pour se connecter : 

`
ssh -i "Woodytoys.pem" ubuntu@ec2-15-188-20-120.eu-west-3.compute.amazonaws.com 
`

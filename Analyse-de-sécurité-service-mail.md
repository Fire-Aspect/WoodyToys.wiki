_Groupe_   | _Auteur_
---------- | ----------
2TM1-1     | Marwa Chennaoui


## Identification des biens à protéger 

- Données de l'utilisateur : Les données des utilisateurs doivent être protégées, car elles peuvent contenir des informations sensibles telles que des noms, des adresses e-mail, des mots de passe, des numéros de sécurité sociale, des informations financières, etc.

- Données de l'entreprise : Les données de l'entreprise telles que les plans stratégiques, les secrets commerciaux, les informations financières, les brevets, etc. doivent également être protégées.

- Le réseau : Le réseau qui héberge le service de messagerie électronique doit être protégé contre les attaques externes et internes. Les pare-feux, les outils de détection d'intrusion et les logiciels antivirus peuvent être utilisés pour protéger le réseau.

- Le serveur de messagerie : Le serveur de messagerie lui-même doit être protégé contre les attaques de déni de service, les piratages, les vulnérabilités logicielles, etc. Les mises à jour régulières et l'utilisation de logiciels de sécurité tels que les pare-feux, les logiciels antivirus, etc. sont importants pour la protection du serveur de messagerie.

- Les communications : Les communications entre le client et le serveur doivent être cryptées pour empêcher les interceptions de données. L'utilisation de protocoles tels que TLS (Transport Layer Security) est importante pour protéger les communications.

## Identification des menaces

- Phishing : Le phishing est un type d'attaque par courrier électronique qui vise à inciter le destinataire à fournir des informations sensibles ou à installer un logiciel malveillant. Les courriels de phishing semblent souvent provenir d'une source fiable, telle qu'une banque ou un site de médias sociaux. L'e-mail peut contenir un lien vers un faux site Web qui ressemble au vrai site, et le destinataire peut être invité à saisir ses identifiants de connexion ou d'autres informations sensibles.

- Spam : Les spams sont des messages non sollicités envoyés en masse. Ils sont souvent utilisés pour promouvoir des produits ou des services, et peuvent également servir à diffuser des logiciels malveillants. Les spams peuvent être ennuyeux et longs à gérer, mais ils peuvent aussi représenter un risque pour la sécurité.

- Logiciel Malveillant : Malware est un type de logiciel conçu pour endommager votre ordinateur ou voler vos informations. Les logiciels malveillants peuvent être transmis par des pièces jointes à des courriels, des liens ou des téléchargements. Une fois installé, le logiciel malveillant peut accéder à vos informations personnelles, enregistrer vos frappes au clavier ou même prendre le contrôle de votre ordinateur.

- Attaques de type "Man-in-the-Middle" : consistent à intercepter la communication entre deux parties pour voler des informations sensibles. Dans le contexte du courrier électronique, il peut s'agir d'intercepter des courriers électroniques et de voler des identifiants de connexion ou d'autres informations personnelles.

- Déni de service (DoS) : Les attaquants inondent le serveur de messagerie avec un grand nombre de demandes, ce qui provoque une surcharge et rend le service indisponible. 

## Classification des menaces en fonction du risque

Menace | Probabilité | Impact | Estimation du risque | Contre-mesure
-- | -- | -- | -- | --
Phishing | Moyen | Fort | Elevé | Les mécanismes SPF, DKIM et DMARC.
Spam | Faible | Moyen | Moyen | l'utilisation d'un filtre anti-spam.
Malware | Moyen | Fort |  Elevé | l'utilisation d'un logiciel anti-virus. 
Man-in-the-middle | Moyen | Fort | Elevé |   Le chiffrement des communications protocolaires via TLS.
Déni de service | Moyen | Fort | Elevé | un pare-feu.

## Identification des contre-mesures

- Phishing : La mise en place de SPF, DKIM et DMARC peut aider à protéger contre les attaques de phishing en renforçant l'authentification des e-mails provenant de votre domaine. Voici comment ces protocoles peuvent être utilisés ensemble pour une meilleure protection 

- Spam : Pour éviter le spam, il faut utiliser un filtre anti-spam pour trier et supprimer automatiquement les messages indésirables. il faut être  prudent lorsque vous donnez votre adresse électronique en ligne, et évitez de cliquer sur des liens ou de télécharger des pièces jointes provenant de sources inconnues.

- Logiciel Malveillant : Pour éviter les logiciels malveillants, il faut ni télécharger ni ouvrir des pièces jointes provenant de sources inconnues. il faut Utiliser toujours un logiciel anti-virus .

- Attaques de type "Man-in-the-Middle" : Pour éviter les attaques de type man-in-the-middle, il faut Utiliser le cryptage pour protéger vos e-mails et Rechercher les courriels signés par un certificat numérique ou utilisant un cryptage de bout en bout.

- Déni de service (DoS) : 
Pour prévenir les attaques par déni de service, il faut devoir :

effectuer régulièrement les mises à jour de sécurité de vos logiciels,
paramétrer correctement votre pare-feu,
vérifier la complexité de vos mots de passe et les changer régulièrement
et vérifier que votre hébergeur est préparé pour faire face à ce type d’attaque.

## La mise en place des contre-mesures

### Le chiffrement TLs et le chiffrement de bout en bout 

![image](https://github.com/Fire-Aspect/WoodyToys/assets/95857346/749257a6-8ba1-44d6-a714-4bac89ff7235)

- Chiffrement TLS: 

Pour le chiffrement entre serveurs, TLS est utilisé entre la couche transport et la couche applicative, et permet donc de chiffrer aussi bien le SMTP que le POP ou l'IMAP.  Comme la cryptographie asymétrique est utilisée, il faut garantir l'authenticité des clés publiques utilisées dans ces transferts.  Des certificats TLS seront donc nécessaires pour chaque serveur.  Ces derniers peuvent être obtenus auprès d'une autorité de certification, comme dans le cas du Web.  
Lors de l'utilisation de TLS, les services utilisent des ports TCP différents des ports non sécurisés, comme mentionné dans le tableau ci-dessous :
<html>
<body>
<!--StartFragment-->

Service | Port TCP par défaut | Port sécurisé
-- | -- | --
SMTP | 25 | 587 (= port utilisé pour la soumission des emails au MSA)
IMAP | 143 | 993
POP3 | 110 | 995

<!--EndFragment-->
</body>
</html>

- chiffrement de bout en bout :
 La contre-mesure adéquate contre les menaces pesant sur la confidentialité est le chiffrement des communications et/ou des emails.   Le chiffrement des communications protocolaires (SMTP, IMAP, POP), via TLS, permet de s'assurer qu'un message ne sera pas lu lors du transfert entre deux agents.  Par contre, les communications étant déchiffrées à chaque étape de la transmission, ce chiffrement ne garantit pas la confidentialité du message au niveau du serveur.  
Pour garantir cela, une seconde couche de chiffrement peut être utilisée, au niveau des postes clients.  Il s'agit cette fois d'un chiffrement de bout en bout : l'émetteur chiffre le contenu de l'email, qui est donc indéchiffrable lors du transfert d'agent en agent.  Le destinataire effectue alors le déchiffrement et peut prendre connaissance du message.  Les mécanismes S-MIME et PGP sont deux solutions permettant de réaliser ce chiffrement de bout en bout.  

### DMARC, SPF et DKIM

- Le cadre Sender Policy Framework (SPF) permet à un domaine de spécifier les serveurs autorisés à envoyer des e-mails en répertoriant leurs adresses IP. Cela aide les serveurs de messagerie à vérifier si un e-mail provient réellement du domaine d'expédition.
Exemple : un Email expédié par marie.exemple@gmx.com ne peut être envoyé que par l’intermédiaire de l’une des adresses IP suivantes : 213.165.64.0, 74.208.5.64, 74.208.122.0, 212.227.126.128, 212.227.15.0, 212.227.17.0, 74.208.4.192, 82.165.159.0, 217.72.207.0. Ces adresses IP sont donc répertoriées dans le SPF record du domaine gmx.com. Le serveur de messagerie du destinataire peut maintenant vérifier si l’adresse IP qu’il lit dans l’en-tête de l’Email figure ou non sur cette liste.

- DomainKeys Identified Mail (DKIM) permet au propriétaire d'un domaine de signer les e-mails sortants avec une clé privée, et les serveurs de messagerie peuvent vérifier cette signature en utilisant la clé publique correspondante. Cela confirme l'authenticité de l'e-mail et permet de détecter toute altération ou falsification.

![image](https://github.com/Fire-Aspect/WoodyToys/assets/95857346/934c6e73-c3b5-4310-aa7d-2de8ba359e41)

- Le système DMARC (Domain-based Message Authentication Reporting and Conformance) complète SPF et DKIM en fournissant des instructions aux serveurs de messagerie récepteurs sur la manière de traiter les e-mails qui ne répondent pas aux critères SPF ou DKIM. Il permet également de recevoir des rapports sur les e-mails qui passent ou échouent à ces contrôles.


## Documentation des risques résiduels

- Fuites de données : les employés peuvent accidentellement ou intentionnellement divulguer des informations sensibles par courrier électronique, telles que des informations de compte, des mots de passe et des informations financières. Ces fuites peuvent entraîner des pertes financières importantes pour l'organisation, ainsi que des atteintes à la réputation.

- Risques de faille de sécurité : les services de messagerie électronique sont vulnérables aux failles de sécurité qui peuvent être exploitées pour accéder à des informations sensibles. Les risques de faille de sécurité peuvent être réduits en utilisant des pratiques de sécurité robustes telles que l'authentification à deux facteurs, l'utilisation de mots de passe forts, et en mettant à jour régulièrement les logiciels et les systèmes.

- Vulnérabilités de la plateforme : les plates-formes de messagerie électronique peuvent être sujettes à des vulnérabilités, telles que des failles de sécurité, des erreurs de configuration et des bugs. Ces vulnérabilités peuvent être exploitées pour compromettre la sécurité du système et accéder à des informations sensibles.

## Maintenance
- Mises à jour régulières : il faut assurer de maintenir à jour tous les composants du serveur de messagerie, y compris le système d'exploitation, le logiciel de messagerie lui-même et les applications tierces utilisées.

- Surveillance continue : il faut Utilise des outils de surveillance pour suivre les performances du serveur de messagerie, la disponibilité du service, la consommation des ressources, les files d'attente, etc. Cela permet de détecter rapidement les problèmes potentiels et de les résoudre avant qu'ils n'affectent les utilisateurs.

- Sécurité renforcée : il faut  Mettre en œuvre des mesures de sécurité robustes pour protéger le service de messagerie contre les menaces. Cela peut inclure l'utilisation de certificats SSL/TLS pour le cryptage des communications, la configuration de politiques de sécurité strictes, la mise en place de filtres anti-spam et anti-malware, et la sensibilisation des utilisateurs aux meilleures pratiques de sécurité.

## Bibliographie
- Comprendre les différents types de menaces pour la sécurité du courrier électronique et comment les éviter : https://powerdmarc.com/fr/different-types-of-email-security-threats/amp/ 

- V.VAN DEN SCHRIECK Synthèse et références pour la théorie '6. Mail : Déploiement et sécurisation' : https://moodle.ephec.be/mod/book/view.php?id=335557&chapterid=77114

- déni de service (DDoS) : https://www.economie.gouv.fr/entreprises/attaque-par-deni-service-ddos

- Comprendre et utiliser un SPF record : https://www.ionos.fr/digitalguide/email/securite-email/quest-ce-quun-spf-record/

- Que sont DMARC, DKIM et SPF ? : https://www.cloudflare.com/fr-fr/learning/email-security/dmarc-dkim-spf/


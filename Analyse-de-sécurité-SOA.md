Auteur: Carlos Iglesias 2TM1
## Identification des biens à protéger 
***

#### Enregistrements SOA :
- Les enregistrements SOA eux-mêmes sont un bien précieux. Ils contiennent des informations essentielles pour le fonctionnement de la zone DNS, comme le serveur DNS principal, le contact administratif, et les paramètres de rafraîchissement, de réessai et d'expiration. 
Si ces enregistrements sont modifiés de manière non autorisée, cela pourrait causer des problèmes de fonctionnement du DNS.

#### Données de trafic : 
- Les données qui transitent par le système DNS sont également un bien à protéger. Cela peut inclure des informations sensibles qui pourraient être interceptées ou modifiées.

#### Infrastructure :
- L'infrastructure sur laquelle fonctionne le système DNS/SOA, comme les serveurs DNS, est également un bien précieux. Si cette infrastructure est compromise, cela pourrait causer des problèmes de disponibilité du DNS/SOA.

#### Informations d'identification : 
- Si des informations d'identification sont utilisées pour administrer le système DNS/SOA ou pour accéder à des services spécifiques, ces informations sont également des biens précieux qui doivent être protégés.


## Identification des menaces

#### Accès non autorisé ou modification de l'enregistrement SOA :
L'accès non autorisé à l'enregistrement SOA peut entraîner des modifications indésirables de ses paramètres essentiels tels que le serveur DNS principal, le contact administratif, et les paramètres de rafraîchissement, de réessai et d'expiration. 

Les individus malveillants pourraient altérer ces informations vitales, ce qui perturberait le fonctionnement du DNS et pourrait rediriger le trafic vers des serveurs DNS malveillants. 

Pour atténuer cette menace, il est essentiel de mettre en place des mesures de sécurité robustes telles que des mots de passe forts, des politiques d'accès strictes et une surveillance régulière des activités liées à l'enregistrement SOA.

#### Vol ou utilisation abusive des informations d'identification de l'enregistrement SOA :
Les informations d'identification de l'enregistrement SOA, qui permettent d'accéder et de modifier ses paramètres, peuvent être ciblées par des individus malveillants. 
Le vol ou l'utilisation abusive de ces informations peut entraîner des accès non autorisés aux paramètres de configuration DNS, des modifications indésirables de la zone DNS et une atteinte à l'intégrité des enregistrements SOA. 

Pour atténuer cette menace, il est recommandé de mettre en place des politiques de gestion des identités et des accès (IAM) solides, d'utiliser des méthodes d'authentification forte comme l'authentification à deux facteurs, et de réviser régulièrement les autorisations accordées pour éviter les abus.

#### Exploitation de vulnérabilités logicielles dans l'enregistrement SOA :
Les vulnérabilités logicielles présentes dans l'enregistrement SOA peuvent être exploitées par des individus malveillants pour compromettre sa sécurité. Ces vulnérabilités pourraient être utilisées pour exposer le système à des attaques, perturber le fonctionnement du DNS ou compromettre l'intégrité de la zone DNS. 

Afin de réduire cette menace, il est essentiel de maintenir à jour le logiciel de gestion de la zone DNS et de l'enregistrement SOA en appliquant les derniers correctifs de sécurité. De plus, il est recommandé d'effectuer régulièrement des analyses de vulnérabilités et des tests de sécurité pour identifier et remédier aux failles potentielles.

#### Perte ou corruption de l'enregistrement SOA :
L'enregistrement SOA peut être sujet à des pertes ou des corruptions en raison d'erreurs humaines, de pannes matérielles ou de catastrophes naturelles. Ces incidents pourraient entraîner une perturbation du fonctionnement du DNS, une perte de contrôle sur la zone DNS et nécessiter une restauration ou une reconstruction de l'enregistrement SOA. 

Pour atténuer cette menace, il est essentiel de mettre en place des stratégies de sauvegarde régulières de l'enregistrement SOA et de la zone DNS, en suivant les meilleures pratiques de sauvegarde et de restauration. Les sauvegardes doivent être stockées dans des emplacements sécurisés, distincts du système DNS principal, afin de prévenir toute perte de données en cas d'incident. 
Il est également recommandé de mettre en place des mécanismes de surveillance pour détecter les éventuelles modifications non autorisées de l'enregistrement SOA ou de la zone DNS, et d'établir des procédures documentées pour restaurer l'enregistrement SOA à partir des sauvegardes en cas de besoin.

## Classification des menaces en fonction du risque

#### Accès non autorisé ou modification de l'enregistrement SOA

- Risque : Élevé
- Impact potentiel : Perturbation du fonctionnement du DNS, corruption des informations de base de la zone, redirection du trafic vers des serveurs DNS malveillants.

#### Vol ou utilisation abusive des informations d'identification de l'enregistrement SOA

- Risque : Modéré à élevé
- Impact potentiel : Accès non autorisé aux paramètres de configuration DNS, possibilité de modification non autorisée de la zone DNS, atteinte à l'intégrité des enregistrements SOA.

#### Exploitation de vulnérabilités logicielles dans l'enregistrement SOA

- Risque : Modéré
- Impact potentiel : Exposition aux attaques, perturbation du fonctionnement du DNS, possibilité de compromettre l'intégrité de la zone DNS.

#### Perte ou corruption de l'enregistrement SOA

- Risque : Modéré
- Impact potentiel : Perturbation du fonctionnement du DNS, perte de contrôle sur la zone DNS, nécessité de restaurer ou reconstruire l'enregistrement SOA.

| Classification des menaces en fonction du risque |
| Risque | Impact potentiel |
|--------|-----------------|
| **Accès non autorisé ou modification de l'enregistrement SOA** | Élevé | Perturbation du fonctionnement du DNS, corruption des informations de base de la zone, redirection du trafic vers des serveurs DNS malveillants. |
| **Vol ou utilisation abusive des informations d'identification de l'enregistrement SOA** | Modéré à élevé | Accès non autorisé aux paramètres de configuration DNS, possibilité de modification non autorisée de la zone DNS, atteinte à l'intégrité des enregistrements SOA. |
| **Exploitation de vulnérabilités logicielles dans l'enregistrement SOA** | Modéré | Exposition aux attaques, perturbation du fonctionnement du DNS, possibilité de compromettre l'intégrité de la zone DNS. |
| **Perte ou corruption de l'enregistrement SOA** | Modéré | Perturbation du fonctionnement du DNS, perte de contrôle sur la zone DNS, nécessité de restaurer ou reconstruire l'enregistrement SOA. |


## Identification des contre-mesures

#### Accès non autorisé ou modification de l'enregistrement SOA

- Utiliser des mesures de sécurité robustes pour protéger les informations d'identification de l'enregistrement SOA, telles que des mots de passe forts et des politiques d'accès strictes.
- Limiter les privilèges d'accès aux personnes autorisées et mettez en place des mécanismes de contrôle d'accès.
- Surveiller et analyser les logs d'activité pour détecter les tentatives d'accès non autorisé ou de modification de l'enregistrement SOA.
- Mettre en œuvre des mécanismes de surveillance de l'intégrité des enregistrements SOA pour détecter les modifications non autorisées.

#### Vol ou utilisation abusive des informations d'identification de l'enregistrement SOA

- Mettre en place des politiques de gestion des identités et des accès (IAM) solides pour contrôler l'accès aux informations d'identification de l'enregistrement SOA.
- Utiliser des méthodes d'authentification forte, telles que l'authentification à deux facteurs, pour protéger les informations d'identification.
- Réviser régulièrement les autorisations et révoquer les accès non nécessaires.
- Surveiller les activités liées à l'enregistrement SOA et détecter les comportements suspects ou anormaux.

#### Exploitation de vulnérabilités logicielles dans l'enregistrement SOA

- Maintenir le logiciel de gestion de la zone DNS et de l'enregistrement SOA à jour avec les derniers correctifs de sécurité.
- Effectuer régulièrement des analyses de vulnérabilités et des tests de sécurité pour identifier et remédier aux faiblesses potentielles.
-Mettre en place des mécanismes de surveillance des vulnérabilités pour être informé des nouvelles menaces ou des correctifs disponibles.

#### Perte ou corruption de l'enregistrement SOA

- Effectuer des sauvegardes régulières de l'enregistrement SOA et de la zone DNS, en suivant les meilleures pratiques de sauvegarde et de restauration.
- Stocker les sauvegardes dans des emplacements sécurisés, distincts du système DNS principal.
- Mettre en place des mécanismes de surveillance pour détecter les éventuelles modifications non autorisées de l'enregistrement SOA ou de la zone DNS.
- Etablir des procédures de restauration documentées et testerrégulièrement la restauration à partir des sauvegardes pour garantir leur efficacité.

## La mise en place des contre-mesures

#### Accès non autorisé ou modification de l'enregistrement SOA :

- Mettre en place des mesures de sécurité appropriées, telles que créer des mots de passe forts et définir des politiques d'accès strictes pour protéger les informations d'identification de l'enregistrement SOA.
- Limiter l'accès aux informations d'identification de l'enregistrement SOA aux personnes autorisées en utilisant des contrôles d'accès basés sur les rôles et les responsabilités.
- Surveiller et analyser les journaux d'activité afin de détecter les tentatives d'accès non autorisé ou de modification de l'enregistrement SOA.
- Mettre en œuvre des mécanismes de surveillance de l'intégrité des enregistrements SOA pour détecter les modifications non autorisées et prévenir les atteintes à l'intégrité du système DNS.

#### Vol ou utilisation abusive des informations d'identification de l'enregistrement SOA :

- Établir des politiques de gestion des identités et des accès (IAM) solides pour contrôler l'accès aux informations d'identification de l'enregistrement SOA.
- Utiliser des méthodes d'authentification forte, telles que l'authentification à deux facteurs, pour protéger les informations d'identification.
Réviser régulièrement les autorisations accordées et révoquer les accès non nécessaires pour éviter les utilisations abusives.
- Utiliser des outils de gestion des identités et des accès pour automatiser les processus de revue et de révocation des autorisations afin de maintenir un contrôle strict sur les informations d'identification.

#### Exploitation de vulnérabilités logicielles dans l'enregistrement SOA :

- Maintenir à jour le logiciel de gestion de la zone DNS et de l'enregistrement SOA en installant les derniers correctifs de sécurité.
- Effectuer régulièrement des analyses de vulnérabilités et des tests de sécurité pour identifier et remédier aux faiblesses potentielles du système.
- Mettre en place des mécanismes de surveillance des vulnérabilités pour être informé des nouvelles menaces ou des correctifs disponibles, afin de prendre des mesures appropriées pour sécuriser l'enregistrement SOA.

#### Perte ou corruption de l'enregistrement SOA :

- Effectuer régulièrement des sauvegardes de l'enregistrement SOA et de la zone DNS en suivant les meilleures pratiques de sauvegarde et de restauration.
- Stocker les sauvegardes dans des emplacements sécurisés et distincts du système DNS principal pour éviter les pertes de données en cas d'incident.
- Mettre en place des mécanismes de surveillance pour détecter les éventuelles modifications non autorisées de l'enregistrement SOA ou de la zone DNS.
- Établir des procédures de restaration documentées décrivant les étapes nécessaires pour restaurer l'enregistrement SOA à partir des sauvegardes.
- Tester régulièrement la restauration à partir des sauvegardes afin de s'assurer de l'efficacité et de la fiabilité des procédures de récupération.

## Documentation des risques résiduels

#### Défauts de conception ou de configuration :

- Malgré la mise en place de contre-mesures, des défauts de conception ou de configuration dans l'enregistrement SOA peuvent subsister, créant des vulnérabilités potentielles.
##### Impact:
- Ces défauts pourraient être exploités par des attaquants pour compromettre la sécurité de l'enregistrement SOA et du système DNS.

#### Erreurs humaines :

- Les erreurs humaines, telles que des erreurs de configuration ou de manipulation de l'enregistrement SOA, peuvent toujours se produire malgré les contre-mesures mises en place.
##### Impact:
- Les erreurs humaines peuvent entraîner des dysfonctionnements, des incohérences ou des pertes de données dans l'enregistrement SOA, ce qui pourrait affecter la stabilité et l'intégrité du système DNS.

#### Menaces émergentes :

- Les nouvelles menaces et les attaques émergentes qui n'ont pas été prises en compte dans l'analyse initiale des menaces pourraient survenir.
##### Impact:
- Ces menaces émergentes pourraient exploiter des vulnérabilités inconnues ou profiter de nouvelles techniques d'attaque pour compromettre la sécurité de l'enregistrement SOA.

#### Dépendances externes :

- Des dépendances externes telles que des fournisseurs de services DNS tiers ou des services cloud peuvent présenter des risques supplémentaires qui ne sont pas entièrement contrôlés par l'organisation.
##### Impact: 
- Les vulnérabilités ou les défaillances au niveau des dépendances externes pourraient affecter la disponibilité, la confidentialité ou l'intégrité de l'enregistrement SOA et du système DNS.

#### Évolution des technologies et des standards :

- L'évolution des technologies et des normes dans le domaine du DNS peut introduire de nouveaux défis et risques de sécurité qui n'ont pas été envisagés lors de l'analyse initiale.
##### Impact: 
- Les changements technologiques et les nouveaux standards pourraient exposer l'enregistrement SOA à de nouvelles vulnérabilités ou à des incompatibilités potentielles.

## Bibliographie
- Domain Name Services (DNS) Risk Assessment | CISA. (2021, April 23). Cybersecurity and Infrastructure Security Agency CISA. https://www.cisa.gov/resources-tools/resources/domain-name-services-dns-risk-assessment

- Liu, D., & Duan, R. (2021, September 16). Dangling Domains: Security Threats, Detection and Prevalence. Unit 42. https://unit42.paloaltonetworks.com/dangling-domains/

- Chen, Z. (2021, August 31). DNS Rebinding Attack: How Malicious Websites Exploit Private Networks. Unit 42. https://unit42.paloaltonetworks.com/dns-rebinding/

- Taylor, R. (2023). Four major DNS attack types and how to mitigate them. BlueCat Networks. https://bluecatnetworks.com/blog/four-major-dns-attack-types-and-how-to-mitigate-them/

- Violino, B. (2022, March 3). The 5 big DNS attacks and how to mitigate them. Network World. https://www.networkworld.com/article/3409719/worst-dns-attacks-and-how-to-mitigate-them.html

- Does the Time-To-Live (TTL) value of DNS records have any security implications? (n.d.). Information Security Stack Exchange. https://security.stackexchange.com/questions/261312/does-the-time-to-live-ttl-value-of-dns-records-have-any-security-implications

- Mohan, R. (2011). Five DNS Threats You Should Protect Against. SecurityWeek. https://www.securityweek.com/five-dns-threats-you-should-protect-against/

- Ali, Z. (2020, March 11). Most Threatening DNS Security Risks And How To Avoid Them. HackRead | Latest Cybersecurity and Hacking News Site. https://www.hackread.com/most-threatening-dns-security-risks-how-to-avoid-them/

- DNSSEC – What Is It and Why Is It Important? - ICANN. (2019, March 5). https://www.icann.org/resources/pages/dnssec-what-is-it-why-important-2019-03-05-en

- Configuring DNSSEC for a domain - Amazon Route 53. (n.d.). https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/domain-configure-dnssec.html

- DNS Security: A Complete Guide to Managing DNSSEC. (n.d.). Authentic Web. https://authenticweb.com/guides/a-complete-guide-to-managing-dnssec/

- Constantin, L. (2020, July 30). DNSSEC explained: Why you might want to implement it on your domain. CSO Online. https://www.csoonline.com/article/3569277/dnssec-explained-why-you-might-want-to-implement-it-on-your-domain.html

- OpenAI. (2023). ChatGPT (Feb 13 version) [Large language model]. https://chat.openai.com
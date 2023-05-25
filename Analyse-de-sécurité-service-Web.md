Fait par Antoine Moens Pennewaert

## Identification des biens à protéger 
*** 

### Les sites web : 
- Nos sites web tant publique qu'interne sont des services cruciaux pour l'entreprise, il en va du fonctionnement de la boite. L'indisponibilité des services web empêcherait la prise de commandes.

### La base de donnée : 
- Notre base de donnée peut posséder des données sensibles sur nos clients. Une atteinte à l'intégriter de ces données ou le vol de celles-ci serrait un gros dommage. 

## Identification des menaces
***

### Mauvais contrôle d'accès : 
- Le contrôle d'accès applique une politique telle que les utilisateurs ne peuvent pas agir en dehors de leurs autorisations prévues. Les défaillances entraînent généralement la divulgation non autorisée d'informations, la modification ou la destruction de toutes les données ou l'exécution d'une fonction commerciale en dehors des limites de l'utilisateur.

### Failles cryptographique : 
- Les défaillances liées à la cryptographie qui entraînent souvent l'exposition de données sensibles ou la compromission du système.

### Mauvaise configuration de sécurité : 
- Le non respect de bonnes pratiques comme la séparation des zones, la défense en profondeur ou le "hardening" de serveur sont autant d'opportunité pour un attaquant de pénétrer dans l'infrastructure.  Cela concerne par exemple l'exposition de ports inutiles, la non application de patchs de sécurité, l'oubli de désactivation des comptes ou mots de passe par défaut, etc. 

### Manque de surveillance : 
- L'absence de logs ou de monitoring permet aux attaquants de passer plus facilement inaperçus, maximisant ainsi leurs possibilités d'exploitation.  Il est donc important de soigneusement configurer ces éléments. 

## Classification des menaces en fonction du risque
***

### Mauvais contrôle d'accès : 
- Impacte : Fort => peut potentiellement permettre d'acceder à toute la machines et données liées. 
- Probabilité : moyen
- Risque : fort

### Faille cryptographique : 
- Impacte : moyen => dans notre cas on ne travaille pas avec des données ultra sensible comme des transactions bancaires mais cela reste tout de même 
                     compromettant
- Probabilité : faible
- Risque : moyen 

### Mauvaise configuration de sécurité : 
- Impacte : fort => peut permettre de mettre à mal toute l'infrastructure.
- Probabilité : moyen
- Risque : fort

### Manque de surveillance : 
- Impacte : moyen => si l'on subit une attaque il est nécessaire de savoir la cause et la source. 
- Probabilité : moyen
- Risque : moyen

## Identification des contre-mesures
***

### Sécurisation des serveurs : 
- Mettre un maximum de composants à jour pour avoir les derniers patch de sécurité.

- Enlever toutes choses inutiles qui pourrait servir de point d'entrée / d'attaque.

### D'utiliser le principe du moindre privilège : 
- Configurer des comptes avec l'accès minimum nécessaire pour les différents éléments de l'infrastructure

### Avoir une architecture bien conçue et protégée : 
- Utilisation de zones isolées (DMZ, Trusted Zone)
- Filtrage du trafic par des pare-feux
- Surveillance du trafic et des logs des serveurs

### Mettre en place du chiffrement pour les échanges Web, via l'utilisation d'HTTPS et de certificats.

## La mise en place des contre-mesures
***
- Mise en place de l'HTTPS et son chiffrement asymétrique pour garantir l'authenticité et la confidentialité des échange HTTP.

- Mise à jour de tout logiciels et composants possible.

- Utilisation d'une DMZ avec le web public séparé de la DB.

- Par-feux de l'hebergeur cloud permet une première barrière de défense.

- Mise en place des logs.

- Mise en place d'un admin protéger par mot de passe.

## Documentation des risques résiduels
***
- Nous n'avons pas de par-feu entre les utilisateurs internes et le web interne, ce qui crée une faiblesse potentielle pour la DB car le web interne est 
  relié à elle.

- Nous allons mettre à jours ce que l'on peut maintenant, mais dans le futur il va falloir ou bien faire un système de mise à jour automatique, ou de 
  rappel manuel pour les faire. Ce qui peut laisser des fenêtres ou le service n'a pas le meilleur patch.


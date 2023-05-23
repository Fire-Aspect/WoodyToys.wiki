_Groupe_   | _Auteurs_
---------- | ----------
2TM1-1     | Désiré Saucez - Antoine Moens Pennewaert - Carlos Antonio Iglesias Garcia

## Schéma

![Woodytoys](https://github.com/Fire-Aspect/WoodyToys/assets/93075494/f0f3d5a3-e9f7-4292-9800-cbba692b092f)

## Description et motivation

Deux sous réseaux : - un interne
                    - un publique

Les requêtes externes passent d'abord par le par feu qu'utilise notre hébergeur avant d'arriver dans notre réseau. Après cela elle seront rédiger vers les services publiques demandés, elle ne peuvent pas acceder au réseau interne.
Les requêtes des utilisateurs internes qui veulent acceder à internet passe par le résolveur interne qui va envoyé la requête vers internet.

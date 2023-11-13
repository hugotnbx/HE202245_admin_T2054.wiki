# Introduction

**Modèle TCP/IP :** 
* Couche application
* Couche transport
* Couche internet
* Couche liaison de données

Lorsqu'un message est envoyé au niveau applicatif, il descend à travers les différentes couches du modèle. A chaque couche, le message est encapsulé avec un entête supplémentaire : 

* après ajout de l’entête transport, le message devient un segment
* après ajout de l’entête de la couche réseau, le segment devient un paquet
* après ajout de l’entête et du trailer de la couche liaison de données, le paquet devient une trame

Chaque fois que la trame est relayée d’un subnet à l’autre, les entêtes de la couche liaison de données changent. Par contre, les entêtes réseaux et transport ne sont pas modifiés avant d’arriver à l’hôte de destination. A ce moment, les entêtes sont successivement retirés par l’OS en remontant les couches, jusqu’à ce que l’application de destination reçoive le message qui lui est destiné.

# La couche transport

La couche transport repose sur la couche réseau. 

La couche réseau permet la communication (l'échange de données) entre deux machines situées sur des réseaux différents mais connectés.

La couche réseau est : 
* en mode datagramme 
* sans connexion
* non fiable

La couche transport utilise principalement 2 protocoles : 

1. TCP : 
* mode flux d'octets
* orienté connexion
* fiable

-> principalement utilisé pour tout les transferts qui ont besoin de fiabilité

2. UDP : 
* mode datagramme
* sans connexion
* non fiable

-> principalement utilisé pour les applications qui échangent des messages courts ou qui ont besoin de délais courts (UDP plus rapide que TCP)


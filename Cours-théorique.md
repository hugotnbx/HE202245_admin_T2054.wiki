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

**1. TCP :** 
* mode flux d'octets
* orienté connexion
* fiable

-> principalement utilisé pour tout les transferts qui ont besoin de fiabilité

**2. UDP :** 
* mode datagramme
* sans connexion
* non fiable

-> principalement utilisé pour les applications qui échangent des messages courts ou qui ont besoin de délais courts (UDP plus rapide que TCP)

## Multiplexage

Un flux de communication transport est identifié par : 
* adresse IP source
* adresse IP de destination
* port source
* port de destination
* protocole transport (TCP ou UDP)

Les numéros de ports TCP et UDP sont divisés en 3 catégories : 
1. les ports privilégiés (1 à 1023)
2. les ports réservés (1024 à 49151) -> pour les serveurs
3. les ports éphémères (49152 à 65535) -> pour les clients

## Le protocole UDP

**UDP** (**U**ser **D**atagram **P**rotocol) : 
* mode datagramme
* sans connexion
* non fiable (mais avec détection d'erreurs)

### Entête UDP

* Le port source (16 bits)
* Le port de destination (16 bits)
* La longueur du segment (16 bits) -> max 64ko
* Le checksum (16 bits) -> permet de s'assurer que les données n'ont pas été corrompues pendant la transmission
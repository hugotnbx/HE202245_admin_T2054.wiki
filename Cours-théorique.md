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

### Usages UDP

* **DNS** (**D**omain **N**ame **S**ystem) -> lorsque les messages échangés sont courts (peut aussi utilisé TCP)
* **NFS** (**N**etwork **F**ile **S**ystem) -> requêtes/réponses courtes
* **DHCP** -> requêtes/réponses courtes

## Le protocole TCP

**TCP** (**T**ransmission **C**ontrol **P**rotocol) 
* mode flux d'octets
* orienté connexion
* fiable (sans erreurs)

### Entête TCP

* Le port source (16 bits)
* Le port de destination (16 bits)
* Le numéro de séquence -> identifie le numéro du premier octet de données dans l'ensemble du flux de données transmis -> permet de reconstituer le flux de données et détecter les pertes chez le destinataire
* Le numéro d'accusé de réception -> permet au receveur d'annoncer à l'émetteur le numéro du prochain octet attendu -> permet de vérifier si toutes les données sont bien arrivées à destination
* Les flags : 
> flag ACK -> indique si le segment contient un numéro d’accusé de réception valide

> flag RST -> indique que la connexion doit être interrompue immédiatement

> flag SYN -> indique une demande d’ouverture de connexion

> flag FIN -> indique qu’un des interlocuteurs a terminé ses transferts et que la connexion peut être interrompue dans cette direction

* Le champ Window -> indique la quantité maximum d’octets qui peuvent être en transit sur le réseau à un moment donné (valeur du champ peut évoluer au cours de la transmission)
* Le checksum (16 bits) -> permet de s'assurer que les données n'ont pas été corrompues pendant la transmission

### Déroulement d'une session TCP

Une connexion TCP contient 3 phases : 
* l'ouverture de la connexion -> émetteur s'assure que le destinataire est disponible
* l'échange de données -> chacun peut envoyer des données
* la fermeture de la connexion -> chacun ferme son canal et toutes les données sont considérées comme transmises 

### Ouverture de connexion TCP

Tout d’abord, l’hôte qui souhaite établir la connexion (A) envoie un segment SYN contenant le premier numéro de séquence de la transmission dans cette direction.

Ensuite, le destinataire (B) envoie à son tour un segment, qui aura deux significations : 
* un flag ACK signalant que le segment contient l’accusé de réception du SYN reçu de A, validant la demande d’ouverture dans ce sens
* un flag SYN demandant l’ouverture de l’autre direction de transmission (de B vers A). Ce segment contiendra également le premier numéro de séquence du flux B-A.

Pour finir cet établissement de connexion, un troisième segment est envoyé, par A, contenant un ACK validant l’ouverture du flux B-A.

> Pour des raisons de sécurité, les numéros de séquence commencent à une valeur initiale aléatoire, et non à 0.

> Un segment avec le flag SYN activé consomme un octet de données : Le numéro de séquence suivant est incrémenté.

> Le flag ACK ne consomme pas de numéro de séquence, et le segment suivant aura donc le même numéro.

### Transmission de données TCP

Une fois la connexion établie, les deux entités échangent des données de manière bidirectionnelle. 

Chaque segment peut contenir des données et/ou des accusés de réception, selon la présence ou non d’un payload et du flag ACK.

Durant cette transmission, des pertes de segments peuvent survenir. Dans ce cas, l’émetteur doit pouvoir détecter ces pertes et retransmettre les données manquantes.

Il utilise pour cela un timer de retransmission. Si ce dernier expire, il retransmet ses données.

### Fermeture de connexion TCP

Les 2 directions de transmissions doivent être fermées indépendamment.

Pour cela, chaque direction, lorsqu’elle a fini sa transmission, envoie un FIN, puis attend un ACK de confirmation.

La communication est entièrement terminée à la fin des deux échanges FIN/ACK.

Si un évènement imprévu interrompt la connexion, l'OS interrompt directement la connexion TCP en envoyant un segment avec le flag RST. La fermeture est abrupte : les données en transit sont potentiellement perdues.

### Usages TCP

* HTTP -> échanges de documents Web
* SMTP, POP, IMAP -> pour les mails
* FTP -> applications de transfert de fichiers
* SSH -> protocoles d'accès distant

## Interface avec la couche transport

L'OS fournit des structures de données logicielles appelés “sockets” qui jouent le rôle d’interface entre les applications et le réseau. 

Chaque socket représente une connexion TCP ou une communication UDP, et des appels système sont disponibles pour interagir avec ces sockets.

# La couche applicative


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

## DHCP

### Rôle du service

Dans le cas des serveurs, la configuration en IP statique est préférée, pour des raisons de stabilité.

Par contre, pour les utilisateurs, devoir configurer l’adresse IP pour chaque nouvelle machine entrant dans le réseau est contraignant. On préférera donc l’adressage dynamique : au lieu de nécessiter une intervention manuelle pour la configuration, la machine utilisateur demandera l’adresse IP à un serveur dédié, qui se charge de distribuer les adresses selon les guidelines données par l’administrateur.

**DHCP** (**D**ynamic **H**ost **C**onfiguration **P**rotocol) -> attribue dynamiquement des adresses IP

DHCP est le protocole successeur de BOOTP, et il a donc hérité de ses numéros de ports -> UDP 67 et 68

En plus de l’attribution de l’adresse IP, le DHCP peut également transmettre différents paramètres pour la configuration du poste utilisateur : 
* l'adresse du subnet
* l'adresse IP de la passerelle pour sortir du subnet
* l'adresse du résolveur DNS

### Paramètres pour la couche transport

Le protocole DHCP utilise le protocole transport UDP car : 
* il doit faire des envois en broadcast, ce qui n’est pas possible avec TCP
* il nécessite des échanges rapides de messages courts, et l’établissement de connection TCP prend du temps
* il intervient au niveau d’un réseau privé qui ne devrait normalement pas subir beaucoup de pertes

Le port 67 est réservé au serveur DHCP et le 68 au client.

### Format des messages DHCP

* dans les flags Bootp, le flag “Broadcast”, qui servira à indiquer si le client sait recevoir des messages unicast avant d’avoir formellement reçu son adresse IP ou non
* le champ “Your IP Address” qui sert au serveur pour indiquer au client l’adresse IP proposée
* l’option “53” : “DHCP Message Type”, qui indiquera le type de message (Discover, Offer, …)
* les options contenant les informations concernant la durée du prêt de l’adresse : IP Address Lease Time notamment
* l’option “55” “Parameter Request List” permettant au client d’indiquer les informations qu’il souhaiterait obtenir du serveur en plus de l’IP
* les autres options contenant diverses informations comme le masque de sous-réseau, l’IP du résolveur DNS, ...

### Etapes d'un échange DHCP

Les échanges DHCP consistent essentiellement en un échange de quatre messages entre un poste nouvellement arrivé sur le réseau et un ou plusieurs serveur(s) DHCP. Lorsqu’un poste arrive sur un subnet, il ne connait rien de l’adressage IP de ce subnet, ni même de la localisation du serveur DHCP. Afin de pouvoir joindre ce dernier et tant qu’il ne dispose pas lui-même d’une adresse IP, il doit donc passer par le broadcast. L’échange va se passer comme suit :
1. Le client envoie un message DHCPDISCOVER pour contacter un ou plusieurs serveurs DHCP. Il utilise l’adresse IP source 0.0.0.0 puisqu’il n’en possède pas, et 255.255.255.255 (broadcast) comme adresse destination, puisqu’il ne sait pas comment joindre le(s) serveur(s) DHCP. Il indique éventuellement en option de son message la liste des paramètres qu’il souhaite obtenir (masque, gateway, DNS,…)
2. Un ou plusieurs serveurs DHCP ayant reçu la requête du client répondent à ce dernier par un message DHCPOFFER proposant une adresse IP.
3. Le client choisit une adresse IP parmi celles reçues. Il envoie un message DHCPREQUEST contenant cette adresse à tous les serveurs DHCP, donc en broadcast. De la sorte, le serveur l’ayant proposée peut confirmer la réservation, et les autres serveurs savent que le client a décliné leurs offres.
4. Le serveur confirme pour de bon l’allocation de l’adresse dans un message DHCPACK. A la réception de ce message, le client peut utiliser l’adresse IP allouée.

L’utilisation du broadcast est importante dans les échanges DHCP, d’une part pour pouvoir communiquer avec tous les serveurs DHCP, et d’autre part, pour que les serveurs puissent communiquer avec le client avant que ce dernier n’ait reçu son adresse.

## DNS

**DNS** (**D**omain **N**ame **S**ystem) -> permet aux utilisateurs d'identifier des machines par des noms DNS plutôt que par des adresses IP

Le service DNS permet également la localisation des services dans un réseau. 

Le port utilisé pour le DNS est le port 53.

Le DNS utilise les 2 protocoles transport TCP et UDP. La plupart du temps, les requêtes et les réponses DNS sont courtes, et il est essentiel que l’échange soit rapide. Le protocole UDP sera utilisé dans ce cas de figure. Lorsque les informations échangées font plus que 512 octets, l’utilisation de TCP est requise.

### Nommage DNS

Un nom DNS est composé d’un nom d’hôte et d’un ou plusieurs noms de domaines imbriqués. Les domaines sont des divisions de l’ensemble des machines de l’Internet, chaque domaine étant géré par une entité administrative distincte.

Les **TLD** (**T**op **L**evel **D**omains) : 
* géographiques (.be, .fr, .eu, ...)
* génériques (.com, .gov, .edu, ...)
* commerciaux (.airbus, .apple, .kinder, ...)

Lorsqu’un domaine est inclus dans un domaine de plus haut niveau, on dit qu’il est un sous-domaine de ce dernier.

Un nom DNS complet s’appelle un **FQDN** (**F**ully **Q**ualified **D**omain **N**ame). Par convention, un FQDN doit toujours se terminer par un point.

### Resources Records DNS

Le but premier du DNS est d’associer des noms DNS à des adresses IP. L’information que constitue cette association est représentée dans un format particulier, appelé Resource Record (RR).
En plus des associations nom/IP, les Resource Records DNS permettent d’enregistrer d’autres types d’information utiles pour un domaine DNS.

Chaque Resource Record contient les champs suivant :
* Le nom de la ressource à laquelle le RR fait référence
* Le type du RR
* La classe indique l’espace de noms concernés. Il en existe plusieurs, mais en pratique, seule la classe Internet (valeur IN) est utilisée.
* Un TTL éventuel indiquant la durée de validité du RR
* Et enfin, les données (par ex. IP)

Les types possibles de RRs sont : 
* Type A -> Le RR concerne une adresse IPv4 pour l’hôte dont le nom est spécifié
* Type AAAA -> Le RR concerne une adresse IPv6 pour l’hôte dont le nom est spécifié
* NS -> Le RR concerne le nom du serveur DNS du domaine dont le nom est spécifié
* MX -> Le RR concerne le nom du serveur mail dont le nom du domaine est spécifié

### Serveurs de noms

Le nommage DNS hiérarchique permet de garantir l'unicité des noms de machines mais ne nous permet pas de réduire la taille du fichier "hosts".

Plutôt que de regrouper toutes les informations DNS en un seul fichier qui sera dupliqué sur toutes les machines, elles vont plutôt être distribuées entre un ensemble de serveurs DNS possédant chacun un sous-ensemble des noms DNS. 

Ces serveurs sont appelés "serveurs de noms" ou SOA "serveurs autoritaires". 

Le fichier “hosts” présent sur chaque hôte ne servira plus qu’à garder les quelques informations DNS qui lui sont propres.

Un serveur de noms n'accepte pas de requêtes récursives.

### Domaines, zones et délégation

Si un nom se trouve directement dans un domaine, alors le serveur DNS pourra donner l’information la concernant. 

Par contre, si ce nom se trouve dans un sous-domaine, alors le serveur DNS utilisera le mécanisme de délégation -> il renverra le client vers le serveur DNS du sous-domaine.

Une zone = domaine - sous-domaines

### Résolveur DNS

Un résolveur DNS accepte les requêtes récursives.

Requête récursive = requête d'un client au résolveur
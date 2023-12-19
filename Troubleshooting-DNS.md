# Situation 1

## Symptôme

L'employé occupant le poste "Client-1" se plaint de ne plus pouvoir naviguer sur Internet depuis la dernière mise à jour du réseau.

## Collecte des symptômes

### ifconfig 

* Utilisé sur la machine "Client-1"

* Output : 

> ![ifconfig](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%201/ifconfig.png)

* La machine "Client-1" possède bien une adresse IP qu'elle a reçu de la part du serveur DHCP.

### ping www.formation.lab

* Utilisé sur la machine "Client-1" avec 1 paramètre : le nom de domaine vers lequel on veut effectuer le ping.

* Output : 

> ![ping www.formation.lab](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%201/ping_formation_fail.png)

* Le ping vers www.formation.lab échoue car il ne parvient pas à trouver l'adresse IP du résolveur DNS qu'il veut interroger. Il y a donc probablement un problème du côté d'un des serveurs DNS ou du serveur DHCP.

### ping www.google.com

* Utilisé sur la machine "Client-1" avec 1 paramètre : le nom de domaine vers lequel on veut effectuer le ping.

* Output : 

> ![ping www.google.com](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%201/ping_google_fail.png)

* Le ping vers www.google.com échoue également, le problème n'est donc pas seulement interne au réseau de l'entreprise.

### dig www.formation.lab 

* Utilisé sur la machine "Client-1" avec 1 paramètre : le nom de domaine pour lequel on aimerait connaitre l'adresse IP.

* Output : 

> ![dig zone forward](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%201/dig_no_server.png)

* Le dig échoue car, comme pour le ping, il ne parvient pas à trouver l'adresse IP du résolveur DNS qu'il veut interroger.

### dig @192.168.0.1 www.formation.lab 

* Utilisé sur la machine "Client-1" avec 2 paramètres : l'adresse IP du résolveur DNS et le nom de domaine pour lequel on aimerait connaitre l'adresse IP.

* Output : 

> ![dig zone forward](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%201/dig_formation.png)

* Cette fois ci, on indique l'adresse IP du résolveur DNS que le dig doit interroger. La commande fonctionne correctement, le problème ne vient donc probablement pas du coté du résolveur DNS mais plutôt du côté du serveur DHCP.

### netstat -lnptu

* Utilisé sur la machine "Resolver" avec 5 paramètres : -lnptu pour voir les connexions TCP/UDP, les adresses IP et les numéros de ports, le nom du programme associé à chaque connexion, et quels services sont en train d'écouter.

* Output : 

> ![netstat -lnptu](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%201/netstat.png)

### Trace Wireshark

* Utilisé sur le lien entre la machine "Resolver" et le switch. 

* Output : 

> ![wireshark](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%201/wireshark_dig.png)

* La trace Wireshark montre que lorsqu'on effectue la commande "dig @192.168.0.1 www.formation.lab", la machine "Client-1" effectue bien une requête DNS au résolveur et reçoit bien une réponse. Lorsqu'on ne précise pas l'adresse IP du résolveur DNS comme paramètre à la commande dig, la trace Wireshark n'affiche rien car il n'y a aucune requête DNS réalisée.

## Description du problème 

En regardant les symptômes de plus près, on peut s'apercevoir que lorsque la machine "Client-1" effectue la commande dig en lui précisant l'adresse IP du résolveur DNS en paramètre, le résolveur sait lui répondre et connait donc la zone "formation.lab". Par contre, lorsque la machine "Client-1" effectue un dig sans préciser quelle est l'adresse IP du résolveur DNS à interroger, elle ne le trouve pas. On peut donc en conclure que la machine "Client-1" n'a ici pas reçu en paramètre l'adresse IP du résolveur DNS lorsqu'elle a reçu sa propre adresse IP de la part du serveur DHCP. 

## Proposition de solution

### Solution

Pour régler le problème, il faut ajouter la ligne suivante dans le fichier de configuration du serveur DHCP "/etc/dhcp/dhcpd.conf" : 

```
option domain-name-servers 192.168.0.1;
```

Ensuite, on effectue un "dhclient -r" puis un "dhclient" sur la machine "Client-1" pour que les modifications lui soit apportée.

### Vérification de la solution

#### ping www.formation.lab

* Utilisé sur la machine "Client-1" avec 1 paramètre : le nom de domaine vers lequel on veut effectuer le ping.

* Output : 

> ![ping www.formation.lab](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%201/ping_formation_succes.png)

* Le ping fonctionne correctement.

#### ping www.google.com

* Utilisé sur la machine "Client-1" avec 1 paramètre : le nom de domaine vers lequel on veut effectuer le ping.

* Output : 

> ![ping www.google.com](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%201/ping_google_succes.png)

* Le ping fonctionne correctement.

#### Trace Wireshark

* Utilisé sur le lien entre la machine "Resolver" et le switch. 

* Output : 

> ![wireshark](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%201/wireshark.png)

* La trace Wireshark montre bien que le dig utilisé sans préciser l'adresse IP du résolveur DNS et le ping fonctionne correctement.

# Situation 2

## Symptôme

L'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut plus travailler sur le site intranet de l'entreprise.  

## Collecte des symptômes

### ifconfig 

* Utilisé sur la machine "Client-1"

* Output : 

> ![ifconfig](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%202/ifconfig.png)

* La machine "Client-1" possède bien une adresse IP qu'elle a reçu de la part du serveur DHCP.

### ping www.formation.lab

* Utilisé sur la machine "Client-1" avec 1 paramètre : le nom de domaine vers lequel on veut effectuer le ping.

* Output : 

> ![ping www.formation.lab](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%202/ping_formation_fail.png)

* Le ping vers www.formation.lab ne fonctionne pas, il y a probablement un problème du côté d'un des serveurs DNS.

### ping www.google.com

* Utilisé sur la machine "Client-1" avec 1 paramètre : le nom de domaine vers lequel on veut effectuer le ping.

* Output : 

> ![ping www.google.com](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%202/ping_google.png)

* Le ping vers www.google.com fonctionne correctement, cela confirme que le problème est bien interne au réseau de l'entreprise. 

### dig @192.168.0.1 www.formation.lab

* Utilisé sur la machine "Client-1" avec 2 paramètres : l'adresse IP du résolveur DNS et le nom de domaine pour lequel on aimerait connaitre l'adresse IP.

* Output : 

> ![dig zone forward](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%202/dig_formation_fail.png)

* Le dig effectuant une requête au résolveur DNS ne fonctionne pas, le problème vient donc sûrement de celui-ci.

### netstat -lnptu

* Utilisé sur la machine "Resolver" avec 5 paramètres : -lnptu pour voir les connexions TCP/UDP, les adresses IP et les numéros de ports, le nom du programme associé à chaque connexion, et quels services sont en train d'écouter.

* Output : 

> ![netstat -lnptu](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%202/netstat.png)

### Trace Wireshark

* Utilisé sur le lien entre la machine "Resolver" et le switch. 

* Output : 

> ![wireshark](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%202/wireshark_fail.png)

* La trace Wireshark montre que via le ping ou le dig, la machine "Client-1" parvient à interroger le résolveur DNS. Cependant, le résolveur ne parvient pas à trouver la zone "formation.lab".

## Description du problème 

En regardant les symptômes de plus près, on peut s'apercevoir que lorsque le résolveur DNS reçoit une requête concernant la zone "formation.lab", il ne la connait ou ne la trouve pas. On peut donc en conclure que l'erreur se trouve du côté du résolveur DNS et plus précisement au niveau de son fichier de configuration.

## Proposition de solution

### Solution

Pour régler le problème, il faut ajouter les lignes suivantes dans le fichier de configuration du résolveur DNS "/etc/bind/named.conf" : 

```
zone "formation.lab." IN {
        type forward;
        forwarders { 192.168.0.2; };
        forward only;
};

zone "0.168.192.in-addr.arpa." IN {
        type forward;
        forwarders { 192.168.0.2; };
        forward only;
};
```

### Vérification de la solution

#### ping www.formation.lab

* Utilisé sur la machine "Client-1" avec 1 paramètre : le nom de domaine vers lequel on veut effectuer le ping.

* Output : 

> ![ping www.formation.lab](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%202/ping_formation_succes.png)

* Le ping fonctionne correctement.

#### dig @192.168.0.1 www.formation.lab

* Utilisé sur la machine "Client-1" avec 2 paramètres : l'adresse IP du résolveur DNS et le nom de domaine pour lequel on aimerait connaitre l'adresse IP.

* Output : 

> ![dig zone forward](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%202/dig_formation_succes.png)

* Le dig retourne bien l'adresse IP correspondant au nom de domaine entré en paramètre.

#### Trace Wireshark

* Utilisé sur le lien entre la machine "Resolver" et le switch. 

* Output : 

> ![wireshark](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%202/wireshark.png)

* La trace Wireshark montre bien que le résolveur DNS parvient à trouver la zone "formation.lab" et que le ping fonctionne correctement.

# Situation 3

## Symptôme

L'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut plus travailler sur le site intranet de l'entreprise.  

## Collecte des symptômes

### ifconfig 

* Utilisé sur la machine "Client-1"

* Output : 

> ![ifconfig](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%203/ifconfig.png)

* La machine "Client-1" possède bien une adresse IP qu'elle a reçu de la part du serveur DHCP.

### ping www.formation.lab

* Utilisé sur la machine "Client-1" avec 1 paramètre : le nom de domaine vers lequel on veut effectuer le ping.

* Output : 

> ![ping www.formation.lab](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%203/ping_formation_fail.png)

* Le ping vers www.formation.lab ne fonctionne pas, il y a probablement un problème du côté d'un des serveurs DNS.

### ping www.google.com

* Utilisé sur la machine "Client-1" avec 1 paramètre : le nom de domaine vers lequel on veut effectuer le ping.

* Output : 

> ![ping www.google.com](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%203/ping_google.png)

* Le ping vers www.google.com fonctionne correctement, cela confirme que le problème est bien interne au réseau de l'entreprise. 

### dig zone forward

* Utilisé sur la machine "Client-1" avec 2 paramètres : l'adresse IP du résolveur DNS et le nom de domaine pour lequel on aimerait connaitre l'adresse IP.

* Output : 

> ![dig zone forward](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%203/dig_forward_fail.png)

* Le dig effectuant une requête au résolveur DNS ne fonctionne pas.

### dig zone reverse

* Utilisé sur la machine "Client-1" avec 2 paramètres : l'adresse IP du résolveur DNS et l'adresse IP pour laquelle on aimerait connaitre le nom de domaine.

* Output : 

> ![dig zone reverse](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%203/dig_reverse.png)

* Le dig effectuant une requête au résolveur DNS fonctionne correctement, le résolveur DNS connait donc la zone "formation.lab" et le problème ne vient probablement pas de lui.

### netstat -lnptu

* Utilisé sur la machine "Resolver" avec 5 paramètres : -lnptu pour voir les connexions TCP/UDP, les adresses IP et les numéros de ports, le nom du programme associé à chaque connexion, et quels services sont en train d'écouter.

* Output : 

> ![netstat -lnptu](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%203/netstat.png)

### Trace Wireshark

* Utilisé sur le lien entre la machine "Resolver" et le switch. 

* Output : 

> ![wireshark](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%203/wireshark_fail.png)

* La trace Wireshark montre bien que lorsque la machine "Client-1" effectue un dig avec comme paramètre le nom de domaine pour lequel on aimerait connaitre l'adresse IP associée, le dig échoue. Cependant, lorsqu'elle effectue un dig avec comme paramètre l'adresse IP pour laquelle on aimerait connaitre le nom de domaine associé, le dig marche correctement. Le problème vient donc probablement du fichier de zone forward.

## Description du problème 

En regardant les symptômes de plus près, on peut s'apercevoir que lorsque le résolveur DNS reçoit une requête dig avec comme paramètre le nom de domaine, le dig ne fonctionne pas. Par contre, lorsqu'il reçoit une requête dig avec comme paramètre l'adresse IP, le dig fonctionne correctement. On peut donc en conclure que le problème se trouve du côté du fichier de zone forward puisque la zone reverse fonctionne.

En ouvrant le fichier de zone forward, on s'aperçoit qu'il manque plusieurs "." qui représente la racine du domaine.

## Proposition de solution

### Solution

Pour régler le problème, il faut modifier le fichier de zone forward "/etc/bind/formation.lab" dans le SOA avec ces lignes : 

```                             
$ORIGIN formation.lab.
$TTL 1d

@       IN      SOA     soa.formation.lab.      vvds.ephec.be. (
                2001062501 ; serial
                21600      ; refresh after 6 hours
                3600       ; retry after 1 hour
                604800     ; expire after 1 week
                86400 )    ; minimum TTL of 1 day
;

@       IN      NS      soa.formation.lab.
@       IN      MX      10      mail

soa             IN      A       192.168.0.2
resolver        IN      A       192.168.0.1
dhcpd           IN      A       192.168.0.3
www             IN      A       192.168.0.4
mail            IN      A       192.168.0.5
```

### Vérification de la solution

#### ping www.formation.lab

* Utilisé sur la machine "Client-1" avec 1 paramètre : le nom de domaine vers lequel on veut effectuer le ping.

* Output : 

> ![ping www.formation.lab](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%203/ping_formation_succes.png)

* Le ping fonctionne correctement.

#### dig zone forward

* Utilisé sur la machine "Client-1" avec 2 paramètres : l'adresse IP du résolveur DNS et le nom de domaine pour lequel on aimerait connaitre l'adresse IP.

* Output : 

> ![dig zone forward](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%203/dig_formation_succes.png)

* Le dig retourne bien l'adresse IP correspondant au nom de domaine entré en paramètre.

#### Trace Wireshark

* Utilisé sur le lien entre la machine "Resolver" et le switch. 

* Output : 

> ![wireshark](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%203/wireshark.png)

* La trace Wireshark montre bien que la zone forward est désormais opérationnelle et que le ping fonctionne correctement.
# Situation 1

## Symptôme

L'employé occupant le poste "Client-1" se plaint de ne plus pouvoir naviguer sur Internet depuis la dernière mise à jour du réseau.

## Collecte des symptômes



## Description du problème 



## Proposition de solution


# Situation 2

## Symptôme

L'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut plus travailler sur le site intranet de l'entreprise.  

## Collecte des symptômes

### ifconfig 

* Utilisé sur la machine "Client-1"

* Output : La machine client possède bien une adresse IP. On peut donc en déduire que le serveur DHCP est fonctionnel.

> ![ifconfig](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%202/ifconfig.png)

### ping formation.lab

* Utilisé sur la machine "Client-1" avec 1 paramètre : le nom de domaine vers lequel on veut effectuer le ping.

* Output : 

> ![ping www.formation.lab](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%202/ping_formation_fail.png)

### ping google.com

* Utilisé sur la machine "Client-1" avec 1 paramètre : le nom de domaine vers lequel on veut effectuer le ping.

* Output : 

> ![ping www.google.com](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%202/ping_google.png)

### dig zone forward

* Utilisé sur la machine "Client-1" avec 2 paramètres : l'adresse IP du résolveur DNS et le nom de domaine pour lequel on aimerait connaitre l'adresse IP.

* Output : 

> ![ping www.formation.lab](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%202/dig_formation_fail.png)

### dig zone reverse

* Utilisé sur la machine "Client-1" avec 2 paramètres : l'adresse IP du résolveur DNS et l'adresse IP pour laquelle on aimerait connaitre le nom de domaine. 

* Output : 

> ![ping www.formation.lab](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%202/dig_reverse_fail.png)

### netstat -lnptu

* Utilisé sur la machine "Resolver" avec 5 paramètres : -lnptu pour voir les connexions TCP/UDP, les adresses IP et les numéros de ports, le nom du programme associé à chaque connexion, et quels services sont en train d'écouter.

* Output : 

> ![ping www.formation.lab](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Labo%202/netstat.png)

## Description du problème 



## Proposition de solution


# Situation 3

## Symptôme

L'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut plus travailler sur le site intranet de l'entreprise.  

## Collecte des symptômes



## Description du problème 



## Proposition de solution


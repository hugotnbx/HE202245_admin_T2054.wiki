# Situation 1

## Symptôme

Le site web interne de l'entreprise qui vous consulte a toujours été accessible via www.formation.lab ou bien 192.168.0.4. Malheureusement, ce site n'est plus accessible aujourd'hui. Pourriez-vous jeter un coup d'œil afin de trouver une solution au problème?

## Collecte des symptômes

### links http://www.formation.lab

* Utilisé sur la machine "Client-1"

* Output : 

![links](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Web%201/links.png)

![links fail](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Web%201/links_fail.png)

* La machine "Client-1" ne parvient pas à afficher la page d'accueil de www.formation.lab.

### netstat -lnptu

* Utilisé sur la machine "www" avec 5 paramètres : -lnptu pour voir les connexions TCP/UDP, les adresses IP et les numéros de ports, le nom du programme associé à chaque connexion, et quels services sont en train d'écouter.

* Output : 

![netstat](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Web%201/netstat_fail.png)

* On peut constater que le serveur "apache2" écoute sur toutes les interfaces IPv6 sur le port 8080. 

### Trace Wireshark

* Utilisé sur le lien entre la machine "www" et le switch.

* Output : 

![wireshark](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Web%201/wireshark_fail.png)

* Lorsqu'on exécute la commande links http://www.formation.lab, la machine "Client-1" tente de communiquer avec la machine "www" sur le port 80 pour obtenir la page d'accueil de www.formation.lab. On peut constater que cette opération échoue et qu'un flag RST ferme immédiatement la connexion TCP entre les 2 machines. 

## Description du problème  

En regardant les symptômes de plus près, on peut s'apercevoir que la machine "Client-1" essaie de communiquer avec la machine "www" sur le port 80. Cependant, nous avons vu ci-dessus grâce à l'exécution de la commande netstat que le serveur "apache2" écoute sur le port 8080 et non sur le port 80. On peut donc en conclure que le serveur "apache2" a simplement été mal configuré et écoute sur le mauvais port.

## Proposition de solution

### Solution

Pour régler le problème, il faut changer le numéro de port sur lequel le serveur "apache2" écoute dans le fichier de configuration "/etc/apache2/apache2.conf" de la machine "www" : 

```
Listen 80  
ServerName www.formation.lab

IncludeOptional mods-enabled/*.load
IncludeOptional mods-enabled/*.conf

ErrorLog /var/log/apache2/error.log
LogFormat "%h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" combined
CustomLog /var/log/apache2/access.log combined
LogLevel debug
```

### Vérification de la solution

#### links http://www.formation.lab

* Utilisé sur la machine "Client-1"

* Output : 

![links](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Web%201/links.png)

![links](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Web%201/links_succes.png)

* L'exécution de la commande links affiche bien la page d'accueil de www.formation.lab.

#### netstat -lnptu

* Utilisé sur la machine "www" avec 5 paramètres : -lnptu pour voir les connexions TCP/UDP, les adresses IP et les numéros de ports, le nom du programme associé à chaque connexion, et quels services sont en train d'écouter.

* Output : 

![netstat](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Web%201/netstat_succes.png)

* On peut constater que le serveur "apache2" écoute désormais sur toutes les interfaces IPv6 sur le port 80. 

#### Trace Wireshark

* Utilisé sur le lien entre la machine "www" et le switch.

* Output : 

![wireshark](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Web%201/wireshark_succes.png)

* La trace Wireshark montre bien que la réponse HTTP contient le code de réussite 200. La requête HTTP est donc une réussite.

# Situation 2

## Symptôme

La page d'accueil du site web interne de l'entreprise qui vous consulte a toujours été accessible depuis www.formation.lab ou encore 192.168.0.4. Aujourd'hui, ce lien ne donne plus de résultats.... Étrange car le site reste pourtant accessible via 192.168.0.4/index.html.  Qu'a-t-il pu se passer ?

## Collecte des symptômes

### links http://www.formation.lab

* Utilisé sur la machine "Client-1"

* Output : 

![links](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Web%202/links.png)

![links fail](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Web%202/links_fail.png)

* La machine "Client-1" ne parvient pas à afficher la page d'accueil de www.formation.lab.

### links http://www.formation.lab/index.html

* Utilisé sur la machine "Client-1"

* Output : 

![links](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Web%202/links_index.png)

![links](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Web%202/links_succes.png)

* Lorsqu'on donne le chemin complet vers la page d'accueil de www.formation.lab, la machine "Client-1" parvient à l'afficher. 

### netstat -lnptu

* Utilisé sur la machine "www" avec 5 paramètres : -lnptu pour voir les connexions TCP/UDP, les adresses IP et les numéros de ports, le nom du programme associé à chaque connexion, et quels services sont en train d'écouter.

* Output : 

![netstat](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Web%202/netstat.png)

* On peut constater que le serveur "apache2" écoute sur toutes les interfaces IPv6 sur le port 80. 

### Trace Wireshark

* Utilisé sur le lien entre la machine "www" et le switch.

* Output : 

![wireshark](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Web%202/wireshark_fail.png)

* Lorsqu'on exécute la commande links http://www.formation.lab, la machine "Client-1" tente de communiquer avec la machine "www" sur le port 80 pour obtenir la page d'accueil de www.formation.lab. On peut constater que les 2 machines parviennent à communiquer ensemble mais que la réponse HTTP contient le code d'erreur 404. La requête HTTP n'est donc pas une réussite. 

## Description du problème  

En regardant les symptômes de plus près, on peut s'apercevoir que la machine "Client-1" parvient à afficher la page d'accueil de www.formation.lab seulement si le chemin complet vers la page est donné. On peut donc en conclure qu'aucune page par défaut n'a été configuré dans le fichier de configuration du serveur "apache2" pour s'afficher lorsqu'une machine client accède à un répertoire sur le serveur sans préciser de fichier en particulier.

## Proposition de solution

### Solution

Pour régler le problème, il faut ajouter la ligne **DirectoryIndex** dans le fichier de configuration "/etc/apache2/apache2.conf" de la machine "www" qui précise quelle est la page par défaut à afficher lorsqu'une machine client accède à un répertoire sur le serveur sans préciser de fichier en particulier : 

```
Listen 80
ServerName www.formation.lab
DirectoryIndex index.html

IncludeOptional mods-enabled/*.load
IncludeOptional mods-enabled/*.conf

ErrorLog /var/log/apache2/error.log
LogFormat "%h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" combin>
CustomLog /var/log/apache2/access.log combined
LogLevel debug
```

### Vérification de la solution

#### links http://www.formation.lab

* Utilisé sur la machine "Client-1"

* Output : 

![links](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Web%202/links.png)

![links](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Web%202/links_succes.png)

* L'exécution de la commande links affiche bien la page d'accueil de www.formation.lab.

#### Trace Wireshark

* Utilisé sur le lien entre la machine "www" et le switch.

* Output : 

![wireshark](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Web%202/wireshark_succes.png)

* La trace Wireshark montre bien que la réponse HTTP contient le code de réussite 200. La requête HTTP est donc une réussite.

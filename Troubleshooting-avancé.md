# Symptôme

Le directeur a l'habitude d'accéder au site web interne de l'entreprise en tapant l'URL "http://www" dans son navigateur.  Depuis peu, cela ne fonctionne plus.  

# Partie DHCP/DNS

## Collecte des symptômes

### links http://www

* Utilisé sur la machine "Directeur"

* Output : 

> ![links command](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Avanc%C3%A9%201/links_command.png)

> ![links fail](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Avanc%C3%A9%201/links_host_not_found.png)

* La machine "Directeur" ne parvient pas à accéder à la page d'accueil de "www" car elle ne trouve pas son hôte.

### Trace Wireshark de "links http://www"

* Utilisé sur le lien entre la machine "Resolver" et le switch. 

* Output : 

> ![wireshark links fail](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Avanc%C3%A9%201/wireshark_links_fail_resolver.png)

* La trace Wireshark montre que lorsqu'on effectue la commande "links http://www", la machine tente d'accéder au RR de type A de "www.woodytoys.tab" alors qu'on aimerait accéder à celui de "www.woodytoys.lab". Le nom de la zone "woodytoys.lab" a donc probablement été erroné dans la configuration du serveur DHCP.

### dig www.woodytoys.lab

* Utilisé sur la machine "Directeur" avec 1 paramètre : le nom de domaine pour lequel on aimerait connaitre l'adresse IP.

* Output : 

> ![dig www.woodytoys.lab](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Avanc%C3%A9%201/dig_fail.png)

* Le dig vers www.woodytoys.lab renvoie bien un résultat comme attendu. Cependant, on s'attend ici à ce que l'adresse IP correspondante à www.woodytoys.lab soit 192.168.0.4 et non pas 192.168.0.7. 

### Trace Wireshark de "dig www.woodytoys.lab"

* Utilisé sur le lien entre la machine "Resolver" et le switch. 

* Output : 

> ![wireshark dig fail](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Avanc%C3%A9%201/wireshark_dig_fail.png)

* La trace Wireshark montre bien que lorsqu'on effectue la commande "dig www.woodytoys.lab", le SOA répond au résolveur DNS que l'adresse IP correspondante à www.woodytoys.lab est 192.169.0.7. Il y a donc probablement eu une mauvaise configuration de l'adresse IP pour cette machine dans le fichier de zone de "woodytoys.lab".

## Description des problèmes 

En regardant les symptômes de plus près, on peut s'apercevoir qu'il y'a 2 problèmes. 

Le premier se trouve au niveau du serveur DHCP. On peut voir grâce à l'utilisation de la commande links et de sa trace Wireshark que le nom de la zone "woodytoys.lab" a été erroné et que la machine client n'essaie donc pas de joindre la bonne zone. On peut en déduire que le problème vient du côté de la configuration du serveur DHCP car c'est de là que proviennent les informations que la machine client connait.

Le deuxième se trouve au niveau du SOA. On peut voir grâce à l'utilisation de la commande dig et de sa trace Wireshark que lorsque le résolveur DNS demande au SOA quelle est l'adresse IP correspondante à www.woodytoys.lab, le SOA lui répond que c'est 192.168.0.7. Sachant que l'adresse IP de www.woodytoys.lab est 192.168.0.4, la mauvaise adresse IP correspondante a du être encodé dans le fichier de zone de "woodytoys.lab".

## Proposition de solutions

### Solutions

#### Problème 1

Pour régler le premier problème, il faut modifier la ligne définissant le nom de domaine de la zone "woodytoys.lab" dans le fichier de configuration du serveur DHCP "/etc/dhcp/dhcpd.conf" : 

```
authoritative;
default-lease-time 7200;
max-lease-time 7200;
subnet 192.168.0.0 netmask 255.255.255.0 {
        option domain-name-servers 192.168.0.1;
        option routers 192.168.0.254;
        option subnet-mask 255.255.255.0;
        range 192.168.0.10 192.168.0.100;
        option domain-name "woodytoys.lab";
}
```

Ensuite, on effectue un "dhclient -r" puis un "dhclient" sur la machine "Directeur" pour que les modifications lui soit apportée.

#### Problème 2

Pour régler le deuxième problème, il faut modifier l'adresse IP dans la ligne concernant le RR de type A pour la machine "www" dans le fichier de zone "/etc/bind/woodytoys-lab.zone" : 

```
$ORIGIN woodytoys.lab.
$TTL 86400
@     IN     SOA    soa.woodytoys.lab.     hostmaster.woodytoys.lab. (
                    2001062501 ; serial
                    21600      ; refresh after 6 hours
                    3600       ; retry after 1 hour
                    604800     ; expire after 1 week
                    86400 )    ; minimum TTL of 1 day

      IN     NS     soa.woodytoys.lab.

      IN     MX     10     mail.woodytoys.lab.


resolver     IN     A       192.168.0.1
soa          IN     A       192.168.0.2
dhcp         IN     A       192.168.0.3
www          IN     A       192.168.0.4
mail         IN     A       192.168.0.5
```

### Vérification des solutions

#### named-checkconf named.conf

* Utilisé sur la machine "SOA" avec 1 paramètre : le fichier de configuration qu'on veut vérifier.

* Output : 

> ![checkconf](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Avanc%C3%A9%201/checkconf.png)

* La configuration du SOA est correcte, le message d'erreur pour cette commande n'est ici pas important.

#### named-checkzone woodytoys.lab woodytoys-lab.zone

* Utilisé sur la machine "SOA" avec 2 paramètres : la zone et le fichier de zone qu'on veut vérifier.

* Output : 

> ![checkzone](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Avanc%C3%A9%201/checkzone.png)

* La configuration de la zone "woodytoys.lab" est correcte.

#### ping www.woodytoys.lab

* Utilisé sur la machine "Directeur" avec 1 paramètre : le nom de domaine vers lequel on veut effectuer le ping.

* Output : 

> ![ping www.woodytoys.lab](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Avanc%C3%A9%201/ping.png)

* Le ping fonctionne correctement.

#### dig www.woodytoys.lab

* Utilisé sur la machine "Directeur" avec 1 paramètre : le nom de domaine pour lequel on aimerait connaitre l'adresse IP.

* Output : 

> ![dig www.woodytoys.lab](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Avanc%C3%A9%201/dig_succes.png)

* Le dig retourne bien l'adresse IP correspondante au nom de domaine entré en paramètre.

#### Trace Wireshark de "dig www.woodytoys.lab"

* Utilisé sur le lien entre la machine "Resolver" et le switch. 

* Output : 

> ![wireshark dig succes](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Avanc%C3%A9%201/wireshark_dig_succes.png)

* La trace Wireshark montre bien que le résolveur DNS retourne au client l'adresse IP correspondante au nom de domaine entré en paramètre du dig.

# Partie Web

## Collecte des symptômes

### links http://www

* Utilisé sur la machine "Directeur"

* Output : 

> ![links command](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Avanc%C3%A9%201/links_command.png)

> ![links fail](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Avanc%C3%A9%201/links_connection_refused.png)

* La machine "Directeur" ne parvient pas à accéder à la page d'accueil de "www" car la connexion lui est refusée.

### Trace Wireshark de "links http://www"

* Utilisé sur le lien entre la machine "www" et le switch. 

* Output : 

> ![wireshark links fail](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Avanc%C3%A9%201/wireshark_links_fail.png)

* Lorsqu'on exécute la commande "links http://www", la machine "Directeur" tente de communiquer avec la machine "www" sur le port 80 pour obtenir la page d'accueil de "www". On peut constater que cette opération échoue et qu'un flag RST ferme immédiatement la connexion TCP entre les 2 machines.

### netstat -lnptu

* Utilisé sur la machine "www" avec 5 paramètres : -lnptu pour voir les connexions TCP/UDP, les adresses IP et les numéros de ports, le nom du programme associé à chaque connexion, et quels services sont en train d'écouter.

* Output : 

> ![netstat](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Avanc%C3%A9%201/netstat_fail.png)

* On peut constater que le serveur "apache2" écoute seulement sur le localhost sur le port 80.

## Description du problème

En regardant les symptômes de plus près, on peut s'apercevoir que la machine "Directeur" essaie de communiquer avec la machine "www" sur le port 80. Cependant, nous avons vu ci-dessus grâce à l'exécution de la commande netstat que le serveur "apache2" écoute bien sur le port 80, mais seulement sur le localhost. On peut donc en conclure que le serveur "apache2" a été configuré de manière à ce que les autres machines ne puissent pas y accéder.

## Proposition de solution

### Solution

Pour régler le problème, il faut modifier la première ligne du fichier de configuration "/etc/apache2/apache2.conf" de la machine "www" de manière à ce que l'accès ne soit pas seulement restreint au localhost :

```
Listen 80
ServerName www.woodytoys.lab
User www-data
Group www-data

<VirtualHost *:80>
        ServerName www.woodytoys.lab
        ServerAlias www
        DocumentRoot /var/www/html/
        DirectoryIndex index.html
</VirtualHost>

IncludeOptional mods-enabled/*.load
IncludeOptional mods-enabled/*.conf

ErrorLog /var/log/apache2/error.log
LogFormat "%h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" combin>
CustomLog /var/log/apache2/access.log combined
LogLevel debug
```

### Vérification de la solution

#### links http://www

* Utilisé sur la machine "Directeur"

* Output : 

> ![links command](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Avanc%C3%A9%201/links_command.png)

> ![links succes](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Avanc%C3%A9%201/links_succes.png)

* L'exécution de la commande links affiche bien la page d'accueil de "www".

#### Trace Wireshark de "links http://www"

* Utilisé sur le lien entre la machine "www" et le switch. 

* Output : 

> ![wireshark links succes](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Avanc%C3%A9%201/wireshark_succes.png)

* La trace Wireshark montre bien que la réponse HTTP contient le code de réussite 200. La requête HTTP est donc une réussite.

#### netstat -lnptu

* Utilisé sur la machine "www" avec 5 paramètres : -lnptu pour voir les connexions TCP/UDP, les adresses IP et les numéros de ports, le nom du programme associé à chaque connexion, et quels services sont en train d'écouter.

* Output : 

> ![netstat](https://github.com/hugotnbx/HE202245_admin_T2054/blob/main/Avanc%C3%A9%201/netstat_succes.png)

* On peut constater que le serveur "apache2" écoute désormais sur toutes les interfaces IPv6 sur le port 80.


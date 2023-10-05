# Commandes utiles Linux

## Partie système

* **man** -> documentation sous forme de page de manuel sur une commande

* **pwd** -> indique le chemin absolu du répertoire dans lequel on se trouve pour le moment 

* **date** -> affiche la date

* **clear** -> efface l'écran

* **whoami/who am i/logname** -> affiche le nom de l'utilisateur logé

* **ls** -> affiche la liste des fichiers présents dans un répertoire 

> > * **ls -a** -> affiche la liste des fichiers présents dans un répertoire, y compris ceux qui commencent par un point

> > * **ls -l** -> affiche la liste des fichiers présents dans un répertoire ainsi que certaines caractéristiques tels que les droits sur les fichiers, le propriétaire, ...

* **ps** -> affiche les processus actifs sur le système

* **touch** -> crée un fichier vide

* **mkdir** -> crée un répertoire vide

* **rm** -> supprime un fichier

> > * **rm -r** -> supprime un répertoire et tout son contenu

* **rmdir** -> supprime un répertoire 

* **cd** -> sert à se déplacer vers un répertoire

* **cp** -> copie un fichier/répertoire OU copie un fichier/répertoire dans un autre répertoire

* **mv** -> déplace un fichier/répertoire dans un autre répertoire OU renomme un fichier/répertoire

* **cat** -> affiche le contenu d'un fichier

* **vi/vim/nano** -> crée un fichier et l'ouvre dans un éditeur de texte

* **head -n** -> affiche les n premières lignes d'un fichier

* **tail -n** -> affiche les n dernières lignes d'un fichier

* **grep** -> affiche les lignes d'un fichier qui contiennent le mot spécifié 

> > * **grep -v** -> affiche les lignes d'un fichier qui ne contiennent pas le mot spécifié 

* **find** -> cherche des fichiers ou répertoires

* **sort** -> trie un fichier par ordre alphabétique croissant

> > * **sort -r** -> trie un fichier par ordre alphabétique décroissant

* **umask** -> définit les permissions par défaut des fichiers/répertoires crées par l'utilisateur

* **chmod** -> modifie les permissions d'un fichier/répertoire

* **su** -> prendre l'identité d'un autre utilisateur

* **sudo** -> permet d'exécuter une commande en tant qu'administrateur 

> > * **sudo apt install** -> permet d'installer un logiciel/package

> > * **sudo apt update** -> permet de mettre à jour un logiciel/package

* **echo** -> permet d'afficher du texte ou des valeurs à l'écran

* **adduser** -> crée un nouvel utilisateur

* **addgroup/groupadd** -> crée un nouveau groupe d'utilisateurs

* **chown** -> change le propriétaire d'un fichier/répertoire

* **chgrp** -> change le groupe associé à un fichier/répertoire

* **kill** -> force un processus à quitter

* **apt list --installed** -> affiche une liste des programmes installés sur la machine

## Partie réseau

* **ifconfig** -> affiche les interfaces réseau du système

* **ip addr** -> affiche les informations de configuration des interfaces réseau de la machine

* **ping** -> utilisé pour tester la connexion réseau entre 2 machines distantes 

* **arp** -> affiche la table arp du système

* **route** -> affiche la table de routage du système

* **traceroute** -> affiche le chemin qu'un paquet prend pour atteindre une machine distante lors d'un ping

* **netstat** -> affiche des informations sur les connexions réseau actives

> > * **netstat -lnptu** -> affiche les connexions réseau TCP et UDP en cours d'écoute sur des ports spécifiques

* **telnet** -> établit une connexion avec un autre ordinateur

* **ssh** -> se connecte de manière sécurisée sur un autre ordinateur 

* **scp/sftp** -> permet de transférer des fichiers de manière sécurisée avec une machine distante via une connexion ssh

## Fichiers de configuration

* **/etc** -> répertoire contenant les fichiers de configuration des services

* **/etc/networks** -> contient une liste de réseaux et leurs noms

* **/etc/hosts** -> associe des adresses IP à des noms de domaine ou à des noms d'hôte

* **/etc/host.conf** -> spécifie la manière dont la résolution DNS doit être effectuée sur le système

* **/etc/resolv.conf ** -> utilisé pour configurer les paramètres de résolution DNS

* **/etc/services** -> associe des noms de service à des numéros de port

* **/etc/sysconfig** -> contient des fichiers de configuration utilisés pour paramétrer des services

* **/etc/default/useradd** -> contient des paramètres par défaut pour la commande useradd

* **/etc/passwd** -> stocke les informations des comptes utilisateurs

* **/etc/shadow** -> stocke les informations des comptes utilisateurs (seulement lisible par l'utilisateur root)

* **/etc/group** -> stocke les informations sur les groupes d'utilisateurs

* **/etc/fstab** -> contient des informations sur les systèmes de fichiers et les points de montage

* **/etc/rsyslog.conf** -> spécifie les règles sur les messages du journal

* **/etc/sudoers** -> définit les privilèges de la commande sudo

## Autres fichiers utiles

* **/home** -> contient les fichiers des utilisateurs

* **/dev** -> contient les fichiers spéciaux relatifs aux périphériques

## Journaux système

* **/var/log** -> contient les fichiers journaux log du système

* **/var/log/messages** -> contient toute sorte de messages du système

## Gestion des services

* **systemctl** -> gère les services système en utilisant le système d'initialisation systemd

* **systemctl list-units --type service** -> affiche une liste des services actifs
# Commandes utiles Linux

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

* ****
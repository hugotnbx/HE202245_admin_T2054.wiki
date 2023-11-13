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
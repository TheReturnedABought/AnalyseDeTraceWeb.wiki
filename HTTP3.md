![Screenshot 2024-12-19 185605](https://github.com/user-attachments/assets/5b40500c-52d5-4e00-8460-b25eb91ec575)
## 1. Phase de poignée de main
### Paquets n° 7 à 8 :
Ils font partie de la prise de contact QUIC.
Le paquet 7 est un paquet initial du client (envoyé de 192.168.0.40 à 35.186.224.24) :
Contient des trames « CRYPTO ».
Il comprend probablement le ClientHello TLS pour initier la connexion.
Le paquet 10 est le paquet initial du serveur (envoyé de 35.186.224.24 à 192.168.0.40) :
Répond avec un ACK.
### Observation :

La poignée de main se termine avec succès, les paquets cryptés « Protected Payload » apparaissant peu après.
## 2. Communication cryptée
### À partir du paquet n° 6 :
La majorité des paquets sont marqués comme « Protected Payload ».
Cela signifie qu'après la poignée de main, toutes les communications ultérieures sont cryptées à l'aide des clés négociées pour la session.

### Observation :

La session QUIC semble stable, avec une communication cohérente entre le client (192.168.0.40) et les serveurs (35.186.224.24 ou 64.233.184.103).
## 3. Trames Ping
Plusieurs paquets (par exemple, les n° 139 et 140) comprennent des 0-RTT
La reprise d'une connexion 0-RTT permet au client et au serveur d'établir une connexion TLS entre eux, en utilisant les informations mises en cache de cette session pour en établir une nouvelle sans avoir à négocier les paramètres de la connexion à partir de zéro. Cela permet notamment au client de calculer les clés de chiffrement privées nécessaires pour protéger les données de l'application avant même de parler au serveur.
Source: https://blog.cloudflare.com/even-faster-connection-establishment-with-quic-0-rtt-resumption/

## 4. Points d'extrémité de serveurs multiples
La trace montre la communication entre le client et plusieurs serveurs :
* Client: 35.186.224.24
* Serveur : 64.233.184.103
* Serveur : 64.233.184.105
Les addresses serveurs représente :
* Des serveurs à charge équilibrée dans une architecture distribuée.
* Différentes étapes de la connexion QUIC (par exemple, la poignée de main initiale sur une IP, le transfert de données sur une autre).

## 5. Taille des paquets QUIC
Les paquets initiaux sont volumineux (1292 octets).
### Les paquets suivants sont plus petits et de taille variable :
Les paquets de données utiles protégées varient entre 64 et 352 octets.
Cela peut indiquer que
La poignée de main initiale nécessite plus de données (configuration cryptographique).
Les données de l'application sont compactes ou groupées.
### Observation :

Comportement normal ; la taille des paquets reflète les données utiles cryptées et l'efficacité du protocole.

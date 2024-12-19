![Screenshot 2024-12-19 185605](https://github.com/user-attachments/assets/5b40500c-52d5-4e00-8460-b25eb91ec575)
## 1. Phase de poignée de main
### Paquets n° 1 à 5 :
Ils font partie de la prise de contact QUIC.
Le paquet 1 est un paquet initial du client (envoyé de 192.168.0.40 à 35.186.224.24) :
Contient des trames « CRYPTO ».
Il comprend probablement le ClientHello TLS pour initier la connexion.
Le paquet 2 est le paquet initial du serveur (envoyé de 35.186.224.24 à 192.168.0.40) :
Répond avec les paramètres cryptographiques du serveur, comprenant probablement ServerHello et une partie de la poignée de main TLS.
D'autres paquets continuent avec des trames CRYPTO pour échanger des clés de chiffrement.
### Observation :

La poignée de main se termine avec succès, les paquets cryptés « Protected Payload » apparaissant peu après.
## 2. Communication cryptée
### À partir du paquet n° 6 :
La majorité des paquets sont marqués comme « Protected Payload ».
Cela signifie qu'après la poignée de main, toutes les communications ultérieures sont cryptées à l'aide des clés négociées pour la session.
Aucune erreur immédiate ou retransmission n'est visible sur la capture d'écran.
### Observation :

La session QUIC semble stable, avec une communication cohérente entre le client (192.168.0.40) et le serveur (35.186.224.24 ou 64.233.184.103).
## 3. Trames Ping
Plusieurs paquets (par exemple, les n° 15 et 16) comprennent des trames PING.
Il s'agit de trames de maintien en vie légères, qui garantissent que la connexion reste active et signalent qu'aucune perte de données ne s'est produite.
### Observation :

La connexion est maintenue en vie comme prévu. Les trames PING sont un comportement normal dans QUIC.
## 4. Points d'extrémité de serveurs multiples
La trace montre la communication entre le client et plusieurs serveurs :
35.186.224.24
64.233.184.103
64.233.184.105
Ces adresses IP pourraient représenter :
des serveurs à charge équilibrée dans une architecture distribuée.
Différentes étapes de la connexion QUIC (par exemple, la poignée de main initiale sur une IP, le transfert de données sur une autre).
### Observation :

Il s'agit d'un comportement typique des services web à grande échelle, comme Google ou les fournisseurs de CDN.
## 5. Taille des paquets QUIC
Les paquets initiaux sont volumineux (1292 octets).
### Les paquets suivants sont plus petits et de taille variable :
Les paquets de données utiles protégées varient entre 64 et 352 octets.
Cela peut indiquer que
La poignée de main initiale nécessite plus de données (configuration cryptographique).
Les données de l'application sont compactes ou groupées.
### Observation :

Comportement normal ; la taille des paquets reflète les données utiles cryptées et l'efficacité du protocole.

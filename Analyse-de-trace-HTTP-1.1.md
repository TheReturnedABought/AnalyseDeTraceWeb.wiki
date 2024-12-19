![Screenshot 2024-12-19 174035](https://github.com/user-attachments/assets/dfae2d2e-7e96-4f60-ad93-78e680a5a75b)
## 1. Demande GET initiale

* Trame 2203 :

* Requête : GET / HTTP/1.1

* Source : 192.168.0.40 (Client)

* Destination : 146.190.62.39 (Serveur)

* Réponse : 200 OK (text/html)(trame: 2208)


## 2. Demandes ultérieures de ressources associées

Après avoir reçu le document HTML, le client demande les ressources supplémentaires nécessaires au rendu de la page, notamment JavaScript, CSS, des 
images et un favicon. Ces ressources sont toutes servies avec succès par le serveur (réponses 200 OK).

### JavaScript

* Trame 2211 :

* Requête : GET /js/init.min.js HTTP/1.1

* Réponse : 200 OK (application/javascript)(trame: 2292)


### Fichiers CSS

* Trame 2294 :

* Request : GET /css/style.min.css HTTP/1.1

* Réponse : 200 OK (texte/css)(trame: 2321)


* Trame 2295 :

* Requête : GET /css/style-wide.min.css HTTP/1.1

* Réponse : 200 OK (texte/css)(trame: 2315)



###  Images

* Image 2378 :

* Requête : GET /css/images/banner.svg HTTP/1.1

* Réponse : 200 OK (image/svg+xml)(trame:2571)



* Image 2379 :

* Request : GET /css/images/header-major-on-light.svg HTTP/1.1

* Réponse : 200 OK (image/svg+xml)(trame:2572)



### Favicon

* Trame 2573 :

* Requête : GET /favicon.ico HTTP/1.1

* Réponse : 200 OK (image/x-icon)(trame: 2592)



### Images alternatives

* Trame 2574 :

* Requête : GET /css/images/header-major-on-dark.svg HTTP/1.1

* Réponse : 200 OK (trame: 2594)

## 3.Observations

Toutes les demandes ont reçu une réponse positive (200 OK).

La séquence des demandes suit un modèle standard : HTML principal, JavaScript, CSS, images.

Le client (192.168.0.40) interagit avec un seul serveur (146.190.62.39).

Principalement de requetes GET.
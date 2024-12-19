# 3.3. Le World Wide Web

Le World Wide Web (WWW) est un réseau de documents et de ressources interconnectés, accessibles via l'internet. Il repose sur les protocoles HTTP/HTTPS pour la communication, permettant aux utilisateurs d'accéder au contenu formaté en HTML.

 Il est composé de :

* URI
* HTML
* HTTP
* Serveurs Web


## URI

1. Schéma (:)

2. Champ d’autorité (/,?,#)

3. Chemin d’accès vers le document

4. Query (?)

5. Fragment (#)

![Screenshot 2024-12-19 193929](https://github.com/user-attachments/assets/deb4a3bf-8f79-47ae-926a-f04428841965)


## HTML
Le HyperText Markup language est un langage standardisé pour echanger des documents.
Characterisé par des balises `< >`
## HTTP
HyperText Transfer Protocol est la base du transfert de données sur le World Wide Web, où les documents hypertextes contiennent des liens vers d'autres ressources auxquelles les utilisateurs peuvent facilement accéder.

Les ports utilisé sont:

* Port 80 (HTTP)
* Port 443 (HTTPS via TLS)

### Structure d'une requête HTTP :

Ligne de requête : Includes:

Méthode : Type de demande (par exemple, GET, POST).

URI : Chemin d'accès à la ressource demandée.

Version HTTP : Indique la version (par exemple, HTTP/1.1).

En-têtes : Métadonnées facultatives (par exemple, l'en-tête Host est obligatoire dans HTTP/1.1).

Corps (facultatif) : Données envoyées avec la demande.

### Structure de la réponse HTTP :

Ligne d'état : Includes:

Version HTTP : Version utilisée dans la réponse.

Code d'état : Code numérique (par exemple, 200, 404).

Message d'état : Texte expliquant le code d'état.

En-têtes : Métadonnées relatives à la réponse.

Corps : Contenu de la ressource.

### Codes d'état :

1xx : Information (par exemple, 101 Switching Protocols).

2xx : Succès (par exemple, 200 OK, 201 Created).

3xx : Redirection (par exemple, 301 Moved Permanently).

4xx : Erreurs du client (par exemple, 400 Bad Request, 404 Not Found).

5xx : Erreurs du serveur (par exemple, 500 Internal Server Error).

## The evolution of HTTP :
### HTTP 0.9 (1989):

Proposée par Tim Berners-Lee, cette première version ne supportait que la méthode GET.
Il n'y avait pas de gestion d'en-tête ou de statut.
La réponse était un simple fichier HTML.

### HTTP/1.0 (1996):

Introduction de méthodes supplémentaires, d'en-têtes et de lignes d'état.
Bien qu'utilisable pour l'échange de divers formats de fichiers, il n'était pas normalisé et souffrait de problèmes d'interopérabilité.

### HTTP/1.1 (1997) :

Version normalisée comportant plusieurs améliorations majeures :
Connexions persistantes pour éviter les ouvertures et fermetures répétées.
Négociation du contenu (langue, encodage).
Hébergement multiple via le champ Host.
Pipelining (peu utilisé) permettant l'envoi simultané de plusieurs requêtes, limité par la séquentialité des réponses.

### Développements notables :
* HTTPS (1994) : Sécurisation des échanges via SSL/TLS.
* WebDAV (1997) : Extension pour l'édition collaborative et la gestion de documents à distance.
* REST API : Modèle d'accès à des ressources via des URI avec des verbes HTTP standards (GET, POST, etc.), souvent en JSON.

### HTTP/2 (2015) :

Répond aux limitations de performance de HTTP/1.1 avec :
* Le codage binaire pour une plus grande efficacité.
* Le multiplexage pour traiter plusieurs requêtes simultanées sans contrainte d'ordre.
* Compression des en-têtes.
* La poussée du serveur pour envoyer des ressources avant qu'elles ne soient demandées (pas largement adoptée).
* Rétrocompatibilité avec HTTP/1.1.

### HTTP/3 (2018) :

Basé sur le protocole QUIC qui fonctionne au-dessus de UDP, il améliore la performance grâce à :
* Établissement plus rapide des connexions (évite le handshake TCP).
* Résilience face aux changements de réseau.
* Chiffrement intégré via QUIC/TLS, réduisant le temps de connexion.

## Serveurs Web
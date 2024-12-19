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

3. Codes d'état :

1xx : Information (par exemple, 101 Switching Protocols).

2xx : Succès (par exemple, 200 OK, 201 Created).

3xx : Redirection (par exemple, 301 Moved Permanently).

4xx : Erreurs du client (par exemple, 400 Bad Request, 404 Not Found).

5xx : Erreurs du serveur (par exemple, 500 Internal Server Error).

## Serveurs Web
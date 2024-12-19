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

Une requête HTTP se compose de trois éléments principaux :

1. Première ligne de la requête :

* Méthode HTTP : Indique l'action à réaliser (par exemple, GET, POST, PUT, DELETE, etc.).
* URI (Uniform Resource Identifier) : Spécifie la ressource ou le document demandé.

* Version d'HTTP : Indique la version du protocole HTTP utilisée (par exemple, HTTP/1.1, HTTP/2).

2. En-tête de la requête : Contient des paramètres supplémentaires sous forme de paires nom-valeur. L'en-tête peut inclure des informations telles que le type de contenu, le type d'encodage, les cookies, etc. À partir de HTTP/1.1, l'en-tête doit obligatoirement inclure le champ "Host", qui indique l'hôte du serveur. L'en-tête se termine par une ligne vide.

3. Document MIME (facultatif) : Ce peut être un corps de la requête, par exemple lors d'une requête POST ou PUT, où des données supplémentaires (comme un formulaire ou un fichier) sont envoyées avec la requête.

### Structure de la réponse HTTP :

1. Première ligne de la réponse (ou ligne de statut) :

* Version HTTP : Indique la version du protocole HTTP utilisée par le serveur (par exemple, HTTP/1.1, HTTP/2).

* Code de statut : Un numéro à trois chiffres indiquant le résultat de la requête. Les codes sont classés en cinq catégories :

1xx : Informations (ex : 100 - Continue)

2xx : Succès (ex : 200 - OK)

3xx : Redirections (ex : 301 - Moved Permanently)

4xx : Erreurs côté client (ex : 404 - Not Found)

5xx : Erreurs côté serveur (ex : 500 - Internal Server Error)

* Message de statut : Une brève description du code de statut (par exemple, "OK" pour le code 200).

2. En-tête de la réponse : Contient des informations supplémentaires sur la réponse, comme le type de contenu, la longueur du contenu, les cookies, les informations de cache, etc. Chaque champ d'en-tête est une paire nom-valeur, et l'en-tête se termine par une ligne vide.

3. Corps de la réponse (facultatif) : Le contenu réel de la réponse, qui peut être du texte, des fichiers, des images, ou d'autres données. Le corps est souvent absent dans les réponses de type 1xx ou 3xx, mais il est présent dans les réponses 2xx (par exemple, lorsque le serveur renvoie une page HTML).


## L'évolution de HTTP :
### HTTP 0.9 (1989):

La première version ne prenait en charge que les méthodes GET.
Pas d'en-tête ni de message d'état.
La réponse est qu'un fichier HTML.

### HTTP/1.0 (1996):

Introduit des méthodes multiples, des en-têtes et des lignes d'etats.
Peut être utilisé pour échanger différents formats de fichiers, mais n'est pas normalisé et présente des problèmes d'interopérabilité.

### HTTP/1.1 (1997) :

Version standardisé avec quelques améliorations importantes :
Connexions persistantes pour éviter les répétitions d'ouverture/fermeture.
Négociation du contenu (langue, encodage).
Plusieurs hôtes disponibles dans le champ Host.
Le pipelining (rarement utilisé) permet d'envoyer plusieurs requêtes simultanément, mais avec un ordre de réponse limité.

### Développements notables :
* HTTPS (1994) : Sécurisation des échanges via SSL/TLS.
* WebDAV (1997) : Suite étendue de publication collaborative et de gestion de documents à distance.
* REST API : Le modèle utilise des URI et des méthodes HTTP (GET, POST, PUT, DELETE) pour échanger des données JSON entre client et serveur dans les architectures web modernes.

### HTTP/2 (2015) :

Répond aux limitations de performance de HTTP/1.1 avec :
* Codage binaire pour de meilleures performances.
* Traitement simultané de plusieurs requêtes dans n'importe quel ordre.
* Envoi de ressources au serveur avant la requête (peu utilisé).
* compatibilité HTTP/1.1.
* Compression des en-têtes.

### HTTP/3 (2018) :

Basé sur le protocole QUIC qui fonctionne au-dessus de UDP:
* Permet des connexions plus rapides (minimise les échanges TCP).
* Adaptabilité aux modifications du réseau.
* Cryptage QUIC/TLS intégré pour réduire la durée de la connexion.

## Serveurs Web
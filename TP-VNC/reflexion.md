# Questions de réflexion

[← Documentation du TP noVNC](README.md) · [Commandes](commandes.md) · [Accueil du projet](../README.md)

## 1. Quel est le rôle de Websockify dans l'architecture noVNC ?

noVNC s'exécute dans un navigateur, qui ne permet pas à une page Web d'ouvrir une connexion TCP quelconque. Or un serveur VNC attend du RFB directement sur TCP. **Websockify** est le proxy qui relie les deux :

- il accepte la connexion WebSocket du navigateur (port 6080) ;
- il ouvre une connexion TCP vers le serveur VNC (`localhost:5902`) ;
- il relaie les données dans les deux sens, sans interpréter le protocole RFB.

Il peut aussi servir les fichiers Web de noVNC. Il ne remplace pas le serveur VNC et n'apporte un chiffrement que si TLS est configuré.

## 2. Quelle différence existe-t-il entre noVNC et un client VNC natif ?

Un **client natif**, comme TigerVNC Viewer, est une application installée sur le système. Il se connecte directement au serveur VNC en TCP.

**noVNC** est un client écrit en JavaScript, chargé par le navigateur. Il communique par WebSocket et a besoin d'un intermédiaire tel que Websockify pour atteindre un serveur VNC classique.

Les deux parlent le protocole RFB. La différence porte sur l'environnement d'exécution, le transport et le déploiement. Le client natif offre généralement une meilleure intégration au système (raccourcis clavier, presse-papiers) et de meilleures performances.

## 3. Quels sont les avantages et les inconvénients de noVNC ?

| Avantages | Inconvénients |
|---|---|
| Aucun client à installer | Nécessite un proxy et un service Web à maintenir |
| Fonctionne sur différents systèmes avec un navigateur moderne | Couche intermédiaire pouvant ajouter de la latence |
| Accès par une simple URL | Performances dépendantes du navigateur et du réseau |
| Intégrable dans une application ou une console Web | Certains raccourcis sont captés par le navigateur ou le système |
| Un seul port Web à publier, compatible avec un proxy inverse | Surface d'attaque Web supplémentaire s'il est mal protégé |

## 4. Pourquoi utiliser un tunnel SSH ?

Le tunnel SSH encapsule le trafic dans une connexion chiffrée et authentifiée. Il apporte :

- la **confidentialité** : l'écran et les frappes ne sont pas lisibles sur le réseau ;
- l'**intégrité** : une modification des données en transit est détectée ;
- l'**authentification** : le client vérifie la clé du serveur, et le serveur vérifie l'utilisateur ;
- la **réduction de l'exposition** : seul le port 22 doit être accessible, à condition que les ports 5902 et 6080 soient limités à `localhost` ou filtrés par un pare-feu.

La protection couvre le trajet entre le Mac et la VM. Elle ne protège pas une machine déjà compromise.

## 5. Pourquoi une connexion HTTP sans HTTPS présente-t-elle des risques ?

HTTP ne chiffre pas les échanges et n'authentifie pas le serveur. De même, un WebSocket `ws://` n'est pas chiffré. Un attaquant placé sur le chemin réseau peut :

- **écouter** le trafic, et ainsi reconstituer l'écran ou les frappes, y compris des secrets saisis dans la session ;
- **modifier** les pages et le code JavaScript, par exemple pour capturer le mot de passe ;
- **usurper** le serveur ou détourner la session (attaque de l'homme du milieu).

L'authentification VNC classique repose sur un défi-réponse : le mot de passe n'est pas envoyé en clair, mais le mécanisme est faible (limité à 8 caractères, exposé aux attaques hors ligne) et ne chiffre pas la session.

**HTTPS** (avec `wss://`) chiffre les échanges, protège leur intégrité et authentifie le serveur par un certificat. Un tunnel SSH est une autre solution : le HTTP vers `localhost` circule alors entre les deux machines à l'intérieur du canal chiffré.

Le projet est divisé en deux parties distincte: La partie réseau (Serveur) et la partie interface (Projet).

La partie Réseau est divisée en 3 principaux fichiers
- Server.py configure django
- backend/RobotsServer.py contient le code du serveur en lui même.
- backend/game/games.py contient la fonction d'execution.


La partie interface est divisées en plusieurs fichiers .kv

Les fichiers Acceuil/boutique/inventaire/PagedeCode .kv contiennent le frontend, cad toute la partie visible de l'interface tel que le positionnement et l'affichage.

tank.kv est utilisée uniquement par le programme de combat pour afficher le combat des tanks.

main.py contient toute la partie backend, toutes les fonctions appelée par le programme. Malheureusement nous n'avons pas réussis a coordonner les variables entre elles dans les modules différent ce qui a résulté en un seul programme main monstrueux.

database.py est juste utilisée pour faciliter le programme de connection.

clients.py contient tout ce qu'il pour la liaison client-serveur, y compris l'addresse pour se connecter au serveur a personnaliser.

##  Capture

[[/images/interface_combat.png]]
[[/images/interface_boutique.png]]
[[/images/interface_de_combat.png]]

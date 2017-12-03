## **Utilisation de l'application**

Tutoriel:
ASSUREZ VOUS D'AVOIR UN FICHIER 'combat.txt' AVEC VOTRE SCRIPT DANS LE DOSSIER DU JEU.

Lancer l'application, si l'application ne se lance pas (bloquée sur l'icone kivy launcher) verifier l'addresse et le port en en tête du fichier clients.py. 

Une fois le programme lancé vous etes invité a vous connecter tout de suite. a/a est un utilisateur par défaut.
Pour créér un compte, tapez directement le nom/mot de passe voulu et appuyez sur le bouton créé un compte.

Une fois le jeu lancé vous etes équipé des objets de bases. Appuyez sur "combat" et votre script sera envoyé au serveur qui traitera, sauvegardera votre script et le lancera contre d'autres utilisateurs aléatoirement.

Par défaut quelques utilisateurs de "a" à "d" existent sur le serveur avec un script de base.

Une fois le combat finit (assurez d'avoir le resultat qui s'affiche) appuyez sur le coté droit pour sortir de la fenetre.
Vous gagnez 10 $  par combat. Une fois assez d'argent obtenu, vous pouvez allez a la boutique pour acheter un équipement au choix : 

-Cannon augmente dégat et portée, mais aussi le coup en points d'action.
-Armure augmente l'armure.
-Chenilles augmente le mouvement
-Systemes augmente le nombre de points d'actions. Nécéssaire pour les cannons lourds.

N'oubliez pas d'équiper ensuite votre achat dans l'onglet approprié.


## **format des fichiers de configuration**

clients.py contient l'addresse et le port du serveur auquel il doit se connecter en en-tête
combat.txt est le fichier script python utilisé par votre tank pour combattre.
backend/robotserver.py de la partie réseau contient l'addresse d'écoute du serveur.

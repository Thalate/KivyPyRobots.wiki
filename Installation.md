## **Outils nécessaires pour lancer l'application**

### Kivy Launcher

Pour lancer l'application sur mobile , il est nécessaire d'avoir Kivy Launcher.
Kivy Launcher est un lanceur d'application générique Kivy disponible gratuitement sur Play Store.
Il suffit de le télécharger sur Google Play.
Une fois ceci fait, créer un dossier nommé `Kivy` dans votre dossier de base de téléphone (ou se situe les dossiers Download,Pictures,DCIM...), et déplacer le dossier du programme dedans.

Tout programme utilisé par Kivy Launcher doit contenir un fichier `android.txt` et avoir son fichier principal doit être nommé "main.py".


### Serveur
Le serveur doit être lancé depuis un ordinateur:

Il faut tout d'abord lancer le script `init.sh` du dossier Serveur qui crée la base de donnée.
Ensuite il suffit de lancer la commande :

`python server.py`

Il peut être necessaire pour permettre au serveur de communiquer avec internet de modifier les paramètre du routeur en lui indiquant de renvoyer les communication qu'il recoit sur le port 2006 vers la machine hôte du serveur sur le port 2006 ( cf : https://www.howtogeek.com/66214/how-to-forward-ports-on-your-router/ )

### Client

Il faut modifier la ligne `HOST = '127.0.0.1'` dans clients.py : il faut remplacer l'addresse ip 127.0.0.1 par l'addresse ou le serveur est connecté.

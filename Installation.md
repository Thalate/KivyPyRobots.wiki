## **Outils nécessaires pour lancer l'application**

### Kivy Launcher

Pour lancer l'application sur mobile , il est nécessaire d'avoir Kivy Launcher.
Kivy Launcher est un lanceur d'application générique Kivy disponible gratuitement sur Play Store.
Il suffit de le télécharger et de lancer l'application avec. 


### Serveur
Il faut tout d'abord lancer le scripte `init.sh`.
Ensuite il suffit de lancer la commande :

`python server.py`

Il peut être necesaire pour permettre au serveur de communiquer avec internet de modifier les paramètre du routeur en lui indiquant de renvoyer les communication qu'il recoit sur le port 2006 vers la machine hôte du serveur sur le port 2006 ( cf : https://www.howtogeek.com/66214/how-to-forward-ports-on-your-router/ )

### Client
Il faut modifier la ligne `HOST = '127.0.0.1'` dans clients.py : il faut remplacer l'addresse ip 127.0.0.1 par l'addresse du serveur

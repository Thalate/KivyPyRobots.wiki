## General:

* Modulariser toutes les fonctions de l'interface en fichiers séparés (groupe de code séparé par des ###)

## Serveur

* Sécuriser la transmission des mots de passe (cette dernière s'effectuant actuellement en claire)
* Assurer la bonne fermeture de la connection coté client
* S'affranchir de l'utilisation de Django en utilisant une autre bibliotheque pour gérer la base de donnée

## Auto-complétion

* Corriger l'auto-suggestion pour la première lettre d'une nouvelle ligne
* Améliorer le système du 'backspace', c'est à dire que l'auto-complétion continue après que l'utilisateur décide d'effacer une lettre
* Empêcher la ligne actuelle de devenir invisible après une erreur d'index ('IndexError') quand une lettre d'un mot à auto-compléter ne lui appartient pas
* Réussir à auto-compléter les mots avec un bouton dans l'interface graphique et non une lettre dans le clavier de l'interface mobile
* Réussir à implémenter le code de l'auto-complétion dans le code principale de l'application

## Acceuil

* Finir le bouton de selection de script (remplace la destination du fichier script plutot que "combat.txt")
* L'affichage de combat est une version approximative à une taille de fenêtre générale aux téléphones. Elle peux ne pas afficher correctement sur un trés grand écran.

## Inventaire/Boutique
* Changer les icone inventaire/boutique d'objets non/déjà acheté en une icone générique.
* Ajouter des Objets différents à l'inventaire/boutique. (les coordonner avec le serveur.)
* Faire appel aux fonctions de vérifications des objets achetés/équipés lors du changement de page (caroussel+boutons) plutôt qu'en fonction de fond.
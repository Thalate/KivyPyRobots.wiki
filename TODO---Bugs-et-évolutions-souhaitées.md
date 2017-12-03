## Serveur

* Sécuriser la transmission des mots de passe (cette dernière s'effectuant actuellement en claire)
* Assurer la bonne fermeture de la connection coté client
* S'affranchir de l'utilisation de Django en utilisant une autre bibliotheque pour gérer la base de donnée

## Auto-complétion

* Corriger l'auto-suggestion pour la première lettre d'une nouvelle ligne
* Améliorer le système du 'backspace', c'est à dire que l'auto-complétion continue après que l'utilisateur décide d'effacer une lettre
* Empêcher la ligne actuelle de devenir invisible après une erreur d'index ('IndexError') quand une lettre d'un mot à auto-compléter ne lui appartient pas
* Réussir à auto-complété les mots avec un bouton dans l'interface graphique et non une lettre dans le clavier de l'interface mobile
* Réussir à implémenter le code de l'auto-complétion dans le code principale de l'application
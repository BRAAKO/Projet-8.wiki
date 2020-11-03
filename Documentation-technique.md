### Introduction

L'application comporte les fichiers suivants :
- app.js
- controller.js
- helper.js
- model.js
- store.js
- template.js
- view.js
- ControllerSpec.js

Elle est tournée MVC ou Modèle-Vue-Contrôleur, c'est-à-dire composé de trois types de modules ayant trois responsabilités différentes : les modèles, les vues et les contrôleurs ;
- Un modèle (model.js) qui contient les données à afficher
- Une vue (view.js) qui contient la présentation de l'interface graphique
- Un contrôleur (controller.js) qui contient la logique concernant les actions effectuées par l'utilisateur

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/b/b2/Mod%C3%A8le-vue-contr%C3%B4leur_%28MVC%29_-_fr.png/370px-Mod%C3%A8le-vue-contr%C3%B4leur_%28MVC%29_-_fr.png">

En résumé, lorsqu'un client envoie une requête à l'application :

- la requête envoyée depuis la vue est analysée par le contrôleur
- le contrôleur demande au modèle approprié d'effectuer les traitements et notifie à la vue que la requête est traitée
- la vue notifiée fait une requête au modèle pour se mettre à jour (par exemple affiche le résultat du traitement via le modèle)

### I.	App.js

- `new Todo()`<br>
_line 18_ : Créé une nouvelle Todo List.
- `setView()` <br>
_line 20_ : Ajoute la route de la page dans l'url.



### II.	Controller.js

- `setView` <br>
_line 54_ : Charge et initialise la vue.
- `showAll` <br>
_line 64_ : Obtient tous les éléments et les charges dans la todo-list.
- `showActive` <br>
_line 74_ : Rend toutes les tâches actives.
- `showCompleted` <br>
_line 84_ : Rend toutes les tâches complétées.
- `addItem` <br>
_line 95_ : Ajoute un élément.
- `editItem` <br>
_line 111_ : Déclenche le mode d'édition des éléments.
- `editItemSave` <br>
_line 121_ : Termine le mode d'édition d'élément avec succès.
- `editItemCancel` <br>
_line 144_ : Annule le mode d'édition des éléments.
- `removeItem` <br>
_line 158_ : Supprime un élément du DOM et du stockage.
- `removeCompletedItems` <br>
_line 181_ : Supprime tous les éléments terminés du DOM et du stockage.
- `toggleComplete` <br>
_line 201_ : Met à jour l'élément stocké en fonction de l'état de la case à cocher.
- `toggleAll` <br>
_line 219_ : Bascule l'état d'activation / désactivation de toutes les cases à cocher et l'exhaustivité des modèles.
- `_updateCount` <br>
_line 234_ : Met à jour les éléments de la page qui changent en fonction du nombre de tâches restant.
- `_filter` <br>
_line 252_ : Re-filtre les éléments de todo, en fonction de l'itinéraire actif.
- `_updateFilterState` <br>
_line 271_ : Met simplement à jour les états sélectionnés du navigateur de filtre.


### III.	Helper.js

- `qs` <br>
_line 6_ : Récupère l'élément par le sélecteur CSS (querySelector).
- `qsa` <br>
_line 9_ : Récupère l'élément par le sélecteur CSS (querySelectorAll).
- `$on` <br>
_line 14_ : Enveloppe l'addEventListener. 
- `$delegate` <br>
_line 20_ : Attache un gestionnaire à l'événement pour tous les éléments qui correspondent au sélecteur, maintenant ou dans le futur, en fonction d'un élément racine.
- `$parent` <br>
_line 39_ : Trouve le parent de l'élément avec le nom de balise donné.


### IV.	Model.js

- `create` <br>
_line 20_ : Crée un nouveau modèle de todo.
- `read` <br>
_line 47_ : Recherche et renvoie un modèle stocké. Si aucune requête n'est donnée, il retournera simplement tout. Si vous passez une chaîne ou un nombre, il recherchera l'ID du modèle à trouver. Enfin, vous pouvez lui passer un objet à comparer.
- `update` <br>
_line 70_ : Met à jour un modèle en lui attribuant un ID, des données à mettre à jour et un rappel à déclencher lorsque la mise à jour est terminée.
- `remove` <br>
_line 80_ : Supprime un modèle du stockage.
- `removeAll` <br>
_line 89_ : Supprime toutes les données du stockage.
- `getCount` <br>
_line 96_ : Renvoie le nombre de tous les todos.


### V.	Store.js

- `find` <br>
_line 42_ : Recherche des éléments en fonction d'une requête donnée en tant qu'objet JavaScript.
- `findAll` <br>
_line 64_ : Récupérera toutes les données de la collection.
- `save` <br>
_line 77_ : Sauvegardera les données fournies dans la base de données. Si aucun élément n'existe, il créera un nouvel élément, sinon il mettra simplement à jour les propriétés d'un élément existant.
- `remove` <br>
_line 117_ : Supprimera un item du store en fonction de son identifiant.
- `drop` <br>
_line 143_ : Va abandonner tout le stockage et recommencer à zéro.

### VI.	Template.js

- `show` <br>
_line 60_ : Crée une chaîne HTML <li> et la renvoie pour la placer dans l'application.
- `itemCounter` <br>
_line 91_ : Affiche un compteur du nombre de tâches qu'il reste à accomplir.
- `clearCompletedButton` <br>
_line 103_ : Met à jour le texte dans le bouton "Clear Completed".


### VII.	View.js

- `_removeItem` <br>
_line 30_ : Supprime la todo en fonction de l'ID.
- `_clearCompletedButton` <br>
_line 38_ : Masque les éléments terminés.
- `_setFilter` <br>
_line 43_ : Indique la page actuelle.
- `_elementComplete` <br>
_line 48_ : Test si l'élément est terminé.
- `_editItem` <br>
_line 61_ : Éditer un élément.
- `_editItemDone` <br>
_line 78_ : Remplace l'ancien élément par celui édité.
- `render` <br>
_line 95_ : Retourne les éléments dans le DOM.
- `_itemId` <br>
_line 136_ : Ajoute un ID à l'élément.
- `_bindItemEditDone` <br>
_line 141_ : Valide l'édition d'un élément.
- `_bindItemEditCancel` <br>
_line 161_ : Annule l'édition d'un élément.
- `bind` <br>
_line 173_ : Fait le lien entre les méthodes du Controller et les éléments du View.


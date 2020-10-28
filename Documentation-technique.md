Intro
-	MVC
-	Langage utilisé

Utilité des différents fichiers

I.	App.js

- `new Todo()` _(app.js, ligne 18)_<br>
Créé une nouvelle Todo List.
- `setView()` <br>
Ajoute la route de la page dans l'url.



### II.	Controller.js

- `setView` <br>
Charge et initialise la vue.
- `showAll` <br>
Obtient tous les éléments et les charges dans la todo-list.
- `showActive` <br>
Rend toutes les tâches actives.
- `showCompleted` <br>
Rend toutes les tâches complétées.
- `addItem` <br>
Ajoute un élément.
- `editItem` <br>
Déclenche le mode d'édition des éléments.
- `editItemSave` <br>
Termine le mode d'édition d'élément avec succès.
- `editItemCancel` <br>
Annule le mode d'édition des éléments.
- `removeItem` <br>
Supprime un élément du DOM et du stockage.
- `removeCompletedItems` <br>
Supprime tous les éléments terminés du DOM et du stockage.
- `toggleComplete` <br>
Met à jour l'élément stocké en fonction de l'état de la case à cocher.
- `toggleAll` <br>
Bascule l'état d'activation / désactivation de toutes les cases à cocher et l'exhaustivité des modèles.
- `_updateCount` <br>
Met à jour les éléments de la page qui changent en fonction du nombre de tâches restant.
- `_filter` <br>
Re-filtre les éléments de todo, en fonction de l'itinéraire actif.
- `_updateFilterState` <br>
Met simplement à jour les états sélectionnés du navigateur de filtre.


III.	Helper.js

- `qs` <br>
Récupère l'élément par le sélecteur CSS (querySelector).
- `qsa` <br>
Récupère l'élément par le sélecteur CSS (querySelectorAll).
- `$on` <br>
Enveloppe l'addEventListener. 
- `$delegate` <br>
Attache un gestionnaire à l'événement pour tous les éléments qui correspondent au sélecteur, maintenant ou dans le futur, en fonction d'un élément racine.
- `$parent` <br>
Trouve le parent de l'élément avec le nom de balise donné.


IV.	Model.js

- `create` <br>
Crée un nouveau modèle de todo.
- `read` <br>
Recherche et renvoie un modèle stocké. Si aucune requête n'est donnée, il retournera simplement tout. Si vous passez une chaîne ou un nombre, il recherchera l'ID du modèle à trouver. Enfin, vous pouvez lui passer un objet à comparer.
- `update` <br>
Met à jour un modèle en lui attribuant un ID, des données à mettre à jour et un rappel à déclencher lorsque la mise à jour est terminée.
- `remove` <br>
Supprime un modèle du stockage.
- `removeAll` <br>
Supprime toutes les données du stockage.
- `getCount` <br>
Renvoie le nombre de tous les todos.


V.	Store.js

- `find` <br>
Recherche des éléments en fonction d'une requête donnée en tant qu'objet JavaScript.
- `findAll` <br>
Récupérera toutes les données de la collection.
- `save` <br>
Sauvegardera les données fournies dans la base de données. Si aucun élément n'existe, il créera un nouvel élément, sinon il mettra simplement à jour les propriétés d'un élément existant.
- `remove` <br>
Supprimera un item du store en fonction de son identifiant.
- `drop` <br>
Va abandonner tout le stockage et recommencer à zéro.

VI.	Template.js

- `show` <br>
Crée une chaîne HTML <li> et la renvoie pour la placer dans l'application.
- `itemCounter` <br>
Affiche un compteur du nombre de tâches qu'il reste à accomplir.
- `clearCompletedButton` <br>
Met à jour le texte dans le bouton "Clear Completed".


VII.	View.js

- `_removeItem` <br>
Supprime la todo en fonction de l'ID.
- `_clearCompletedButton` <br>
Masque les éléments terminés.
- `_setFilter` <br>
Indique la page actuelle.
- `_elementComplete` <br>
Test si l'élément est terminé.
- `_editItem` <br>
Éditer un élément.
- `_editItemDone` <br>
Remplace l'ancien élément par celui édité.
- `render` <br>
Retourne les éléments dans le DOM.
- `_itemId` <br>
Ajoute un ID à l'élément.
- `_bindItemEditDone` <br>
Valide l'édition d'un élément.
- `_bindItemEditCancel` <br>
Annule l'édition d'un élément.
- `bind` <br>
Fait le lien entre les méthodes du Controller et les éléments du View.


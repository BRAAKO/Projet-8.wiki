### I. Benchmark

<img src="https://github.com/BRAAKO/Projet-8/blob/master/TodoListMe/TodoListMe1.png" alt="TodoListMe">

Voici l'aspect de l'application TodoListMe.

<img src="https://github.com/BRAAKO/Projet-8/blob/master/TodoListMe/TodoListMe2.png" alt="TodoListMe-responsive">

Et voici le responsive de l'application.

Nous allons commencer par énumérer les côtés positifs et les côtés négatifs de TodoListMe.

Points forts : 
- Fonctionnalités de l'application

Points faibles : 
- Application surchargée
- Choix des couleurs / mise en page
- Responsive du site

### II. Utilisation de "Lighthouse" dans la console du navigateur Chrome

<img src="https://github.com/BRAAKO/Projet-8/blob/master/TodoListMe/Global.png" alt="Global">

Plusieurs catégories pour cet audit : 
- Performance
- Accessibilité
- Les meilleurs pratiques
- SEO ("Search Engine Optimization" ou "Optimisation pour les moteurs de recherche")
- Application
- Publicités

Les différentes catégories sont évaluées sur un total de 100 ;
- 0-49 est en rouge (faible)
- 50-89 est en orange (correct)
- 90-100 (performant / optimisé)

A. Performance

<img src="https://github.com/BRAAKO/Projet-8/blob/master/TodoListMe/Performance1.png" alt="Performance1">

La note de la performance est égale à 58. Ce n'est pas très bon, il y a plusieurs choses pour améliorer cette performance.

<img src="https://github.com/BRAAKO/Projet-8/blob/master/TodoListMe/Performance2.png" alt="Performance2">

Augmenter la rapidité : 
- changer le format des images
- supprimer les ressources qui bloquent le rendue.

<img src="https://github.com/BRAAKO/Projet-8/blob/master/TodoListMe/Performance3.png" alt="Performance3">

B. Accessibility

<img src="https://github.com/BRAAKO/Projet-8/blob/master/TodoListMe/Accessibility1.png" alt="Accessibility">

59% de réussite, c'est un point de plus que pour la performance.

Plusieurs choses à améliorer :
- ratio de contraste de premier plan et d'arrière plan insuffisant
- images qui n'ont pas d'attribut [alt]
- élément <html> qui n'ont pas d'attribut [lang]
- éléments <frame> ou <iframe> n'ont pas de titres

<img src="https://github.com/BRAAKO/Projet-8/blob/master/TodoListMe/Accessibility2.png" alt="Accessibility2">

Plusieurs points positifs : 
- [id] unique
- page bien structuré avec un titre et des repères

C. Best Pratices

<img src="https://github.com/BRAAKO/Projet-8/blob/master/TodoListMe/Best-pratices1.png" alt="Best-pratices1">

La note monte un peu avec 64/100, la meilleure depuis le début.

Pour améliorer cette note, les améliorations possibles sont : 
- utiliser un HTTPS 
- sécuriser les librairies JavaScript (4 vulnérabilités détectées)
- améliorer la résolution des images
- régler les erreurs dans la console

<img src="https://github.com/BRAAKO/Projet-8/blob/master/TodoListMe/Best-pratices2.png" alt="Best-pratices2">

Ici, les côtés positifs.

D. SEO

<img src="https://github.com/BRAAKO/Projet-8/blob/master/TodoListMe/SEO1.png" alt="SEO1">

70

<img src="https://github.com/BRAAKO/Projet-8/blob/master/TodoListMe/SEO2.png" alt="SEO2">

E. Progressive Web App

<img src="https://github.com/BRAAKO/Projet-8/blob/master/TodoListMe/PWA1.png" alt="PWA1">

Non noté.

Beaucoup de choses à revoir : 
- charger l'application sur les mobiles (trop lente et non interactive).
- problème de la sécurité (l'url n'utilise pas de HTTPS mais un HTTP classique, comme dit plus haut)

<img src="https://github.com/BRAAKO/Projet-8/blob/master/TodoListMe/PWA2.png" alt="PWA2">

F. Publisher Ads

<img src="https://github.com/BRAAKO/Projet-8/blob/master/TodoListMe/Publisher-ads.png" alt="Publisher-ads">

94

### III. Comparaison avec notre application

### IV. Scaling

### V. Résumé
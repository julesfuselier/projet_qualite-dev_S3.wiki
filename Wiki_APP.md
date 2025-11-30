# Présentation des modèles de conception
## Objet Composite
### Introduction 
Le modèle de conception **Composite** permet de manipuler de la même manière les objets simples que les objets composés. Nous créons donc une structure d'objets facile à comprendre réduisant ainsi le risque d'erreur du code. <br>
Pour mieux comprendre ce modèle de conception, nous vous proposons un simple exemple ; <br>
Un arbre complet représenterait l'ensemble de la structure (la hiérarchie d'objet). Dans cet arbre, les feuilles sont les objets simples (elles ne contiennent pas d'autres objets) et les branches sont les objets composites (elles continentes des feuilles). L'objectif du modèle de conception est de traiter les feuilles et les branches de la même manière grâce à une interface commune. 


### Objectifs du modèle
Comme vu précédemment l'objectif de ce pattern est de : 
* Unifier le code (l'interface) des objets simples et composites
* Traiter la hiérarchie complète comme un seul objet

### Structure du modèle
Ce modèle de conception se compose de 3 rôles principaux : 
* l'interface (ou classe abstraite) qui gère les opérations communes de la hiérarchie
* les feuilles, objets simples (sans sous-compostant), qui implémentent les opérations de l'interface
* les composites, objets complexes (avec sous-compostants ; eux-mêmes feuille ou composite), qui changent certaines méthodes pour les adapter au fait qu'ils aient des enfants (pour le parcours par exemple)

### Avantages
- Manipulation facile dans une hiérarchie complexe
- Ajout de nouveaux composants 
- Flexibilité 
- Extensibilité

### Inconvénients 
- Gestion d'objets complexes
- Mise en oeuvre difficile

### Exemple d'une implémentation en Java 



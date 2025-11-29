# Présentation des modèles de conception
## Objet Composite
### Introduction 
Le modèle de conception **Composite** permet de manipuler de la même manière les objets simples que les objets composés. Nous créons donc une structure d'objets facile à comprendre réduisant ainsi le risque d'erreur du code. <br>
Pour mieux comprendre ce modèle de conception, nous vous proposons un simple exemple ; <br>
Un arbre complet représenterait l'ensemble de la structure (la hiérarchie d'objet). Dans cet arbre, les feuilles sont les objets simples (elles ne contiennent pas d'autres objets) et les branches sont les objets composites (elles continentes des feuilles). L'objectif du modèle de conception est de traiter les feuilles et les branches de la même manière grâce à une interface commune. 


### Objectifs du pattern
Comme vu précédemment l'objectif de ce pattern est de : 
* Unifier le code (l'interface) des objets simples et composites
* Traiter la hiérarchie complète comme un seul objet


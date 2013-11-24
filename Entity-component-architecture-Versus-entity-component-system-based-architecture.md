Effacer ce paragraphe une fois que tout le monde l'a lu:
Je propose que l'on se serve de cette page pour discuter de l'architecture generale de l'engine, plus particulierement du debat qu'il y a entre Paul et Cesar concernant le type d'archi entity/component.

## Resume
Une archi Entity Component (on l'ecrira EC) place les methodes, et l'update au sein de components.
Une archi Entity Component System Based (on l'ecrira ECSB) considere les components comme de simples data structures, contenant des donnees, sans methodes ou fonction d'update. Les systemes se chargent de traiter le entites qui rassemblent les components necessaires.

## EC
### Point positifs
### Points negatifs

## ECSB
Les entites ne sont qu'un sac de components.
Les components ne sont qu'un sac de donnees.
Les systemes se chargent de traiter les donnees des components.

Les systemes on de pre-requis : ils ne traitent que les entites qui reunissent X component de Y types. Par exemple, le system `VelocitySystem` ne traitera que les entites ayant au moins un component `Velocity`. Le system `CollisionResponse` se servira lui aussi du component `Velocity` pour calculer la reponse de collision par exemple.

Ce type d'architecture se base sur le postula selon lequel :
Ce n'est pas un aspect de l'objet qui defini son comportement, mais les multiples aspects de celui-ci (plusieurs components)
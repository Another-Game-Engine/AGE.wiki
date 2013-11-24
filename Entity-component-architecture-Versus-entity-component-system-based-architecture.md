Effacer ce paragraphe une fois que tout le monde l'a lu:
Je propose que l'on se serve de cette page pour discuter de l'architecture generale de l'engine, plus particulierement du debat qu'il y a entre Paul et Cesar concernant le type d'archi entity/component.

## Resume
Une archi Entity Component (on l'ecrira EC) place les methodes, et l'update au sein de components.
Une archi Entity Component System Based (on l'ecrira ECSB) considere les components comme de simples data structures, contenant des donnees, sans methodes ou fonction d'update. Les systemes se chargent de traiter le entites qui rassemblent les components necessaires.

## ECSB
Les entites ne sont qu'un sac de components.
Les components ne sont qu'un sac de donnees.
Les systemes se chargent de traiter les donnees des components.

Les systemes ont des pre-requis : ils ne traitent que les entites qui reunissent X components de Y types. Par exemple, le system `VelocitySystem` ne traitera que les entites ayant au moins un component `Velocity`. Le system `CollisionResponse` se servira lui aussi du component `Velocity` pour calculer la reponse de collision par exemple.

Ce type d'architecture se base sur le postula selon lequel :
Ce n'est pas un aspect de l'objet qui defini son comportement, mais les multiples aspects de celui-ci (plusieurs components). Par exemple si la velocite est un component, pourra en decouler plusieurs comportements en association avec d'autres components :
- Velocite + position -> deplacement
- Velocite + son -> son (exemple un moteur de voiture qui ne fera pas le meme son en fonction de la vitesse)
- Velocite + damage + collider -> dommage effectue lors d'une collision
- etc etc

Nous comprenons donc bien que le component ne dicte pas le comportement mais que ce sont les differentes combinaisons de components qui definirons le comportement final de l'objet.

Ce sont les sytemes qui definissent les comportements.

Si nous prenons l'exemple de Unity3D qui ressemble beaucoup plus (du moins dans son utilisation - je ne sais pas ce qu'il y a exactement derriere) a une archi de type EC qu'a une ECSB, les scripts sont des components. Les components vont donc definir le comportement de l'objet auquels ils appartiennent.
Nous trouverons donc souvent dans un script Unity `gameObject.getComponent<ComponentName>()->doIt();`.
Si l'objet en question n'a pas de component `ComponentName`, l'appelle de cette fonction ne sert a rien.

Imaginons que nous ayons jeu dans lequel la scene peu changer du tout au tout (ex : salle avec gravite -> faille dans la salle, l'air s'en echappe et nous nous retrouvons dans l'espace avec tout les objets qui etaient dans la salle), il faudra dynamiquement retirer les components scripts de tout les objets ayant un comportement precis dans le milieu "navette spaciale" pour les remplacer par des components script decrivant leur comportement dans l'espace.
Prenons un autre exemple : imaginons un jeu inspire de Fez, avec un vu 2D du monde et des passages en 3D. Si les components dictent les regles d'affichages, il faudra modifier ces derniers a chaque passage de type de rendu (oui oui, c'est pas vraiment un bon exemple, c'est surtout des modifs dans la camera etc).

Si l'on se place d'un point de vu ECSB. Nous ne modifions jamais les components, mais les regles qui dictent comportements.

Un autre probleme de l'approche EC est l'ordre d'update des components.
Si l'on decide de traiter les components dans cet ordre par exemple :
- Update de la velocite
- Update de la rotation
- Update du scale
- Update de l'animation
- Detection des collisions
- Resolution des collisions
- Draw

Nous sommes d'accords pour dire qu'il faut dans un premier temps updater tout les components susceptibles de modifier la position, la taille et la rotation de l'objet avant de proceder a la detection et resolution des collisions.

Nous devons par consequent nous y prendre ainsi
Updater chaque component pour chaque entite :

	for (auto &component : allPossibleComponentInOrderOfPriority)
	{
		for (auto &e : entities)
		{
			if (e.hasComponent())
			{
				e.updateComponent(component);
			}
		}
	}

Si nous updatons tout les components de chaques entites nos detections de collisions serons biaisees car nous pourrions detecter une collision avec une entite qui n'a pas encore ete updatee.

Vous pourriez remarquer que l'exemple des collisions est un mauvais exemple, car il vous semble mauvais de considerer la gestion des collisions dans un component. Que cette derniere est geree par le game engine a un moment X de la boucle d'update, apres avoir update chaque position.
Je vous repondrais a cela qu'un etat de gestion des comportements des entites detache des components n'est rien d'autre qu'un systeme.

Nous pourrions opposer a l'architecture ECSB : "Comment les sytemes peuvent avoir connaissance des entites a traiter et celles a ne pas traiter ? Chaque systeme itere sur toute la liste des entites et regarde une par une si il peut les traiter ? Cela fait un nombre d'iteration enorme !!! Si il y a 20 systemes et 1000 entites, nous montont a 20 000 iterations par update !!!"

Certe, mais il existe des techniques nous permettant d'eviter ce genre de probleme.
Par exemple en utilisant un system de publisher/subscriber.
Les systemes subscribe aux events "entite X ajoute le component Y" pour les components qui les interesse. Si l'entite X rassemble tout les component necessaire au systeme, il l'ajoute a sa liste d'entite a traiter. Inversement pour les component retires.
Les entites n'auront plus qu'a publier un message a chaque ajout/retrait de component. Ce message sera automatiquement delivre au systemes interesses.

Ainsi, dans une telle architecture ECSB, tout se resume a ordonner les systemes dans le bon ordre exemple (exemple a l arrache) :
- System d'update des velocites
- System d'update des rotations
- System d'update des scales
- System de partitionnement de l'espace
- System de detection des collisions
- System de resolution des collisions
- System de draw pour les elements 3D
- System de draw pour les elements 2D, GUI etc

Si il y a un changement radical dans le jeu : exemple navette spaciale explose et tout les objets du monde se retrouvent dans l'espace. On ne modifiera pas les components mais les systemes, pour que ces derniers dictent de lois de comportement approprie au nouvel environnement.

N'hesitez pas a completer cet article !


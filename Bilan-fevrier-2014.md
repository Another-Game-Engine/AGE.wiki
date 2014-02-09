# Le game engine

## Ce qui a ete fait

Le coeur du moteur a ete mis en place. Celui-ci repose sur une architecture de type _Entity Component System Based_ :
* Chaque objet est une _Entite_. Elle est composee :
 * D'une matrice de transformation locale
 * D'une matrice de transformation globale
 * D'un identifiant unique
 * D'une liste de _Tags_
 * D'une serie de _Composants_ (_Components_)
 * Les entites sont serializables (XML, JSON, Binaries)
* Les _Composants_ ou _Components_ sont de simples structures, utilisees pour empacter des donnees.
 * Par exemple, un composant _ForceDeRotation_ pourra ressembler a ca
 * `struct ForceDeRotation : public ComponentBase<ForceDeRotation>
{
    glm::vec3 force;
}
`
 * Les _Components_ ont tous un id unique, definie a la compilation.
 * Les _Components_ sont ranges dans un `vector` dans les _Entities_ a l'index correspondant a leur ID.
 * Les _Components_ n'ont pas de methodes particulieres influencant le comportement de l'engine.
 * Les _Components_ sont tous serialisable (JSON, XML, Binaries).
* Les _Systems_ regissent le comportement du moteur. La logique du jeu sera encapsule dans ces derniers.
 * Les _Systems_ surveillent les entites presentent dans le jeux et leur appliques differentes transformations.
 * Chaque _System_ traite un type d'entite. Il effectue un tri en fonction des _Components_ qu'elles contiennent et des tags qui leur sont attribues.
 * Par exemple un System `RotationForceSystem` surveillera les entites contenant un _Component_ `RotationForce`.
 * La fonction d`update des system est appele selon un ordre defini par le programmeur. Ainsi, par exemple, a chaque tour de boucle ils pourront etre appeles dans cet ordre :
  1.  `RotationForceSystem` traitera toutes les entites concernees leur appliquera une transformation.
  2.  `FreeFlyControllerSystem` s`occupera de mettre a jour l`entite contenant un _component_ `Camera` et `FreeFlyController`.
  3.  `DrawSystem` se chargera de dessiner a l'ecran les entites contenant un _component_ `Mesh`.

Les entites et les system sont contenu au sein de scenes.

Il est possible de faire tourner plusieurs scenes au sein du meme jeu. Ce qui permet par exemple d'inclure un second jeu au sein du jeu.

Un `dependencies injector` permet d'injecter des dependance au sein du game engine. Cela offre une tres grande flexibilite et simplifie grandement la portabilite. En effet les dependances sont pour leur quasi totalite, des interfaces.

Les _systems_ et sont informes des changement effectues dans les entites par le biais d'events.
La communication par events repose sur l'implementation d'un pattern de type _PubSub_ extremement flexible.

Un assets manager a ete developpe. Il permet de serialiser les assets (mesh visuels, meshs de collisions, textures, skybox, materials) sous un format optimise pour le moteur. Les mesh de collisions sont generes a partir des mesh d'affichage au prealable simplifies.

L'ensemble des objets sont serializable et une scene peut tres facilement etre sauvegardee et rechargee.

Le moteur physique _Bullet_ a ete integre au coeur du game engine pour la gestion des collisions et des rigides body. Des fonctions simples de raycast on ete implementes, permettant de faire des requete dans l'espace.

_FMOD_ a ete integre au moteur ainsi que des _Components_ de type _Sound Emitter_ et _Sound Listener_.
Le moteur supporte les sons 3D.

## Les difficultes rencontrees

Nous utilisons Visual Studio 2013. Ce dernier ne supporte pas les dernieres fonctionnalites du C++11 ce qui nous a pose de nombreux probleme particulierement concernant la serialisation.  Les problemes ont ete contourne de maniere temporaire en attendant une mise a jour de l'outil.

Nous rencontrons encore des problemes avec certains meshs de collisions. Cela est du a l'utilisation de mesh de rendu pour la generation des meshs de collisions. Le probleme est difficilement resolvable, il faudrait pour cela beneficier du travail d'un professionnel de la modelisation 3D qui serait capable de nous exporter directement de son logiciel de modelisation, d'une part un mesh et rendu et de l'autre, un simplifie de collision.

Nous utilisons beaucoup de template C++ ce qui rend le binding LUA assez complique. Nous pensons abandonner l'idee d'integrer le LUA a notre engine.

## Ce qu'il reste a faire

Le game engine etant deja bien avance, il serait raisonnable de s'attaquer dorennavant a l'implementation gameplay de maniere a mettre a l'epreuve l'architecture.

Il reste beaucoup de travail de nettoyage et polishing du code.

L'architecture a ete concue de maniere a etre la plus optimisee possible. Il reste cependant beaucoup de tests de performance a effectuer dessus.

# l'engine graphique

## Ce qui a ete fait

Plusieurs optimisation géré par OpenGL on été mis en place : UBO, VBO, VAO, FBO.
Un système de vertex manager permettant certaine optimisation au niveau de la mémoire.
Plusieurs Shaders on était mis en place comme celui de light, de bump mapping et de normal mapping ect.


## Les problemes rencontres

Difficulté de debugage au niveau des shaders

## Ce qu'il reste a faire

Finir le shader de shadow mapping, et la gestion des lights en Tile Foward rendering.
Retravailler la pipeline de rendu.
Gestion des animations.
Faire une surcouche au niveau de la gestion des Shader
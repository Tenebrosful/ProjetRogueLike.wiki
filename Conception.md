# Synthèse

Le projet Rogue Like consiste en un jeu du genre du même nom, qui devra donc contenir les éléments de celui-ci. Pour cela, notre jeu contiendra un personnage, traversant différents étages dont les salles, bien qu’à la structure prédéfinie, auront leurs placement et leurs apparition randomisées afin d’avoir à chaque partie une expérience différente.

Le jeu se déroulera dans un univers dont le thème sera la cuisine-fantaisie, le personnage que contrôlera le joueur parcourra des étages où apparaîtront différents monstre, dont l’objectif sera de venir à bout d’une manière où d’une autre, certains ennemis demanderont d’être vaincu tandis que d’autres pourront être rassasiés grâce aux différents plats qu’aura fait le joueur grâce aux ingrédient qu’il aura préalablement collecter.

L’exploration se fera en temps réel, le joueur se déplacera à sa guise dans l’étage, jusqu’à que celui-ci rentre en collision avec un adversaire, une phase de combat au tour par tour démarrera donc, les ennemis aliments donneront des ingrédients une fois vaincu qui seront ajoutés à l’inventaire du joueur, tandis que les ennemis qui n’en sont pas auront la possibilités d’être nourris, les récompenses obtenus à la fin du combat dépendent donc de la manière dont le joueur à choisi de gérer ce dernier.

Comme dit précédemment, le joueur disposera d’un inventaire, où il pourra utiliser ses objets de différentes manières, ses plats pouvant être utilisés sur les adversaires pour mettre fin au combat pourront également être utilisés sur lui afin de lui accorder différents bonus comme du soin par exemple.

En fin de partie, si le joueur parvient au bout du jeu, son temps (qui sera enregistré grâce à un chronomètre en jeu) sera sauvegardé dans une base de donnée, il pourra donc voir son temps comparé à celui des autres joueurs.
Si le joueur décide en cours de partie de la continuer plus tard, il aura la possibilité de sauvegarder pour la reprendre plus tard.


# Définition du projet

## Caractéristiques

### Nom

### Style Graphique

#### Univers

* Fantaisie
* Culinaire

### Système de jeu

#### Hors combat

Le joueur sera libre de se déplacer en temps réel en dehors des combats afin d'explorer la zone, interagir avec des PNJs ou lancer des combats.

#### En combat

Les combats se déroulerons au tour par tour.

### Nombre de joueur

Le jeu sera uniquement un jeu Solo.

### Contrôles

#### Souris

La souris pourra être utilisée pour sélection d'actions que cela soit en combat ou hors combat lors d'intéraction avec l'interface du jeu.

#### Clavier

Le clavier sera essentiellement utilisé pour le déplacement du personne avec en supplément des raccourcis claviers pour accéder à l'interface. 

### Interface

#### Timer In-Game

Afin de contenter toutes personnes voulant mesurer ses prouesses aux autres joueurs et pour les speedrunners, un timer In-Game sera ajouté retirant les temps de chargements.

## Définition du projet

### Must have

#### Système de combat

* Tour par tour
* Compétences
* Combinaisons (recettes)
* Objets
 - Équipements
 - Ingrédients
 - Consommables
* Rassasiement ou élimination des ennemis
 - Système de run Génocide / Pacifiste
 - Récompenses différentes en fonction de l'approche

#### Génération récursive

* Système de zone
* Génération aléatoire parmi une liste de paternes créés
* Génération avec seed

#### Tableau de résumé de la partie

* Objets obtenus
* Nombre d'étage
* Montres rassasiés
* Monstres tués

#### Système de sauvegarde régulier

* À tous les tours durant les combats
* Changements d'étage hors combat

### Should have

#### Tableau des records

#### Système de pause

### Could have

#### Possibilité de jouer sans être connecté

#### Plusieurs personnages jouables

### Will not have

#### Coopération

#### 3D
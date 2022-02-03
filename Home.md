Bienvenue sur le Wiki du Projet Rogue-Like 👏  !

# Qu'est-ce que le Projet Rogue Like ?

Le Projet Rogue Like est un projet tutoré par l'enseignant [Alexandre Leroux](https://github.com/sherpa1 "Profil Github") et réalisé par [Armand Perignon](https://github.com/HARM-and "Profil Github"), [Clement Boulet](https://github.com/Boulet-Clement "Profil Github"), [Hugo Bernard](https://github.com/Tenebrosful "Profil Github"), [Nathan Laouer](https://github.com/Morphewo "Profil Github") et [Tristan Blot](https://github.com/blot32u "Profil Github").

Le concept de base du sujet était de réaliser 
> Un jeu de type "Rogue Like" consistant à déplacer un personnage à travers
plusieurs niveaux dans lesquels seront placés des ennemis et des items (bonus / malus).
>
> Les scènes du jeu seront des labyrinthes générés aléatoirement, avec une difficulté
croissante.
>
> Vous réaliserez les fonctionnalités de gaming en ligne qui accompagneront le jeu (ex :
création de compte, historique, récompenses…).
>
> Vous serez force de proposition (gaming, fonctionnalités, design, technologies,
architecture…).

# Évolution et adaptation au sujet

## Synthèse

Le projet Rogue Like consiste en un jeu du genre du même nom, qui devra donc contenir les éléments de celui-ci. Pour cela, notre jeu contiendra un personnage, traversant différents étages dont les salles, bien qu’à la structure prédéfinie, auront leurs placement et leurs apparition randomisées afin d’avoir à chaque partie une expérience différente.

Le jeu se déroulera dans un univers dont le thème sera la cuisine-fantaisie, le personnage que contrôlera le joueur parcourra des étages où apparaîtront différents monstre, dont l’objectif sera de venir à bout d’une manière où d’une autre, certains ennemis demanderont d’être vaincu tandis que d’autres pourront être rassasiés grâce aux différents plats qu’aura fait le joueur grâce aux ingrédient qu’il aura préalablement collecter.

L’exploration se fera en temps réel, le joueur se déplacera à sa guise dans l’étage, jusqu’à que celui-ci rentre en collision avec un adversaire, une phase de combat au tour par tour démarrera donc, les ennemis aliments donneront des ingrédients une fois vaincu qui seront ajoutés à l’inventaire du joueur, tandis que les ennemis qui n’en sont pas auront la possibilités d’être nourris, les récompenses obtenus à la fin du combat dépendent donc de la manière dont le joueur à choisi de gérer ce dernier.

Comme dit précédemment, le joueur disposera d’un inventaire, où il pourra utiliser ses objets de différentes manières, ses plats pouvant être utilisés sur les adversaires pour mettre fin au combat pourront également être utilisés sur lui afin de lui accorder différents bonus comme du soin par exemple.

En fin de partie, si le joueur parvient au bout du jeu, son temps (qui sera enregistré grâce à un chronomètre en jeu) sera sauvegardé dans une base de donnée, il pourra donc voir son temps comparé à celui des autres joueurs. Si le joueur décide en cours de partie de la continuer plus tard, il aura la possibilité de sauvegarder pour la reprendre plus tard.

## Conception détaillée
- [[Analyse MoSCoW]]
- [[Cas d'utilisations]]
- [[Cartographie des récits utilisateurs]]
- [[Concept Art]]
- [[Définition du projet]]
- [[Diagrammes d'activités]]
- [Étude de l'existant](https://trello.com/b/PRp1kLO1/existant-rogue-like)
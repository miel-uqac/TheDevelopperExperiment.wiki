# Scénario de recherche

## Objectifs

Le but est d'étudier l'impact d'écrans supplémentaires avec des points de vue différents lors de la réalisation de tâches de développement en VR. 

## Scénario expérimental

### Participants

Développeurs expérimentés ou novices avec une familiarité avec la VR ou des moteurs comme Unity/Godot.

### Matériels

* Une scène de développement VR (type Godot ou Unity) dans laquelle le développeur peut manipuler des objets, ajuster des composants, ou modifier des comportements simples.

* Casque VR avec tracking des mains.

* Écrans intégrés dans la scène simulant différentes caméras (vue de dessus, latérale, première personne, etc.).

## Conditions expérimentales

### Sans aide

* Le participant accomplit une série de tâches sans aucun point de vue secondaire.

* Il ne peut voir que depuis sa propre position dans la scène VR.

* Il n'a pas de collisions avec certains obstacles : il peut parfois intéragir avec un objet à travers un mur.

### Avec aides visuelles

Le même participant refait les mêmes tâches (dans un ordre différent avec différentes solutions), mais cette fois il a accès à plusieurs points de vue secondaires :

* Écrans flottants dans l’espace (du dessus, sur le côté...)

* Miroirs virtuels

## Tâches à réaliser 

### Tâche 1 : Placement précis d'objets

**Objectif** : Placer un certains nombres de cubes dans les emplacements appropriés

**Détail** :

* Chaque cube doit être inséré dans le bon socle par sa couleur.

* Certains socles sont cachés derrière des obstacles.

* Le participant doit se déplacer ou ajuster son point de vue.

* La tâche se termine quand le participant à placer un certain nombre de cube dans les socles

**Compétences mobilisées** : repérage spatial, précision motrice

**Mise en situation** : Un développeur construit le décor de la scène de son jeu en temps réel et doit donc placer des objets à des endroits précis pour la construire.

**Implémentation** : Le joueur se tient au milieu de 3 tables en forme de U. Il est debout/assis (?) et sur la table en face de lui, il y a un point de spawn et un bouton pour valider (?). Sur la table à sa droite, il y a un simple mur sur la longueur de la table, et sur sa gauche, il y a un mur en forme de L. L'écran sera placé derrière la table avec le bouton (?).

![image](https://github.com/user-attachments/assets/404f30ed-e60e-432a-ac82-e998cb7e8b20)

10-15 cubes vont apparaître sur le point de spawn et une zone de placement apparaîtra quelques part dans la scène sur l'une des trois tables. Le participant devra alors placer le cube dans la zone avec le plus de précision possible et valider ensuite le placement en appuyant sur le bouton. 

**Ecrans** : Vue du dessus pour pouvoir trouver l'emplacement des élèments plus rapidement, et pour s'aider à faire un placement plus précis. 

---

### Tâche 2 : Débogage d'une erreur visuelle

**Objectif** : Trouver trois erreurs dans une scène construite (un objet mal placé, un évènement visuel mal exécuté et un évènement sonore mal joué).

**Détail** :

* Une scène déjà construite est présentée au participant. Il y a trois erreurs dans celle-ci.

* Le participant a accès à une image/plan de la scène comme elle devrait être. (?)

* Une succession d'évènements ce présente à lui (visuels et sonores).

* Il peut interragir avec les objets de l'environnement pour les faire réagir (?).

* Le participant doit identifier et corriger l’objet fautif en le pointant avec le curseur.

* La correction est faites automatiquement (?).

**Compétences mobilisées** : observation, comparaison visuelle et sonore, repérage d’erreur

**Mise en situation** : Un développeur a une scène déjà construite par un de ses collègues, mais il y a une erreur dans celle-ci (objet mal placé/séquence du jeu qui n'est pas clair...). Le développeur doit alors identifier l'élèment fautif pour le corriger.

---

### Tâche 3 : Interaction indirecte (hors champ de vision)

**Objectif** : Intéragir avec un objet dont l'effet n'est pas dans le champ de vision.

**Détail** :

* Le participant doit manipuler un objet qui a une réaction en dehors du champ de vision, derrière le participant par exemple.

* Il peut utiliser des écrans pour voir ce qu'il se passe derrière lui.

**Compétences mobilisées** : projection mentale, coordination œil-main, adaptation à l’interface

**Mise en situation** : Un développeur fait un jeu en multijoueur. Dans le jeu, lorsqu'un joueur fait une action dans un côté de la pièce, l'autre joueur en voit la réaction dans son côté de la pièce. Le but est que les deux joueurs communiquent pour trouver la solution. 
Le développeur doit alors tester si le mécanisme fonctionne alors qu'il est seul.

**Implémentation** : Le participant se trouve entre 2 tables : une devant lui, une un peu plus loin derrière lui. Sur la table devant lui se trouve trois boutons sans distinctions spéciales. A sa droite, il y a un document lui indiquant une suite de couleurs (ex : rouge, bleue, vert) avec chaque mot écrit dans sa couleur. Sur la table derrière lui, se trouve 3 cubes. Lorsqu'on appuye sur un des boutons, la couleur du cube correspondant change dans un ordre précis (ex : rouge puis jaune puis orange puis rouge etc.). 
L'écran potentiel serait placé à droite du participant.

![image](https://github.com/user-attachments/assets/305cdbe1-176c-4c06-b954-941f9d394123)

Le but du participant est d'appuyer sur les boutons pour trouver la bonne combinaison de couleur indiqué par le document. 

**Ecrans** : L'écran affichera les trois cubes derrière le participant.

---

### Tâche 4 : Reproduction d’une structure mémorisée

 **Objectif** : Reproduire un petit agencement 3D vu au début du test.

 **Détail** :

  * Un modèle est montré 5 secondes au début (ex : empilement de blocs).

  * Le participant doit ensuite le recréer sans revoir l’exemple.

**Compétences mobilisées** : mémoire visuo-spatiale, construction 3D

## Données à mesurer

**Quantitatif :** Temps de réalisation et nombres d'erreurs

**Qualitatif :** Questionnaire post-tâche

**Observations :** Observations faites durant le test, comparaisons entre les deux conditions

## Hypothèses

* Les aides visuelles aident à compléter les tâches plus facilement et plus rapidement

* Les vues secondaires peuvent d'abord désaçonner les participants mais ils s'habituent au fur et à mesure

* Les différents points de vue rendent la réalisation des tâches plus confortable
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

**Setup** : Le participant est devant une table avec une zone de spawn. Derrière la zone de spawn, se trouve un promontoire avec 3 étages.

- Vue du dessus de la scène :  

![image](https://github.com/user-attachments/assets/f0669e4b-2bd5-4c27-b4c7-6d3a4495fbe7)

- Promontoire avec un exemple de zone de placement : 

![image](https://github.com/user-attachments/assets/e1aee928-e805-4e79-ad92-36f01c126488)

**Déroulement** : 

1. Le participant arrive devant la scène avec les instructions de la tâche.

2. Il valide les instructions. 

> Avec écran : Le participant choisit le point de vue qu'il veut avoir sur la scène.

3. Un objet en forme de L apparaît dans la zone de spawn et une zone fantôme apparaît sur le promontoire.

4. La participant met alors l'objet le plus précisément possible dans la zone fantôme.

5. Lorsque l'objet est assez prêt, la tâche de reset.

6. Elle recommence avec 10-15 objets.

**Données à mesurer** : Temps de réalisation et précision de chaque placement

---

### Tâche 2 : Débogage d'une erreur visuelle

**Objectif** : Trouver trois erreurs dans une scène construite (objets mal placés).

**Détail** :

* Une scène déjà construite est présentée au participant. Il y a trois erreurs dans celle-ci.

* Le participant doit identifier et corriger l’objet fautif en le pointant avec le curseur.

* La correction est faites automatiquement.

**Compétences mobilisées** : observation, comparaison visuelle, repérage d’erreur

**Mise en situation** : Un développeur a une scène déjà construite par un de ses collègues, mais il y a une erreur dans celle-ci (objet mal placé/séquence du jeu qui n'est pas clair...). Le développeur doit alors identifier l'élèment fautif pour le corriger.

**Setup** : Le participant se retrouve devant un table avec des objets flottants en demi-cercle au-dessus de celle-ci sur environ 4 rangées.

- Vue du dessus de la tâche (les cubes sont à titres indicatifs) : 

![image](https://github.com/user-attachments/assets/0aa3893b-51de-4631-8dc8-16a12e6c7c7d)

**Déroulement** : 

1. Le participant reçoit les instructions de la tâche et les valide. 

> Avec écran : Le participant choisit le point de vue qu'il veut avoir sur la scène.

2. La participant reçoit aléatoirement une des tâches suivantes : 

     a. Trouver un pavée parmi des cubes de différentes couleurs
     b. Trouver un objet avec une couleur différente parmi des objets avec une couleur similaire (ex : une légère variation de bleu)
     c. Trouver un objet mobile parmi des objets statique (ex : faible rotation)

3. Dans chacun des cas, le participant pointe avec son curseur l'objet qu'il pense est l'intrus. Il ne passe qu'à la tâche suivante que s'il réussit à trouver l'intrus (?).

4. La tâche se termine lorsque chacune des tâches précédentes est complétée.

**Données à mesurer** : Temps de réalisation et nombres d'erreurs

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

**Quantitatif :** Dépendent des tâches

**Qualitatif :** Questionnaire post-tâche

**Observations :** Observations faites durant le test, comparaisons entre les deux conditions

## Hypothèses

* Les aides visuelles aident à compléter les tâches plus facilement et plus rapidement

* Les vues secondaires peuvent d'abord désaçonner les participants mais ils s'habituent au fur et à mesure

* Les différents points de vue rendent la réalisation des tâches plus confortable
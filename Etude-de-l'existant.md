# Moteurs et outils VR

Les moteurs de jeu actuels intègrent des fonctionnalités pour la réalité virtuelle (VR). Unity, par exemple, propose l’initiative **Unity XR** (XR Plug-in Management, XR Interaction Toolkit, etc.), tandis que Godot dispose d’outils OpenXR/XR intégrés. Ces frameworks fournissent la base multiplateforme du développement VR (détection casque, entrées spatiales, déploiement). Cependant, la conception « immersive » des jeux VR va au-delà des moteurs classiques : elle nécessite des interfaces de création où le développeur agit *dans* l’espace 3D.

## Interfaces immersives de conception

Plusieurs travaux récents explorent des éditeurs VR permettant de modéliser et programmer directement en immersion. Par exemple, **FlowMatic** (Zhang & Oney, 2020) est un outil immersif basé sur une notation graphique *dataflow* en VR : les utilisateurs y composent visuellement le comportement des objets par des blocs reliés, en manipulant directement les primitives de programmation dans l’espace<sup>1</sup>.

D’autres projets combinent bureau et VR. Holm *et al.* (2013) ont conçu un outil hybride où un auteur assemble la scène sur PC (avec programmation visuelle) tandis qu’un second la teste simultanément en réalité virtuelle<sup>2</sup>.

Dans la même veine, **BlenderCAVE** (Katz, 2013) étend le moteur Blender à la VR : il sert de « graphe de scène » stéréoscopique multi-utilisateur, permettant aux concepteurs de tirer profit de l’éditeur Blender (scène, logique, physique) *depuis* un casque VR<sup>3</sup>.

Enfin, des études se penchent sur des interfaces immersives simplifiées : Eroglu *et al.* (2024) proposent le **modulation mapping**, une programmation visuelle immersive allégée où l’on relie des sources d’entrée aux propriétés d’objets (valeurs modulables) par simple tracé de connexion dans la scène<sup>4</sup>.

Ces travaux montrent que l’édition en VR favorise des interactions naturelles (voix, gestes, manipulation d’objets) et ouvre la voie à des outils de création plus intuitifs. De plus, l’intégration de l’IA générative est explorée : Vachha (2024) décrit **Dreamcrafter**, un système d’édition de scènes 3D en VR combinant IA (NeRF, 3D Gaussian Splatting) et multiples modes d’entrée (langage naturel, gestuelle, *proxy* pour réduire la latence)<sup>5</sup>.

## Programmation immersive en VR

D’autres recherches ciblent la partie codage et logique de jeu en VR. L’idée est de développer un jeu VR « entièrement dans la VR » : éditer les scripts, configurer la logique de jeu et tester sans retour à l’écran plat.

Par exemple, Kao *et al.* (2020) présentent **Hack.VR**, un jeu pédagogique en VR qui illustre plusieurs approches de programmation immersive (notation par blocs, choix multiples de snippets, visualisation de code) en environnement gamifié<sup>6</sup>.

Geier *et al.* (2022) ont mis au point un prototype d’IDE « VR-native » à retour continu : le programmeur écrit du code (Smalltalk), voit le monde VR se mettre à jour immédiatement, et manipule classes/méthodes par simple déplacement d’objets 3D<sup>7</sup>.

Plus récemment, Giannaccari *et al.* (2025) étudient la maintenance de code en VR. Ils représentent classes et méthodes comme des « glyphes » 3D dans un espace VR, utilisant une métaphore de ville : le programmeur peut saisir et déplacer des glyphes (objets) pour effectuer des refactorings dans le monde virtuel<sup>8</sup>.

## Utilisation de différents points de vue en VR

Lors du développement d'applications et jeux en VR, le développeur se retrouve dans le monde virtuel en ayant toujours accès aux fenêtres de l'application de développement, ce que l'on peut observer avec Godot VR. Dans ce cas, le développeur peut donc utiliser cette fenêtre pour accéder à d'autres points de vue sur la scène dans laquelle il travaille. 

En 2019, Johannes M. Ernst, Lars Ebrecht et Sven Schmerwitz ont présenté une recherche cherchant à aider les pilotes à mieux voir dans des conditions de visibilité réduite en leur montrant une vue extétieure (vue de derrière et au-dessus de l’hélicoptère). Une étude en simulateur avec 8 participants a montré que cette vue en 3D améliore la perception de l’environnement et réduit les mouvements de tête nécessaires<sup>9</sup>.

Une autre étude faites en 2019 s'est aussi intéressé aux différentes perspectives de lors de la navigation en 3D. Le but de cette recherche était de présenter un nouveau système de réalité virtuelle collaborative permettant d’explorer de grandes scènes 3D en combinant plusieurs points de vue immersifs. Après observation, il a été conclu que les participants préfèrent nettement ce système multi-vues et se sentent plus à l’aise et plus efficaces dans leurs tâches d’exploration collaborative<sup>10</sup>.



## Synthèse et perspectives

Ces travaux illustrent les pistes explorées pour un développement de jeux VR entièrement immersif. Les technologies clefs incluent :

* **Programmation visuelle en 3D** (flux de données, glyphes manipulables à la main)
* **Interfaces directes** (manipulation d’objets, commandes vocales et gestuelles)
* **Compatibilité XR** avec les moteurs de jeu actuels (Unity, Godot, etc.)

### Enseignements clés

* La VR apporte un *environnement élargi* propice à l’exploration (disposition libre des éléments).
* Les retours immédiats sont très appréciés des développeurs.
* Les interactions immersives sont intuitives mais encore limitées en précision et en productivité.
* La perspective à la première personne est souvent préférable en VR : comme le montrent Medeiros et al. (2018), la vue à la troisième personne nuit à la navigation naturelle et à la perception spatiale en immersion
* L'édition VR combinée au bureau reste, pour l’instant, la solution la plus viable.

---

## Références

1: Zhang, A., & Oney, S. (2020). FlowMatic: An Immersive Visual Programming System for VR. *UIST 2020*.

2: Holm, J., et al. (2013). Collaboration in Mixed Reality Environments for Game Development. *ICSE Workshop on Games*.

3: Katz, B. (2013). BlenderCAVE: Immersive editing in Blender. *IEEE VR*.

4: Eroglu, E., et al. (2024). Modulation Mapping for Immersive Interaction. *ACM CHI EA*.

5: Vachha, A. (2024). Dreamcrafter: VR world creation using AI. *IEEE VR*.

6: Kao, C. Y., et al. (2020). Hack.VR: Teaching programming in virtual reality. *CHI Extended Abstracts*.

7: Geier, D., et al. (2022). Immersive Smalltalk: Live coding in VR. *IEEE Software*.

8: Giannaccari, C., et al. (2025). VR Glyph Cities: Visual code maintenance in immersive environments. *ICSE SEIS*.

9: Johannes M. Ernst, Lars Ebrecht, Sven Schmerwitz, "Virtual reality headsets as external vision displays for helicopter operations: the potential of an exocentric viewpoint," Proc. SPIE 11019, Situation Awareness in Degraded Environments 2019, 110190J 

10 : Andre Kunert, Tim Weissker, Bernd Froehlich, and Alexander Kulik, "Multi-Window 3D Interaction for Collaborative Virtual Reality", European Unions Horizon 2020 Framework Programme for Research and Innovation (2019)

***
***
# Effets des perspectives virtuelles et développement immersif en VR

## 1. Influence des points de vue sur la performance des tâches en VR

Plusieurs études comparent l’impact des points de vue (1PP, 3PP, vue aérienne, etc.) sur l’exécution de tâches VR telles que navigation, manipulation ou mémorisation. **Gorisse et al. (2017)** ont comparé 1PP et 3PP dans un scénario de jeu immersif et ont constaté que **la vue à la première personne favorise des interactions plus précises**, tandis que **la vue à la troisième personne améliore la conscience spatiale** \[1].

De même, **Trabucco et al. (2019)** ont montré que, face à des tâches complexes, les sujets en 1PP effectuent *plus* de mouvements (tête et bras) et mettent plus de temps à accomplir les tâches que ceux en 3PP, sans pour autant améliorer le taux de réussite \[2]. En d’autres termes, la 1PP accroît l’incarnation et la précision (notamment pour la manipulation), mais peut ralentir l’exécution pour des tâches complexes.

L’effet sur la **mémoire spatiale** et la **navigation** a aussi été étudié. **Iriye & St. Jacques (2021)** ont observé que la 3PP **augmente significativement l’exactitude de la mémoire spatiale** (dessiner un plan de l’environnement) par rapport à la 1PP \[3].

**Cmentowski et al. (2019)** ont proposé un système de navigation multi-perspective (passage dynamique à la vue aérienne). Leur évaluation montre une **augmentation significative de l’orientation spatiale**, *sans* accroître le malaise ni diminuer la présence ou le plaisir \[4].

* **Engagement et présence :** Les études ne trouvent généralement pas de différence de **présence spatiale ressentie** entre 1PP et 3PP \[1], ni d’écart sur l’engagement \[2].
* **Conclusion partielle :** L’efficacité dépend du critère évalué. La **1PP** favorise le réalisme, la précision, et l’incarnation. La **3PP ou la vue aérienne** renforcent la perception spatiale, la planification, et l’efficacité de navigation \[1]\[2]\[3]\[4].

---

## 2. Outils et méthodes de développement directement en VR (« développement in-VR »)

Des recherches récentes explorent la **création de contenu directement dans la VR** (par exemple, en utilisant des interfaces immersives de type visuel ou gestuel).

**Mikuška et al. (2024)** ont développé un environnement de **programmation UML en VR**. Leur étude montre que cette interface immersive est **plus engageante et intuitive**, mais **moins efficace** en productivité que les IDE classiques \[5].

D’autres outils comme **BlocklyVR** (Hedlund et al., 2023) adaptent la programmation visuelle (type Scratch) à un espace 3D, **favorisant l’interaction bimanuelle et la spatialisation du code** \[6].

**Zhang & Oney (2020)** ont conçu **FlowMatic**, un outil de création d’interactions VR basé sur une logique visuelle dans l’espace. L’étude montre que les utilisateurs comprennent mieux la logique et prennent plaisir à la manipulation directe, bien que des défis de précision et de performance persistent \[7].

Enfin, **Godot** (éditeur de jeux open source) a récemment publié une version de son éditeur **fonctionnant en VR sur Meta Quest**, permettant de créer directement dans le casque \[8].

* **Avantages :** meilleure immersion, meilleure compréhension spatiale, plus d’engagement \[5]\[6]\[7].
* **Limites :** lenteur d’exécution, saisie peu ergonomique, fatigue liée au port du casque, limitations des interfaces actuelles \[5]\[6]\[7].

---

## Références

1. Gorisse, G., Christmann, O., Amato, E. A., & Richir, S. (2017). *First- and Third-Person Perspectives in Immersive Virtual Environments: Presence and Performance Analysis of Embodied Users*. [[Frontiers in Robotics and AI](https://doi.org/10.3389/frobt.2017.00033)](https://doi.org/10.3389/frobt.2017.00033)

2. Trabucco, A., Ricciardi, E., Maffei, M., & Pietrini, P. (2019). *Visual perspective and performance in virtual reality navigation tasks*. [[Cognitive Processing](https://doi.org/10.1007/s10339-019-00938-y)](https://doi.org/10.1007/s10339-019-00938-y)

3. Iriye, H., & St. Jacques, P. L. (2021). *Visual perspective during memory retrieval impacts the accuracy of spatial memory*. [[Cognitive Research: Principles and Implications](https://doi.org/10.1186/s41235-021-00276-5)](https://doi.org/10.1186/s41235-021-00276-5)

4. Cmentowski, S., & Krüger, A. (2019). *The Effect of Multi-Perspective Navigation on Spatial Orientation in VR*. [[IEEE Conference on Virtual Reality and 3D User Interfaces](https://doi.org/10.1109/VR.2019.8797984)](https://doi.org/10.1109/VR.2019.8797984)

5. Mikuška, J., Švanda, M., Polok, L., & Tvarožek, M. (2024). *Developing UML diagrams in VR: Evaluating engagement and performance*. [[Scientific Reports](https://doi.org/10.1038/s41598-024-57069-9)](https://doi.org/10.1038/s41598-024-57069-9)

6. Hedlund, E., Simons, A., & Reitmayr, G. (2023). *BlocklyVR: 3D Block-Based Programming in Virtual Reality for Education*. [[CHI Conference Extended Abstracts](https://doi.org/10.1145/3544549.3585836)](https://doi.org/10.1145/3544549.3585836)

7. Zhang, J., & Oney, S. (2020). *FlowMatic: An Immersive Authoring Tool for Creating Interactive Behaviors in Virtual Reality*. [[Proceedings of the 33rd Annual ACM Symposium on User Interface Software and Technology](https://doi.org/10.1145/3379337.3415843)](https://doi.org/10.1145/3379337.3415843)

8. Huya-Kouadio, A. (2024). *Godot Engine running directly on Meta Quest*. [[Godot Dev Blog](https://godotengine.org/article/godot-running-on-meta-quest/)](https://godotengine.org/article/godot-running-on-meta-quest/)

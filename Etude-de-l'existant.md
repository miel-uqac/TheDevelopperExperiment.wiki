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
Très bien, je vais rechercher des articles scientifiques sur deux sujets :

1. Les effets de différents points de vue en réalité virtuelle (comme la vue du dessus, à la première personne, etc.) sur la performance lors de la réalisation de tâches.
2. Les études portant sur le développement d'applications ou de jeux vidéo **directement en VR** (développement "in-VR"), notamment avec des outils comme Godot VR ou Unity.

Je reviens vers toi dès que j’ai trouvé les résultats les plus pertinents.


# Effets des perspectives virtuelles et développement immersif en VR

## 1. Influence des points de vue sur la performance des tâches en VR

Plusieurs études comparent l’impact des points de vue (1PP, 3PP, vue aérienne, etc.) sur l’exécution de tâches VR telles que navigation, manipulation ou mémorisation. Gorisse et al. (2017) ont comparé 1PP et 3PP dans un scénario de jeu immersif et ont constaté que **la vue à la première personne favorise des interactions plus précises** tandis que **la vue à la troisième personne améliore la conscience spatiale**. De même, Trabucco et al. (2019) ont montré que, face à des tâches difficiles, les sujets en 1PP effectuent *plus* de mouvements (tête et bras) et mettent plus de temps à accomplir les tâches que ceux en 3PP, sans pour autant améliorer le taux de réussite. Autrement dit, la 1PP accroît l’incarnation et la précision (notamment pour la manipulation), mais peut ralentir l’exécution pour des tâches complexes.

Par ailleurs, l’effet sur la mémoire spatiale et la navigation a été étudié. Iriye et St. Jacques (2021) ont exploré la mémoire visuelle après encodage en 1PP vs 3PP. Ils rapportent **aucune différence pour la mémoire visuelle globale**, mais observent que la vue 3PP (plus étendue grâce à un champ de vision supérieur) **augmente significativement l’exactitude de la mémoire spatiale** (dessiner un plan de l’environnement) comparé à la 1PP. De même, Cmentowski et al. (2019) ont proposé un système de navigation multi-perspective (passage à la volée en vue aérienne/3PP). Leur évaluation indique une **augmentation significative de l’orientation spatiale** avec la vue aérienne, *sans* accroître le malaise (cybermaladresses) ni diminuer la présence ou le plaisir. En résumé, la perspective aérienne ou 3PP augmente la perception de l’espace et la mémoire spatiale, tandis que la 1PP tend à renforcer l’incarnation, la précision d’action et l’efficacité de manipulation.

* **Engagement et présence :** Les études ne trouvent généralement pas de différence de présence spatiale ressentie entre 1PP et 3PP, ni d’écart sur l’engagement ressenti.
* **Tâches spécifiques :** Pour des tâches de navigation, Cmentowski (2019) montre l’intérêt de vues combinées (passage à la 3PP/overhead) pour l’orientation. Pour la mémorisation d’environnements VR, Iriye (2021) note un avantage 3PP en termes de mémoire spatiale. Pour la manipulation guidée (visée, attrapage), la 1PP offre une meilleure précision.
* **Conclusion partielle :** L’efficacité dépend du critère évalué. Aucune perspective ne domine universellement : la **1PP** induit un sentiment d’incarnation et une précision accrue, tandis que la **3PP (ou vue du dessus)** apporte une meilleure compréhension de l’espace et réduit les déplacements inutiles. Les études notent en outre qu’aucune configuration ne garantit systématiquement un gain de performance sur tous les indicateurs (temps, succès, mouvements).

## 2. Outils et méthodes de développement directement en VR (« développement in-VR »)

Des travaux récents explorent la création d’applications/jeux **à l’intérieur même de la VR**, en utilisant des outils immersifs. Par exemple, Mikuška et al. (2024) ont développé un environnement de **programmation VR « live »** basé sur des diagrammes UML. Un test utilisateur (13 participants) a mis en évidence que cette interface était **plus engageante et intuitive** qu’un IDE classique, mais qu’elle était **nettement moins efficace en productivité (temps de saisie plus long)**. Autrement dit, programmer dans un espace VR peut augmenter l’engagement, mais au prix d’une productivité réduite dans l’état actuel.

D’autres travaux portent sur des interfaces de programmation visuelle ou de conception directement en VR. Par exemple, Hedlund et al. (2023) proposent **BlocklyVR**, un éditeur de code à blocs en 3D dans un environnement VR. Cet outil adapte l’interface Blockly en 3D et **favorise l’interaction spatiale à deux mains**, encourageant le mouvement et la manipulation directe des blocs de code. De même, Zhang et Oney (2020) ont présenté **FlowMatic**, un outil d’« authoring » immersif. FlowMatic permet aux utilisateurs de créer sur-le-champ des scènes VR interactives par une programmation visuelle dataflow : on connecte des briques logiques dans l’espace 3D pour définir le comportement des objets, en profitant de la manipulation directe et du retour immédiat que permet la VR. Ces approches démontrent qu’une **programmation déclarative ou par flux visuels en VR** est possible et souvent plus accessible aux débutants, même si des études utilisateurs notent encore des défis d’ergonomie et d’efficacité.

Par ailleurs, plusieurs outils commerciaux ou open source émergent pour le développement in-VR. Par exemple, Godot (moteur de jeu open-source) a récemment publié une version du **Godot Editor tournant nativement sur casque Meta Quest 3 et Pro**. Cette application permet de créer des jeux 2D/3D *directement dans le casque*, sans PC externe. De même, Unity et Unreal proposent des éditeurs VR ou des plugins (non académiquement évalués) pour construire des niveaux et des scènes en immersion. Enfin, des plateformes comme RealityFlow (outil Unity open-source multi-utilisateurs) visent à permettre l’édition collaborative en VR avec programmation visuelle synchronisée.

* **Avantages observés :** Ces environnements immersifs offrent un fort sentiment d’« être dans le monde » et permettent de manipuler objets et interfaces avec les mains (gestes). FlowMatic et RealityFlow par exemple, montrent qu’il est possible de définir des logiques interactives complexes directement en VR. Les utilisateurs rapportent souvent une meilleure compréhension spatiale du système qu’ils créent.
* **Limites constatées :** Plusieurs études soulignent que la productivité reste inférieure à celle d’un éditeur desktop. Mikuška et al. notent un *temps de réalisation* plus long des tâches de programmation en VR. Stancek et al. (2023) ont étudié un outil de conception logicielle collaboratif en VR et n’ont pas trouvé de gains d’efficacité ni de rappel supérieurs par rapport à un outil traditionnel, bien que les utilisateurs aient apprécié l’expérience immersive. Les causes évoquées incluent la lenteur de la saisie (clavier virtuel ou gestuel) et la fatigue liée au port du casque.
* **Exemples concrets :** Outre les prototypes de recherche (FlowMatic, BlocklyVR, VR IDE, etc.), on cite aussi des initiatives comme XRCoding (système de codage ludifié en VR) ou eDIVE (outil de création de contenu éducatif VR). Elles illustrent l’intérêt grandissant pour le développement immersif, bien que leurs évaluations formelles soient encore en cours.

En résumé, le développement « in-VR » est un champ émergent : les outils actuels montrent le potentiel d’une création plus intuitive et collaborative dans l’espace 3D. Néanmoins, les évaluations académiques soulignent souvent **un manque d’efficacité comparé aux méthodes classiques**, nécessitant des améliorations en interface (meilleur retour haptique, reconnaissance gestuelle, clavier multimodal…). Les bénéfices observés portent surtout sur l’augmentation de l’engagement, de la compréhension spatiale et de la satisfaction utilisateur.

**Sources :** Études et revues académiques sur la VR (Frontiers, BMC, Scientific Reports, CHI, ICSE, etc.), incluant notamment Gorisse et al. (2017), Trabucco et al. (2019), Iriye et St. Jacques (2021), Cmentowski et al. (2019), Mikuška et al. (2024), Hedlund et al. (2023), Zhang & Oney (2020), Huya‑Kouadio (Godot, 2024), Stancek et al. (2023), etc. Ces sources détaillent les applications étudiées, ainsi que les avantages et limites observés pour l’utilisateur et le développeur dans chaque contexte.

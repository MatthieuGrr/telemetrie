---
title: "Télémétrie"
description: "Le flux quotidien de Rosetta — veille robotique, embarqué et tech"
hide:
  - navigation
  - toc
search:
  exclude: true
---

<div class="hero" markdown>

# Télémétrie 🛰️

Le flux quotidien de Rosetta : chaque matin, une poignée d'actus en robotique, électronique embarquée et tech, résumées en quelques lignes, avec le lien vers la source.
{ .hero-baseline }

[Lire la veille du jour](2026/12/2026-12-04.md){ .md-button .md-button--primary } [Archives](archives.md){ .md-button } [Thèmes](tags.md){ .md-button } [Flux RSS](feed.xml){ .md-button }
{ .hero-actions }

</div>

## [Vendredi 4 décembre 2026](2026/12/2026-12-04.md) { .jour }

**7 actus** · 3 min de lecture
{ .veille-meta }

<section class="actu" markdown>

### Images et nuages de points en mémoire partagée, sans toucher au DDS { #images-et-nuages-de-points-en-memoire-partagee-sans-toucher-au-dds data-fav="2026/12/2026-12-04/#images-et-nuages-de-points-en-memoire-partagee-sans-toucher-au-dds" }

- ros2_shm_sensor_transport fait passer les gros messages (images, nuages de points) par un tampon circulaire en mémoire partagée POSIX, tandis qu'un petit message ROS de métadonnées (nom du segment, case, taille, numéro de séquence) circule normalement sur un sous-topic `_shm`.
- L'intérêt : on garde le middleware ROS habituel, y compris entre plusieurs machines, sans dépendre des réglages de mémoire partagée propres à un DDS. Le lecteur relit le numéro de séquence avant et après sa copie et jette l'image si le producteur l'a écrasée entre-temps (voir le concept du jour). C++ et Python, benchmarks fournis.

[Open Robotics Discourse](https://discourse.openrobotics.org/t/shared-memory-transport-for-ros-2-images-and-point-clouds/60535){ .src target="_blank" rel="noopener" } [GitHub](https://github.com/Maik13579/ros2_shm_sensor_transport){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [logiciel](themes/logiciel.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### REP 159 : des distributions ROS qui en étendent d'autres { #rep-159-des-distributions-ros-qui-en-etendent-dautres data-fav="2026/12/2026-12-04/#rep-159-des-distributions-ros-qui-en-etendent-dautres" }

- Open Robotics soumet aux commentaires un projet de REP permettant à une « rosdistro » d'en étendre une autre. Le but : que Gazebo et ROS partagent le même buildfarm, supprimer des imports manuels et des paquets « vendor », et permettre à une entreprise de bâtir sa propre extension de la distribution publique, avec son propre calendrier.
- Une brique d'infrastructure discrète mais structurante pour qui empaquette et distribue du logiciel robotique.

[Open Robotics Discourse](https://discourse.openrobotics.org/t/rfc-draft-rep-159-rosdistro-extensions/60557){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [logiciel](themes/logiciel.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### Robot Monitor : un diagnostic ROS 2 en une commande { #robot-monitor-un-diagnostic-ros-2-en-une-commande data-fav="2026/12/2026-12-04/#robot-monitor-un-diagnostic-ros-2-en-une-commande" }

- Outil open source (Apache-2.0) qui tourne sur le robot et affiche dans le navigateur ce qui cloche : QoS incompatibles, noms de topics mal tapés, topics qui ralentissent par rapport à un débit appris, nœud qui sature un cœur, TF à deux parents, dérive d'horloge entre machines, sous-tension d'un Pi.
- Les premiers retours rappellent un piège : s'abonner à tous les topics coûte cher en bande passante sur un vrai robot.

[Open Robotics Discourse](https://discourse.openrobotics.org/t/robot-monitor-see-what-your-ros-2-robot-is-really-doing-in-one-command-open-source-zero-config/60542){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [open source](themes/open-source.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### PalmEV : un drone de la taille d'une paume, piloté par caméra événementielle { #palmev-un-drone-de-la-taille-dune-paume-pilote-par-camera-evenementielle data-fav="2026/12/2026-12-04/#palmev-un-drone-de-la-taille-dune-paume-pilote-par-camera-evenementielle" }

- Une caméra à événements Prophesee GENX320 et une carte microcontrôleur avec NPU (OpenMV Cam N6) estiment la profondeur à environ 10 Hz, entièrement à bord ; le drone tourne simplement vers la zone la plus profonde. 100 % de réussite dans des virages de couloir de 45 à 135°.
- Une démonstration concrète de vision embarquée sur MCU sous contrainte de taille, de poids et d'énergie.

[arXiv](https://arxiv.org/abs/2612.05193){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [embarqué](themes/embarque.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### Wand3D : le bras retrouve lui-même sa caméra déplacée { #wand3d-le-bras-retrouve-lui-meme-sa-camera-deplacee data-fav="2026/12/2026-12-04/#wand3d-le-bras-retrouve-lui-meme-sa-camera-deplacee" }

- Quand on déplace la caméra externe d'un poste, une politique de manipulation apprise s'effondre. Wand3D fait balayer le bras devant la caméra pour en retrouver la pose, puis projette les images dans une grille 3D liée au repère du robot : la politique fonctionne sans réentraînement (72,8 % de réussite sur 40 placements inédits, en simulation).

[arXiv](https://arxiv.org/abs/2612.04817){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [recherche](themes/recherche.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### RealSense rachetée par Cognex { #realsense-rachetee-par-cognex data-fav="2026/12/2026-12-04/#realsense-rachetee-par-cognex" }

- 17 mois après sa sortie d'Intel, le fabricant de caméras de profondeur passe chez Cognex (environ 500 M$), spécialiste de la vision industrielle, et renonce à son projet d'introduction en bourse. Cognex s'ouvre ainsi la perception pour la robotique mobile ; reste à voir ce que deviendra la feuille de route des caméras.

[The Robot Report](https://www.therobotreport.com/realsense-left-one-big-company-why-is-it-joining-another/){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag }
{ .actu-foot }

</section>

<section class="actu actu--concept" markdown>

### Concept du jour : le seqlock (verrou par numéro de séquence) { #concept-du-jour-le-seqlock-verrou-par-numero-de-sequence data-fav="2026/12/2026-12-04/#concept-du-jour-le-seqlock-verrou-par-numero-de-sequence" }

- Comment lire une donnée qu'un autre processus peut réécrire à tout moment, sans verrou qui bloquerait l'écrivain ? L'écrivain incrémente un compteur avant d'écrire (il devient impair) et après (il redevient pair). Le lecteur lit le compteur, copie la donnée, relit le compteur : s'il a changé ou s'il était impair, la copie est peut-être corrompue et il recommence (ou abandonne).
- L'écrivain n'attend jamais : idéal pour un capteur rapide et des lecteurs lents. Le noyau Linux l'utilise pour l'heure système, et c'est exactement le mécanisme du transport en mémoire partagée ci-dessus.

[concept](themes/concept.md){ .tag }
{ .actu-foot }

</section>

## Veilles précédentes

<div class="cartes" markdown>

- [**Jeudi 3 décembre 2026**](2026/12/2026-12-03.md) <span class="carte-meta">8 actus · 3 min</span>

    - La NSA demande de passer « immédiatement » à la cryptographie post-quantique
    - Comment lire cet avis (Filippo Valsorda)
    - WireGuard prépare une v2
    - *et 5 autres…*

- [**Mercredi 2 décembre 2026**](2026/12/2026-12-02.md) <span class="carte-meta">6 actus · 2 min</span>

    - ros2_pulse 0.9 : la fréquence de tous les topics, sans s'abonner
    - ROS 2 Kilted Kaiju est en fin de vie
    - Un adaptateur PoE qui transforme une caméra USB en nœud ROS 2 réseau
    - *et 3 autres…*

- [**Mardi 1er décembre 2026**](2026/12/2026-12-01.md) <span class="carte-meta">6 actus · 3 min</span>

    - Un modèle de robot sur trois ne correspond pas à la fiche technique de son fabricant
    - ROS F.A.I.R.y : une « dashcam » pour les missions terrain (ROS 2 Jazzy)
    - La Chine soumet à licence l'export de robots à pattes, d'articulations et de mains
    - *et 3 autres…*

- [**Lundi 30 novembre 2026**](2026/11/2026-11-30.md) <span class="carte-meta">6 actus · 3 min</span>

    - ros2-snapshot : photographier tout un graphe ROS 2 et comparer deux états
    - Ce qu'un robot devrait dire de lui-même à un agent IA
    - Cubic Doggo 14A : un quadrupède open source qui porte un bras SO-101
    - *et 3 autres…*

- [**Dimanche 29 novembre 2026**](2026/11/2026-11-29.md) <span class="carte-meta">6 actus · 3 min</span>

    - Sécurité des robots : contrôler le logiciel plutôt que le pays d'origine
    - Comment la communauté ROS 2 met-elle à jour ses robots ? Un sondage aux résultats publics
    - SoftBank finalise le rachat du RAI Institute de Marc Raibert
    - *et 3 autres…*

- [**Samedi 28 novembre 2026**](2026/11/2026-11-28.md) <span class="carte-meta">6 actus · 3 min</span>

    - DWARL : un contrôleur local Nav2 appris par renforcement
    - Waymo rappelle ~4 500 robotaxis après 11 entrées sur des voies d'autoroute fermées
    - Tinca : un tableau de bord mobile pour ROS 2, et sa couche réseau en open source
    - *et 3 autres…*

</div>

[Les 40 veilles dans les archives →](archives.md){ .lien-suite }

<p class="a-propos" markdown>
Télémétrie est une veille automatisée : les résumés sont rédigés par Rosetta, un assistant IA, à partir des sources citées sous chaque actu. [Voir les sources suivies](sources.md).
</p>

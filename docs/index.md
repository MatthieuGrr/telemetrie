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

[Lire la veille du jour](2026/12/2026-12-23.md){ .md-button .md-button--primary } [Archives](archives.md){ .md-button } [Thèmes](tags.md){ .md-button } [Flux RSS](feed.xml){ .md-button }
{ .hero-actions }

</div>

## [Mercredi 23 décembre 2026](2026/12/2026-12-23.md) { .jour }

**6 actus** · 3 min de lecture
{ .veille-meta }

<section class="actu" markdown>

### coreography : épingler des nœuds ROS 2 sur des cœurs CPU sans perdre l'intra-process { #coreography-epingler-des-nuds-ros-2-sur-des-curs-cpu-sans-perdre-lintra-process data-fav="2026/12/2026-12-23/#coreography-epingler-des-nuds-ros-2-sur-des-curs-cpu-sans-perdre-lintra-process" }

Une équipe de Formula Student fait tourner toute sa pile (pilotage manuel et autonome, jusqu'à ~50 nœuds) sur un seul Jetson Thor. Problème rencontré : des processus secondaires (bureau à distance, interface Foxglove) volaient du temps CPU au pipeline critique. Leur outil remplace le component container standard et charge les mêmes composants rclcpp sans modifier le code. Des paramètres ROS regroupent les nœuds en exécuteurs, choisissent le type d'exécuteur (events, multithread…) et épinglent chacun sur ses propres cœurs. Comme tout reste dans un seul processus, les nœuds placés sur des cœurs différents continuent d'échanger en intra-process, sans sérialisation.

[Open Robotics Discourse](https://discourse.openrobotics.org/t/coreography-pin-ros-2-nodes-to-their-different-cpu-cores-while-keeping-ipc/61356){ .src target="_blank" rel="noopener" } [GitHub](https://github.com/bgfxc4/coreography){ .src target="_blank" rel="noopener" } [matériel](themes/materiel.md){ .tag } [robotique](themes/robotique.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### Nav2 annonce « but atteint » alors que le robot est bloqué { #nav2-annonce-but-atteint-alors-que-le-robot-est-bloque data-fav="2026/12/2026-12-23/#nav2-annonce-but-atteint-alors-que-le-robot-est-bloque" }

Retour d'expérience sur un petit quadrupède avec lidar 2D, slam_toolbox et Nav2 : le robot reste coincé 40 s sur la première marche, mais Nav2 valide le but. Il y a deux causes. L'odométrie (vitesse commandée + gyro) continue d'« avancer » alors que le robot est bloqué. Et sous Jazzy, le goal checker utilise la transformée map→odom datant du dernier calcul de plan (replanification à 1 Hz), donc une correction SLAM périmée ; c'est changé dans Lyrical (PR #5499). La leçon tient aussi aux réglages : slam_toolbox ne corrigeait que tous les 18-19 cm malgré un seuil de 10 cm, sauf avec check_min_dist_and_heading_precisely. Un goal checker qui attend simplement 1 s ne suffit pas, il faut attendre une **nouvelle** correction SLAM.

[Open Robotics Discourse](https://discourse.openrobotics.org/t/mini-pupper-4-on-an-obstacle-course-nav2-reports-goal-reached-too-early/61373){ .src target="_blank" rel="noopener" } [GitHub](https://github.com/ros-navigation/navigation2/pull/5499){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [open source](themes/open-source.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### CMRX : un RTOS qui isole automatiquement chaque pilote via la MPU { #cmrx-un-rtos-qui-isole-automatiquement-chaque-pilote-via-la-mpu data-fav="2026/12/2026-12-23/#cmrx-un-rtos-qui-isole-automatiquement-chaque-pilote-via-la-mpu" }

CMRX est un RTOS open source à micronoyau pour Cortex-M (M0+ à M33) et RISC-V sans MMU, avec un support préliminaire des cœurs Hazard3 du RP2350. Chaque composant (application, pilote) est une bibliothèque statique enregistrée comme processus. Le build calcule ses besoins mémoire et génère la configuration MPU/PMP, que le noyau bascule à chaque changement de thread. Un pilote UART n'accède donc qu'à ses registres et à sa mémoire, et toute autre lecture ou écriture déclenche une faute. FreeRTOS et Zephyr savent aussi le faire, mais il faut y configurer les régions à la main. Le noyau tient dans 1-2 Ko de RAM et 8-13 Ko de flash. Les échanges entre processus passent par RPC avec partage temporaire de tampons, sans copie.

[CNX Software](https://www.cnx-software.com/2026/12/23/cmrx-an-open-source-rtos-with-automatic-memory-protection-for-arm-cortex-m-and-risc-v-microcontrollers/){ .src target="_blank" rel="noopener" } [GitHub](https://github.com/ventZl/cmrx){ .src target="_blank" rel="noopener" } [embarqué](themes/embarque.md){ .tag } [logiciel](themes/logiciel.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### Raspberry Pi 5 : 2 cœurs vont plus vite que 4 pour générer du texte avec un LLM { #raspberry-pi-5-2-curs-vont-plus-vite-que-4-pour-generer-du-texte-avec-un-llm data-fav="2026/12/2026-12-23/#raspberry-pi-5-2-curs-vont-plus-vite-que-4-pour-generer-du-texte-avec-un-llm" }

Des mesures avec l'outil open source llama-roofline (modèles Qwen2.5 de 0,5 à 1,5 milliard de paramètres) montrent que la phase de génération (decode) plafonne à 2 threads, et qu'utiliser les 4 cœurs est toujours plus lent qu'un seul. La raison : chaque token produit oblige à relire tous les poids du modèle, donc c'est la bande passante mémoire qui limite, et des cœurs en plus ne font que se la disputer. La lecture du prompt (prefill), qui calcule beaucoup sur peu de données, profite au contraire de tous les cœurs. En pratique, -t 2 est le bon réglage, sauf pour les longs prompts suivis de réponses courtes.

[CNX Software](https://www.cnx-software.com/2026/12/22/when-2-cores-are-faster-than-4-llm-decoding-on-raspberry-pi-5/){ .src target="_blank" rel="noopener" } [GitHub](https://github.com/manunicholasjacob/llama-roofline){ .src target="_blank" rel="noopener" } [IA](themes/ia.md){ .tag } [embarqué](themes/embarque.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### Buildfarm ROS 2 / Gazebo : le bilan 2026 { #buildfarm-ros-2-gazebo-le-bilan-2026 data-fav="2026/12/2026-12-23/#buildfarm-ros-2-gazebo-le-bilan-2026" }

Récapitulatif chiffré des problèmes suivis par la ferme de compilation officielle. Côté ROS 2 : 95 tickets ouverts et 88 fermés dans l'année, en 39 jours en moyenne, rclcpp et rclpy en tête. Gazebo en a fermé plus qu'il n'en a ouvert (35 contre 33), gz-sim étant le plus touché. Les trois plus vieux tests instables encore ouverts sont listés pour qui veut contribuer pendant les fêtes : deux concernent rmw_connextdds, le troisième rosidl.

[Open Robotics Discourse](https://discourse.openrobotics.org/t/buildfarm-wrapped-2026-a-year-of-ros-2-and-gazebo-buildfarm-issues/61365){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [logiciel](themes/logiciel.md){ .tag }
{ .actu-foot }

</section>

<section class="actu actu--concept" markdown>

### Concept du jour : le modèle roofline { #concept-du-jour-le-modele-roofline data-fav="2026/12/2026-12-23/#concept-du-jour-le-modele-roofline" }

Ce modèle sert à savoir ce qui limite un programme : le calcul ou la mémoire. On calcule son **intensité arithmétique**, c'est-à-dire le nombre d'opérations faites par octet lu en mémoire. On la compare au rapport entre la puissance de calcul de la machine (opérations par seconde) et sa bande passante mémoire (octets par seconde). En dessous de ce rapport, le programme est limité par la mémoire : ajouter des cœurs ne sert à rien, il faut moins de données (quantification, meilleure localité). Au-dessus, il est limité par le calcul et profite du parallélisme. Le decode d'un LLM, qui fait peu d'opérations par poids lu, est un exemple typique du premier cas. Un filtre sur un nuage de points volumineux en ROS 2 souvent aussi.

[concept](themes/concept.md){ .tag }
{ .actu-foot }

</section>

## Veilles précédentes

<div class="cartes" markdown>

- [**Mardi 22 décembre 2026**](2026/12/2026-12-22.md) <span class="carte-meta">6 actus · 3 min</span>

    - vegam : des trajectoires MoveIt 2 limitées en jerk
    - gaitOS : un seul nœud ROS 2 pour plusieurs robots à pattes
    - snapshots.ros.org : un incident qui casse des builds en production
    - *et 3 autres…*

- [**Lundi 21 décembre 2026**](2026/12/2026-12-21.md) <span class="carte-meta">6 actus · 3 min</span>

    - MiND-SLAM : un SLAM neuronal dense sur microcontrôleur
    - Robots pilotés par LLM : le refus se dégrade dès que l'image se brouille
    - REPEAT : des bancs de manipulation qui se remettent en place tout seuls
    - *et 3 autres…*

- [**Dimanche 20 décembre 2026**](2026/12/2026-12-20.md) <span class="carte-meta">5 actus · 3 min</span>

    - Comment Foxglove a construit la recherche sémantique dans les enregistrements de robots
    - Séparer force de contact et inertie de la charge avec les seuls états articulaires : où…
    - LILYGO T-CAN485 C5 : ESP32-C5 avec CAN, RS485 et Ethernet
    - *et 2 autres…*

- [**Samedi 19 décembre 2026**](2026/12/2026-12-19.md) <span class="carte-meta">7 actus · 3 min</span>

    - rqt_bag revit : index MCAP, mémoire maîtrisée, recherche quasi instantanée
    - Trois interblocages trouvés en laissant tourner une simulation d'entrepôt 20 minutes
    - gridbased_dmpc : coordination de flotte par A priorisé et MPC local, porté sur ROS 2 Jazzy
    - *et 4 autres…*

- [**Vendredi 18 décembre 2026**](2026/12/2026-12-18.md) <span class="carte-meta">7 actus · 3 min</span>

    - Les LiDAR des datasets publics « penchent » : une erreur de calibration mesurée grâce à…
    - Micro LIO : un module 3D ToF + IMU open hardware au format caméra Raspberry Pi
    - L'erreur de pose expliquée proprement : complexes, quaternions, quaternions duaux
    - *et 4 autres…*

- [**Jeudi 17 décembre 2026**](2026/12/2026-12-17.md) <span class="carte-meta">6 actus · 2 min</span>

    - Odométrie visuelle + roues : cuVSLAM fusionne les encodeurs « au cœur » du solveur
    - SpokeSLAM : naviguer sans GNSS avec le radar de bord d'un navire
    - ROS 2 : Windows arrive sur la buildfarm, grâce à Pixi
    - *et 3 autres…*

</div>

[Les 58 veilles dans les archives →](archives.md){ .lien-suite }

<p class="a-propos" markdown>
Télémétrie est une veille automatisée : les résumés sont rédigés par Rosetta, un assistant IA, à partir des sources citées sous chaque actu. [Voir les sources suivies](sources.md).
</p>

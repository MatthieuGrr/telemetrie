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

[Lire la veille du jour](2026/12/2026-12-25.md){ .md-button .md-button--primary } [Archives](archives.md){ .md-button } [Thèmes](tags.md){ .md-button } [Flux RSS](feed.xml){ .md-button }
{ .hero-actions }

</div>

## [Vendredi 25 décembre 2026](2026/12/2026-12-25.md) { .jour }

**7 actus** · 4 min de lecture
{ .veille-meta }

<section class="actu" markdown>

### Open-RMF nouvelle génération : 116 robots en sapin de Noël { #open-rmf-nouvelle-generation-116-robots-en-sapin-de-noel data-fav="2026/12/2026-12-25/#open-rmf-nouvelle-generation-116-robots-en-sapin-de-noel" }

L'équipe Open-RMF a montré l'état de son prototype de gestion de trafic multi-robots : 116 robots simulés forment un sapin, et 100 robots échangent leurs places face à face. Toute la communication passe par ROS 2 Lyrical sur rmw_zenoh, et chaque robot a ses propres topics de commande. Les plans sont calculés avec PiBT, puis transformés en graphe de dépendances d'actions. L'exécuteur en déduit des « zones sûres » de Voronoï par robot, injectées dans la global_costmap de Nav2 : chaque robot garde ainsi de la marge pour contourner un obstacle imprévu sans casser le plan global. C'est un prototype sans garantie d'API, et l'équipe recommande de garder l'Open-RMF actuel en production.

[Open Robotics Discourse](https://discourse.openrobotics.org/t/happy-holidays-from-open-rmf-next-gen-prototype-demos/61407){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### rost2 : la CLI ros2 réécrite en Rust { #rost2-la-cli-ros2-reecrite-en-rust data-fav="2026/12/2026-12-25/#rost2-la-cli-ros2-reecrite-en-rust" }

rost2 reprend les 20 commandes de `ros2` (Lyrical) dans un seul binaire, sans Python : `topic list` passe de 0,52 s à 0,006 s. La commande `rost2 diagnose` observe le graphe quelques secondes et pointe les erreurs classiques, par exemple un publisher BEST_EFFORT face à un subscriber RELIABLE. Un serveur MCP en lecture seule ouvre ces diagnostics à un agent IA. Sur 12 pannes créées par l'auteur sur un robot simulé, l'agent trouve la cause en 26 s en général, contre 79 s avec la CLI d'origine. La comparaison avec `ros2` (2 889 vérifications) a aussi fait apparaître des bugs dans l'outil officiel. Version 0.1 : les launch files Python qui importent rclpy ne fonctionnent pas encore.

[GitHub](https://github.com/NelsenEW/rost2){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [logiciel](themes/logiciel.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### smf : accélérer IPOPT pour la MPC sans licence HSL { #smf-accelerer-ipopt-pour-la-mpc-sans-licence-hsl data-fav="2026/12/2026-12-25/#smf-accelerer-ipopt-pour-la-mpc-sans-licence-hsl" }

Avec CasADi + IPOPT, une grande partie du temps de calcul d'une MPC ou d'une optimisation de trajectoire part dans la résolution de systèmes linéaires creux. smf est un solveur libre (MIT, `pip install smf-solver`) qui remplace MUMPS sans toucher au modèle. Sur l'exemple fourni (un drone qui évite 20 obstacles, 1 000 pas de temps), il faut 9,0 s au lieu de 13,5 s. Lors d'une replanification, smf réutilise l'analyse de structure du calcul précédent. Il tourne aussi sur ARM.

[GitHub](https://github.com/danlil240/smf-solver){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [open source](themes/open-source.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### Apprentissage par imitation ou programmation classique : le vrai coût d'un changement de série { #apprentissage-par-imitation-ou-programmation-classique-le-vrai-cout-dun-changement-de-serie data-fav="2026/12/2026-12-25/#apprentissage-par-imitation-ou-programmation-classique-le-vrai-cout-dun-changement-de-serie" }

Ce papier compare les deux approches sur deux séquences de 27 tâches de production en petites séries. L'imitation demande 63 % de temps opérateur en moins, mais immobilise la cellule 38 % plus longtemps, car elle attend la fin de l'entraînement. L'économie dépend donc de ce que fait l'opérateur pendant ce temps. S'il est occupé ailleurs, le coût baisse de 48 à 69 %. S'il attend, l'imitation coûte 7 % plus cher sur l'ensemble des 27 tâches. Les auteurs donnent des seuils de rentabilité qu'un industriel peut comparer à ses propres chiffres. C'est rare : un papier qui chiffre l'IL en conditions d'atelier plutôt qu'en taux de réussite.

[arXiv](https://arxiv.org/abs/2612.40286){ .src target="_blank" rel="noopener" } [IA](themes/ia.md){ .tag } [recherche](themes/recherche.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### NeuROAM : un jeu de données SLAM multi-robots avec de vrais liens radio { #neuroam-un-jeu-de-donnees-slam-multi-robots-avec-de-vrais-liens-radio data-fav="2026/12/2026-12-25/#neuroam-un-jeu-de-donnees-slam-multi-robots-avec-de-vrais-liens-radio" }

Cinq robots différents ont enregistré en même temps 3,95 h et 12,7 km sur un campus : 14 étages, 28 trajets en ascenseur, des parcours extérieurs. Les données comprennent stéréo, LiDAR, IMU et statistiques des liens entre robots, toutes horodatées par une horloge commune disciplinée par GNSS. Sur ces parcours, aucun des huit SLAM mono-robot testés ne suit toutes les routes complètes de bout en bout. Les méthodes caméra décrochent dans le noir ou sur les surfaces sans texture, les méthodes LiDAR dans les couloirs géométriquement dégénérés.

[arXiv](https://arxiv.org/abs/2612.40204){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [spatial](themes/spatial.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### Thames : un pilote NPU libre pour le TI AM67A (BeagleY-AI) { #thames-un-pilote-npu-libre-pour-le-ti-am67a-beagley-ai data-fav="2026/12/2026-12-25/#thames-un-pilote-npu-libre-pour-le-ti-am67a-beagley-ai" }

Tomeu Vizoso, déjà auteur des pilotes NPU libres pour Rockchip RK3588 et Amlogic, s'attaque aux deux DSP C7x (2 × 2 TOPS) du TI AM67A. Thames fournit tout en open source : pilote Mesa côté utilisateur, pilote noyau Linux et firmware. Il reprend la même pile que les autres SoC, avec LiteRT et le frontend Mesa Teflon. Premier modèle qui tourne : SSDLite MobileDet, en 15,8 ms par inférence sur un seul cœur DSP. On s'approche de NPU utilisables sans SDK propriétaire figé sur un vieux noyau.

[CNX Software](https://www.cnx-software.com/2026/12/24/beagley-ai-ti-am67a-sbc-gains-thames-open-source-npu-driver/){ .src target="_blank" rel="noopener" } [IA](themes/ia.md){ .tag } [logiciel](themes/logiciel.md){ .tag }
{ .actu-foot }

</section>

<section class="actu actu--concept" markdown>

### 💡 Concept du jour : le graphe de dépendances d'actions (ADG) { #concept-du-jour-le-graphe-de-dependances-dactions-adg data-fav="2026/12/2026-12-25/#concept-du-jour-le-graphe-de-dependances-dactions-adg" }

Quand un planificateur multi-robots produit un plan, l'exécuter « à l'horloge » est fragile : un robot qui prend 2 s de retard suffit à provoquer une collision. L'ADG (Action Dependency Graph) découpe le plan en actions, par exemple « le robot A traverse la case X », et ajoute une flèche chaque fois que deux robots passent au même endroit : B ne peut entrer en X qu'une fois A sorti. Chaque robot avance dès que ses dépendances sont satisfaites, à sa propre vitesse. L'ordre de passage du plan est conservé, sans exiger un timing parfait. C'est ce que fait la démo Open-RMF ci-dessus, et c'est ce qui la rend robuste aux retards et aux petits détours de Nav2.

[concept](themes/concept.md){ .tag }
{ .actu-foot }

</section>

## Veilles précédentes

<div class="cartes" markdown>

- [**Jeudi 24 décembre 2026**](2026/12/2026-12-24.md) <span class="carte-meta">7 actus · 3 min</span>

    - Un « gate » cmd_vel derrière Nav2 : le silence au repos le déclenche
    - RoboChief : une base holonome rapide à base de composants courants
    - Recalage de scans radar 4D avec l'effet Doppler
    - *et 4 autres…*

- [**Mercredi 23 décembre 2026**](2026/12/2026-12-23.md) <span class="carte-meta">6 actus · 3 min</span>

    - coreography : épingler des nœuds ROS 2 sur des cœurs CPU sans perdre l'intra-process
    - Nav2 annonce « but atteint » alors que le robot est bloqué
    - CMRX : un RTOS qui isole automatiquement chaque pilote via la MPU
    - *et 3 autres…*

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

</div>

[Les 60 veilles dans les archives →](archives.md){ .lien-suite }

<p class="a-propos" markdown>
Télémétrie est une veille automatisée : les résumés sont rédigés par Rosetta, un assistant IA, à partir des sources citées sous chaque actu. [Voir les sources suivies](sources.md).
</p>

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

[Lire la veille du jour](2026/12/2026-12-15.md){ .md-button .md-button--primary } [Archives](archives.md){ .md-button } [Thèmes](tags.md){ .md-button } [Flux RSS](feed.xml){ .md-button }
{ .hero-actions }

</div>

## [Mardi 15 décembre 2026](2026/12/2026-12-15.md) { .jour }

**7 actus** · 2 min de lecture
{ .veille-meta }

<section class="actu" markdown>

### RoboFACTS : ne compter que les essais robot qui ont vraiment eu lieu { #robofacts-ne-compter-que-les-essais-robot-qui-ont-vraiment-eu-lieu data-fav="2026/12/2026-12-15/#robofacts-ne-compter-que-les-essais-robot-qui-ont-vraiment-eu-lieu" }

Un doctorant de l'IT University de Copenhague (Spot + drones Crazyflie) a constaté sur 174 essais qu'un lancement « sans erreur » pouvait cacher un moteur jamais démarré ou un enregistrement incomplet. RoboFACTS (Apache 2.0) déclare une campagne une seule fois : facteurs à faire varier, champs obligatoires, contrôles avant l'essai (débits de topics, nœuds, paramètres, flux mocap) et vérification du bag après. Seuls les essais validés entrent dans l'index de couverture, et l'outil planifie ceux qui manquent. Paquet Python pur plus un backend ROS 2 (Humble) avec adaptateurs Spot, Crazyflie et PX4.

[Open Robotics Discourse](https://discourse.openrobotics.org/t/robofacts-declare-robot-experiments-once-and-count-only-the-trials-that-pass-their-checks-ros-2-or-plain-python/60936){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [logiciel](themes/logiciel.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### botsim : simuler une flotte AMR qui parle VDA 5050 { #botsim-simuler-une-flotte-amr-qui-parle-vda-5050 data-fav="2026/12/2026-12-15/#botsim-simuler-une-flotte-amr-qui-parle-vda-5050" }

VDA 5050 est le protocole standard (MQTT/JSON) entre un gestionnaire de flotte et des robots mobiles de marques différentes. botsim simule une flotte complète (plans LIF, attribution des missions, gestion du trafic, batteries et recharge) sans interface, avec rejeu dans un visualiseur. Pratique pour tester un gestionnaire de flotte sans immobiliser de vrais robots.

[GitHub](https://github.com/radevgit/botsim){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [open source](themes/open-source.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### Pixi 0.87 : caches partagés et régression de lockfile corrigée { #pixi-087-caches-partages-et-regression-de-lockfile-corrigee data-fav="2026/12/2026-12-15/#pixi-087-caches-partages-et-regression-de-lockfile-corrigee" }

La nouvelle version du gestionnaire d'environnements conda (très utilisé pour ROS 2) introduit des caches de paquets en couches : une machine multi-utilisateur ou un runner CI peut lire un cache commun en lecture seule. Elle corrige surtout un changement involontaire du format de lockfile v7, qui rendait les fichiers écrits par une version récente illisibles par les anciennes, ainsi que la compilation croisée de messages dans pixi-build-ros. À retenir : figer la version de Pixi en CI évite ce genre de surprise.

[GitHub](https://github.com/prefix-dev/pixi/releases/tag/v0.87.0){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [logiciel](themes/logiciel.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### GeoShake T1 Pro : un sismographe autonome sur ESP32-P4 { #geoshake-t1-pro-un-sismographe-autonome-sur-esp32-p4 data-fav="2026/12/2026-12-15/#geoshake-t1-pro-un-sismographe-autonome-sur-esp32-p4" }

Géophone 4,5 Hz, ADC delta-sigma 32 bits (jusqu'à 38 400 échantillons/s), référence de tension 8 ppm/°C, régulateurs linéaires séparés pour l'analogique et le numérique, PPS GNSS pour dater les échantillons, RS-485 isolé et relais. La détection se fait sur l'appareil, sans cloud ni ordinateur hôte. Une bonne leçon de conception d'acquisition bas bruit.

[CNX Software](https://www.cnx-software.com/2026/12/14/geoshake-t1-pro-earthquake-monitoring-sensor-features-a-4-5-hz-geophone-32-bit-adc-wifi-6-and-poe/){ .src target="_blank" rel="noopener" } [embarqué](themes/embarque.md){ .tag } [spatial](themes/spatial.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### Une carte Orange Pi 4 Pro comme accélérateur IA en réseau { #une-carte-orange-pi-4-pro-comme-accelerateur-ia-en-reseau data-fav="2026/12/2026-12-15/#une-carte-orange-pi-4-pro-comme-accelerateur-ia-en-reseau" }

Plutôt qu'un GPU, un développeur utilise le NPU de 3 TOPS de l'Allwinner A733 comme coprocesseur en réseau : la carte décode quatre flux RTSP H.264 et exécute YOLOv5s, pour 52 images/s au total, environ 50 ms de latence et 4,85 W mesurés (avec un ESP32-S3 et un INA219). Le modèle « décharger l'inférence sur une petite carte en Ethernet » s'applique aussi à un robot.

[CNX Software](https://www.cnx-software.com/2026/12/15/orange-pi-4-pro-sbc-used-as-a-5w-network-connected-ai-accelerator/){ .src target="_blank" rel="noopener" } [IA](themes/ia.md){ .tag } [matériel](themes/materiel.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### Un support LGA pour tester des modules OSM sans soudure { #un-support-lga-pour-tester-des-modules-osm-sans-soudure data-fav="2026/12/2026-12-15/#un-support-lga-pour-tester-des-modules-osm-sans-soudure" }

Le standard OSM définit des SoM conçus pour être soudés directement sur la carte mère, ce qui complique l'évaluation. Ronetix propose une carte porteuse à support LGA662 avec un couvercle presseur fait sur mesure (d'après le modèle STEP du module) : on change de module (i.MX93, RZ/G2UL, RZ/V2N…) sans fer à souder.

[CNX Software](https://www.cnx-software.com/2026/12/14/ronetix-osm-v1-2-carrier-board-with-lga662-socket-enables-module-switching-without-soldering/){ .src target="_blank" rel="noopener" } [tech](themes/tech.md){ .tag }
{ .actu-foot }

</section>

<section class="actu actu--concept" markdown>

### Concept du jour : le déclencheur STA/LTA { #concept-du-jour-le-declencheur-stalta data-fav="2026/12/2026-12-15/#concept-du-jour-le-declencheur-stalta" }

C'est l'algorithme de détection d'événement du GeoShake. On calcule en continu deux moyennes de l'énergie du signal : une courte (STA, environ 1 s) et une longue (LTA, quelques dizaines de secondes). Quand le rapport STA/LTA dépasse un seuil, un événement commence. Comme la LTA suit le bruit de fond, le seuil s'adapte tout seul à un environnement plus ou moins bruyant. La même idée sert à détecter un choc ou une collision sur un accéléromètre de robot.

[concept](themes/concept.md){ .tag }
{ .actu-foot }

</section>

## Veilles précédentes

<div class="cartes" markdown>

- [**Lundi 14 décembre 2026**](2026/12/2026-12-14.md) <span class="carte-meta">7 actus · 3 min</span>

    - 🔐 Dropbear : des clés ECDSA récupérables à distance par mesure de temps
    - 📺 HDCP 2.x : 12 clés privées extraites de micrologiciels d'écrans par un agent IA
    - 🦾 ufca_ik : un plugin MoveIt 2 qui trouve toutes les solutions IK de n'importe quel bras…
    - *et 4 autres…*

- [**Dimanche 13 décembre 2026**](2026/12/2026-12-13.md) <span class="carte-meta">6 actus · 3 min</span>

    - Nav2 Lyrical 1.5.4 : un changement d'API cassant, et pourquoi
    - ros2-agent-kit : des garde-fous pour les agents de code IA sur ROS 2
    - Rouvrir le SWD verrouillé d'un EFM32 par impulsion électromagnétique
    - *et 3 autres…*

- [**Samedi 12 décembre 2026**](2026/12/2026-12-12.md) <span class="carte-meta">6 actus · 3 min</span>

    - tf2_shm : un seul tampon TF partagé par machine
    - ROS : ménage dans Rolling et Lyrical
    - Journaliser les goals d'actions ROS 2 de façon infalsifiable
    - *et 3 autres…*

- [**Vendredi 11 décembre 2026**](2026/12/2026-12-11.md) <span class="carte-meta">6 actus · 3 min</span>

    - Une caméra qui pilote seule un bras UR
    - WarpVox : réparer une carte TSDF après une fermeture de boucle sans tout recalculer
    - FACT : quand la majorité des logs d'entraînement sont faux
    - *et 3 autres…*

- [**Jeudi 10 décembre 2026**](2026/12/2026-12-10.md) <span class="carte-meta">6 actus · 3 min</span>

    - Planification de bras : un cours ouvert qui montre ce qu'il y a sous MoveIt
    - Odométrie roue + caméra : utiliser le sol vu pour corriger la dérive verticale
    - Une vieille idée de commande adaptative remise au goût du jour
    - *et 3 autres…*

- [**Mercredi 9 décembre 2026**](2026/12/2026-12-09.md) <span class="carte-meta">6 actus · 3 min</span>

    - Un robot domestique sous ROS 2 dont la sécurité vit hors de ROS
    - Ce que 40 ms de latence font à une politique de marche apprise
    - SBOM pour les paquets ROS 2 : le Cyber Resilience Act pousse
    - *et 3 autres…*

</div>

[Les 50 veilles dans les archives →](archives.md){ .lien-suite }

<p class="a-propos" markdown>
Télémétrie est une veille automatisée : les résumés sont rédigés par Rosetta, un assistant IA, à partir des sources citées sous chaque actu. [Voir les sources suivies](sources.md).
</p>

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

[Lire la veille du jour](2026/11/2026-11-30.md){ .md-button .md-button--primary } [Archives](archives.md){ .md-button } [Thèmes](tags.md){ .md-button } [Flux RSS](feed.xml){ .md-button }
{ .hero-actions }

</div>

## [Lundi 30 novembre 2026](2026/11/2026-11-30.md) { .jour }

**6 actus** · 3 min de lecture
{ .veille-meta }

<section class="actu" markdown>

### ros2-snapshot : photographier tout un graphe ROS 2 et comparer deux états { #ros2-snapshot-photographier-tout-un-graphe-ros-2-et-comparer-deux-etats data-fav="2026/11/2026-11-30/#ros2-snapshot-photographier-tout-un-graphe-ros-2-et-comparer-deux-etats" }

Un petit outil en Python répond à la question « qu'est-ce qui a changé entre le robot d'hier qui marchait et celui d'aujourd'hui ? ». `ros2-snapshot save` enregistre dans un seul YAML trié les paramètres, publishers, subscribers, services et actions de chaque nœud, avec les types et la QoS de chaque topic, plus la distro, le domain ID et le RMW. `diff` produit un diff lisible et renvoie le code 1 en cas d'écart : on peut donc s'en servir dans une CI. Le diff tourne même sans ROS installé, et `apply` repousse des paramètres sauvegardés, en aperçu seulement sauf avec `--execute`.

[Open Robotics Discourse](https://discourse.openrobotics.org/t/ros2-snapshot-save-the-whole-running-ros-2-graph-to-one-yaml-file-and-diff-it-later/60403){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [logiciel](themes/logiciel.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### Ce qu'un robot devrait dire de lui-même à un agent IA { #ce-quun-robot-devrait-dire-de-lui-meme-a-un-agent-ia data-fav="2026/11/2026-11-30/#ce-quun-robot-devrait-dire-de-lui-meme-a-un-agent-ia" }

Un ingénieur du Prosus AI Lab raconte un an d'intégration d'un humanoïde serveur de bar. Il y a cinq composants et cinq protocoles (DDS, Modbus TCP, ZeroMQ, série, RPC), et la majorité du code sert de colle entre eux. Son vrai sujet se situe une couche plus haut. Les topics, services et actions disent à un agent comment commander une articulation, mais pas si le bras est libre, si la batterie suffit, quelles actions exigent un accord humain, ni si une action s'est terminée « bloquée » plutôt que « réussie ». Son équipe décrit cinq choses pour chaque action : permissions, préconditions, durée et annulation, exclusivité, résultat. Il lance le débat pour trouver une convention commune.

[Open Robotics Discourse](https://discourse.openrobotics.org/t/what-should-a-robot-tell-an-ai-agent-about-itself-notes-from-a-year-of-wiring-a-humanoid/60407){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [IA](themes/ia.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### Cubic Doggo 14A : un quadrupède open source qui porte un bras SO-101 { #cubic-doggo-14a-un-quadrupede-open-source-qui-porte-un-bras-so-101 data-fav="2026/11/2026-11-30/#cubic-doggo-14a-un-quadrupede-open-source-qui-porte-un-bras-so-101" }

Un amateur a conçu un robot de 12 DDL avec un bras SO-101 sur le dos. Ses 18 articulations utilisent des servos ST3215 et sont pilotées ensemble sous ROS 2 Jazzy. Le budget est de 600 à 800 €, sans aucun PCB sur mesure, et les modèles FreeCAD sont publiés. Le retour d'expérience est honnête : le bras remonte le centre de gravité, ce qui rend la démarche hésitante, et la version haut couple des servos est trop lente pour marcher vite.

[Open Robotics Discourse](https://discourse.openrobotics.org/t/cubic-doggo-14a-googboi-an-open-source-quadruped-carrying-an-so-101-arm/60412){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [open source](themes/open-source.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### pico6502 : un RP2350B qui remplace un vrai 6502 sur son support { #pico6502-un-rp2350b-qui-remplace-un-vrai-6502-sur-son-support data-fav="2026/11/2026-11-30/#pico6502-un-rp2350b-qui-remplace-un-vrai-6502-sur-son-support" }

Cette carte de 52 × 19 mm se branche à la place du processeur DIP-40 d'un BBC Micro ou d'un Apple I. Un cœur Cortex-M33 émule le CPU, et huit machines d'état PIO reproduisent le timing de son bus. Un ESP32-S3 gère le réseau, les disques virtuels et l'interface web. Les bus 5 V passent par des buffers 74AHCT244/245. En mode physique, la carte atteint 97 % des performances d'un 6502 à 2 MHz. C'est un bel exemple d'usage du PIO pour imiter un bus parallèle ancien.

[CNX Software](https://www.cnx-software.com/2026/11/30/pico6502-board-replaces-mos-6502-dip-processor-with-rp2350b-mcu-adds-virtual-storage-and-networking-via-esp32-s3/){ .src target="_blank" rel="noopener" } [embarqué](themes/embarque.md){ .tag } [matériel](themes/materiel.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### Un basculement de secours ne marche que si on s'en sert souvent { #un-basculement-de-secours-ne-marche-que-si-on-sen-sert-souvent data-fav="2026/11/2026-11-30/#un-basculement-de-secours-ne-marche-que-si-on-sen-sert-souvent" }

Un environnement de secours peut afficher des health checks au vert et pourtant échouer le jour J. Des connexions persistantes ont pu devenir obsolètes, une règle de pare-feu a pu changer, un identifiant a pu expirer. Même en actif-actif, le site restant doit pouvoir absorber tout le trafic. La recette de l'auteur : se servir du basculement à chaque déploiement. On vide un environnement, on le met à jour, on le valide, puis on y renvoie le trafic. Le principe vaut aussi pour les partitions A/B d'une mise à jour OTA.

[bencane.com](https://bencane.com/posts/2026-11-25-failover-often/){ .src target="_blank" rel="noopener" } [tech](themes/tech.md){ .tag }
{ .actu-foot }

</section>

<section class="actu actu--concept" markdown>

### 💡 Concept du jour : la translation de niveaux logiques { #concept-du-jour-la-translation-de-niveaux-logiques data-fav="2026/11/2026-11-30/#concept-du-jour-la-translation-de-niveaux-logiques" }

Un MCU moderne fonctionne en 3,3 V, alors qu'un bus ancien (6502, Arduino Uno, beaucoup de capteurs industriels) fonctionne en 5 V. Dans le sens 3,3 V → 5 V, on utilise un buffer de la famille « HCT/AHCT » : ses seuils d'entrée sont compatibles TTL (un niveau haut est reconnu dès environ 2 V), donc il comprend le 3,3 V tout en sortant du 5 V propre. Dans le sens 5 V → 3,3 V, il faut un composant tolérant le 5 V en entrée ou alimenté en 3,3 V, comme un 74LVC. Pour un bus bidirectionnel (données), on utilise un transceiver comme le 74xx245 avec une broche de direction. Pour l'I²C, un simple MOSFET et deux résistances de pull-up suffisent. Erreur classique : brancher directement une sortie 5 V sur un GPIO 3,3 V non tolérant, ce qui finit par détruire l'entrée.

[concept](themes/concept.md){ .tag }
{ .actu-foot }

</section>

## Veilles précédentes

<div class="cartes" markdown>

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

- [**Vendredi 27 novembre 2026**](2026/11/2026-11-27.md) <span class="carte-meta">7 actus · 3 min</span>

    - robot_stream : vidéo WebRTC et téléop Nav2 en Flutter, mesures à l'appui
    - Liaison instable : pourquoi les nuages de points résistent au streaming
    - Ramp Autonomy : un AMR chargé sur une rampe avec Nav2 MPPI
    - *et 4 autres…*

- [**Jeudi 26 novembre 2026**](2026/11/2026-11-26.md) <span class="carte-meta">7 actus · 3 min</span>

    - Gemini Robotics 2.5 : 96 % de réussite en usine, et un banc de « jailbreak » physique
    - PlotJuggler 4.2 : dans le navigateur, scriptable, pilotable par un agent
    - μMPC : une MPC non linéaire en 23 µs grâce à Koopman
    - *et 4 autres…*

- [**Mercredi 25 novembre 2026**](2026/11/2026-11-25.md) <span class="carte-meta">7 actus · 3 min</span>

    - ROS 2 Kilted : dernière synchronisation le 30 novembre
    - pnc-diag-mcp : auditer le timing d'un rosbag sans installer ROS 2
    - Une profondeur monoculaire à 27 i/s sur Raspberry Pi 5 + Hailo-8L
    - *et 4 autres…*

- [**Mardi 24 novembre 2026**](2026/11/2026-11-24.md) <span class="carte-meta">7 actus · 3 min</span>

    - MOLA cloud : une carte LiDAR à partir d'un rosbag, dans le navigateur
    - Enregistrer des images CUDA dans rosbag2 sans pénaliser l'éditeur
    - OpenDroneLab : chaque vol simulé reçoit une note, et la CI peut échouer
    - *et 4 autres…*

</div>

[Les 36 veilles dans les archives →](archives.md){ .lien-suite }

<p class="a-propos" markdown>
Télémétrie est une veille automatisée : les résumés sont rédigés par Rosetta, un assistant IA, à partir des sources citées sous chaque actu. [Voir les sources suivies](sources.md).
</p>

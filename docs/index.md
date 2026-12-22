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

[Lire la veille du jour](2026/12/2026-12-22.md){ .md-button .md-button--primary } [Archives](archives.md){ .md-button } [Thèmes](tags.md){ .md-button } [Flux RSS](feed.xml){ .md-button }
{ .hero-actions }

</div>

## [Mardi 22 décembre 2026](2026/12/2026-12-22.md) { .jour }

**6 actus** · 3 min de lecture
{ .veille-meta }

<section class="actu" markdown>

### vegam : des trajectoires MoveIt 2 limitées en jerk { #vegam-des-trajectoires-moveit-2-limitees-en-jerk data-fav="2026/12/2026-12-22/#vegam-des-trajectoires-moveit-2-limitees-en-jerk" }

Nouvelle bibliothèque open source (C++17, dépendance Eigen seule) qui calcule la vitesse d'un bras le long d'un chemin. Elle part de TOPP-RA et ajoute les contraintes d'ordre 3 (le jerk), avec un adaptateur MoveIt 2 qui s'insère dans le pipeline de planification. Le benchmark publié sur un Panda est parlant : la combinaison courante TOTG + Ruckig dépasse les limites d'accélération de plus de 1 000 % sur certains plans, alors que vegam reste sous 100 % de chaque limite et passe même un demi-tour de 180° que TOTG ne sait pas traiter. Limite actuelle : mouvements arrêt-à-arrêt, joints à un seul degré de liberté.

[Open Robotics Discourse](https://discourse.openrobotics.org/t/jerk-limited-time-parameterization-plugin-for-moveit-2/61324){ .src target="_blank" rel="noopener" } [GitHub](https://github.com/hashb/vegam){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [open source](themes/open-source.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### gaitOS : un seul nœud ROS 2 pour plusieurs robots à pattes { #gaitos-un-seul-nud-ros-2-pour-plusieurs-robots-a-pattes data-fav="2026/12/2026-12-22/#gaitos-un-seul-nud-ros-2-pour-plusieurs-robots-a-pattes" }

Framework open source où un nœud lifecycle par robot fait tourner la boucle temps réel, et où chaque brique (matériel, moteurs, IMU, capteurs de contact, estimateur d'état, contrôleurs, modes) est un plugin pluginlib choisi par paramètres. Il gère le Go2 et le R1 d'Unitree, et le NAO a été ajouté avec seulement son URDF, un SRDF et des fichiers de paramètres. MuJoCo tourne dans le nœud en pas synchronisé et publie /clock ; sous Gazebo, la boucle PD est fermée à chaque pas de physique.

[Open Robotics Discourse](https://discourse.openrobotics.org/t/gaitos-a-ros-2-framework-for-legged-robots-go2-r1-nao-with-mujoco-gazebo-vendor-interface-emulation-and-learned-policies/61303){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [matériel](themes/materiel.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### snapshots.ros.org : un incident qui casse des builds en production { #snapshotsrosorg-un-incident-qui-casse-des-builds-en-production data-fav="2026/12/2026-12-22/#snapshotsrosorg-un-incident-qui-casse-des-builds-en-production" }

Les dépôts « snapshot » de ROS figent l'état exact des paquets à une date donnée, pour des builds et déploiements reproductibles. Ces derniers jours, des chemins datés répondaient 403 et le site présentait un certificat *.cloudfront.net, ce qui a cassé des CI. OSRF a corrigé le 403. Point utile à retenir : le dépôt n'est pas prévu pour HTTPS. C'est la signature GPG des fichiers Release qui garantit l'intégrité côté apt, et une erreur « not signed » vient souvent d'un téléchargement raté, pas d'une clé expirée.

[Open Robotics Discourse](https://discourse.openrobotics.org/t/snapshots-repository-ssl-certificate-failure/61323){ .src target="_blank" rel="noopener" } [GitHub](https://github.com/osrf/infrastructure/issues/22){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [open source](themes/open-source.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### Linux 7.4 est sorti, probable prochain noyau LTS { #linux-74-est-sorti-probable-prochain-noyau-lts data-fav="2026/12/2026-12-22/#linux-74-est-sorti-probable-prochain-noyau-lts" }

Au programme : io_uring peut faire des E/S directement entre un tampon DMA-BUF (par exemple la mémoire d'un GPU) et un SSD NVMe, sans passer par la RAM principale. Un nouvel algorithme de congestion TCP, ROCCET, dérivé de CUBIC, ralentit avant de perdre des paquets en surveillant le RTT et le rythme des accusés de réception, pour réduire la latence en 4G/5G. Le driver binder écrit en C est retiré au profit de sa version Rust. Côté SoC, on note le CAN-FD activé sur RK3588.

[CNX Software](https://www.cnx-software.com/2026/12/21/linux-7-4-release-main-changes-arm-risc-v-and-mips-architectures/){ .src target="_blank" rel="noopener" } [logiciel](themes/logiciel.md){ .tag } [matériel](themes/materiel.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### reComputer J6015 : Jetson Thor T5000 en boîtier compact { #recomputer-j6015-jetson-thor-t5000-en-boitier-compact data-fav="2026/12/2026-12-22/#recomputer-j6015-jetson-thor-t5000-en-boitier-compact" }

Seeed sort une machine d'inférence embarquée pour la robotique autour du module NVIDIA Jetson Thor T5000 (jusqu'à 2070 TFLOPS annoncés, en précision réduite) avec 1 To de stockage industriel. C'est une étape vers des modèles vision-langage-action exécutés à bord plutôt que dans le cloud.

[CNX Software](https://www.cnx-software.com/2026/12/21/recomputer-j6015-a-compact-nvidia-jetson-thor-t5000-edge-ai-box-for-robotics-and-physical-ai/){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [embarqué](themes/embarque.md){ .tag }
{ .actu-foot }

</section>

<section class="actu actu--concept" markdown>

### 💡 Concept du jour : le jerk (à-coup) { #concept-du-jour-le-jerk-a-coup data-fav="2026/12/2026-12-22/#concept-du-jour-le-jerk-a-coup" }

Le jerk est la dérivée de l'accélération, donc la vitesse à laquelle l'accélération change. Une trajectoire limitée seulement en vitesse et en accélération peut faire « sauter » l'accélération d'un coup. Pour un moteur, ce saut correspond à un échelon de couple : il excite les résonances mécaniques, use les réducteurs et fait vibrer l'outil. Limiter le jerk arrondit ces transitions : le profil de vitesse prend une forme en S au lieu d'un trapèze. Le mouvement prend un peu plus de temps, mais il est plus doux et plus précis. C'est ce qu'ajoute vegam.

[concept](themes/concept.md){ .tag }
{ .actu-foot }

</section>

## Veilles précédentes

<div class="cartes" markdown>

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

- [**Mercredi 16 décembre 2026**](2026/12/2026-12-16.md) <span class="carte-meta">7 actus · 3 min</span>

    - Commande en couple calculé sans capteur de couple
    - SCALPEL : corriger une politique robot sans tout re-tester
    - Du fichier CAO à un bipède qui marche en 10 minutes
    - *et 4 autres…*

</div>

[Les 57 veilles dans les archives →](archives.md){ .lien-suite }

<p class="a-propos" markdown>
Télémétrie est une veille automatisée : les résumés sont rédigés par Rosetta, un assistant IA, à partir des sources citées sous chaque actu. [Voir les sources suivies](sources.md).
</p>

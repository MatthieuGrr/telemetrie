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

[Lire la veille du jour](2026/12/2026-12-09.md){ .md-button .md-button--primary } [Archives](archives.md){ .md-button } [Thèmes](tags.md){ .md-button } [Flux RSS](feed.xml){ .md-button }
{ .hero-actions }

</div>

## [Mercredi 9 décembre 2026](2026/12/2026-12-09.md) { .jour }

**6 actus** · 3 min de lecture
{ .veille-meta }

<section class="actu" markdown>

### Un robot domestique sous ROS 2 dont la sécurité vit hors de ROS { #un-robot-domestique-sous-ros-2-dont-la-securite-vit-hors-de-ros data-fav="2026/12/2026-12-09/#un-robot-domestique-sous-ros-2-dont-la-securite-vit-hors-de-ros" }

Le projet open source Rover (base Waveshare skid-steer, lidar 360°, OAK-D Lite, Jetson Orin Nano à 15 W) cherche un objet nommé dans une maison, avec slam_toolbox, Nav2 et ros2_control. Le parti pris d'architecture est instructif : la mission, le chien de garde et le veto de sécurité tournent dans un serveur séparé, qui lit lui-même le lidar (il garde donc un scan si la pile ROS se fige) et le republie vers ROS pour le SLAM. Une seule passerelle HTTP, aux routes limitées, relie les deux mondes ; le plugin matériel ros2_control passe par ce serveur, si bien que ROS ne peut pas faire tourner une roue qu'il refuserait. Les sécurités sont en série (collision_monitor de Nav2, puis re-vérification sur le lidar) et l'arbitrage des pilotes est explicite : le bouton Stop d'un humain prime sur la manette, qui prime sur l'autonomie.

[Open Robotics Discourse](https://discourse.openrobotics.org/t/rover-an-indoor-object-search-robot-on-ros-2-humble-with-the-safety-veto-kept-outside-ros-now-driving-itself-in-a-real-home/60742){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [sécurité](themes/securite.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### Ce que 40 ms de latence font à une politique de marche apprise { #ce-que-40-ms-de-latence-font-a-une-politique-de-marche-apprise data-fav="2026/12/2026-12-09/#ce-que-40-ms-de-latence-font-a-une-politique-de-marche-apprise" }

Un développeur a empaqueté une politique de marche par apprentissage par renforcement pour l'humanoïde Unitree G1 (export ONNX) en nœud ROS 2 Jazzy à 50 Hz, face à un nœud MuJoCo qui joue le robot à 200 Hz. Entraînée sans délai, la politique chute dès qu'on ajoute 40 ms de retard d'actionnement ; réentraînée avec un délai aléatoire de 0 à 40 ms, elle ne tombe plus jusqu'à 60 ms, au prix de 6 à 12 % de vitesse. Astuce simple pour mesurer la latence de bout en bout : chaque commande porte l'horodatage du message capteur dont elle est issue. Un test de marche de 15 s tourne en CI à chaque push.

[Open Robotics Discourse](https://discourse.openrobotics.org/t/g1-humanoid-walking-policy-as-a-ros-2-node-mujoco-sim-what-latency-does-to-an-rl-policy/60745){ .src target="_blank" rel="noopener" } [GitHub](https://github.com/mohamedeyaad/g1-walk-sim2sim){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [IA](themes/ia.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### SBOM pour les paquets ROS 2 : le Cyber Resilience Act pousse { #sbom-pour-les-paquets-ros-2-le-cyber-resilience-act-pousse data-fav="2026/12/2026-12-09/#sbom-pour-les-paquets-ros-2-le-cyber-resilience-act-pousse" }

Après la conférence ROS-Industrial Europe, un fil fait le point sur la génération d'inventaires logiciels (SBOM) pour ROS 2, exigés de fait par le Cyber Resilience Act européen pour les produits vendus dans l'UE. La stratégie 2026 d'Open Robotics prévoit d'en fournir pour sa suite, le PMC en a parlé en août, et le groupe meta-ros (Yocto/OpenEmbedded) a déjà commencé à produire du SPDX. Pour qui livre des robots en Europe, c'est un chantier à suivre de près.

[Open Robotics Discourse](https://discourse.openrobotics.org/t/sbom-generation-for-ros-2-packages-existing-initiatives-and-collaboration-opportunities/60731){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [logiciel](themes/logiciel.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### Faire tourner un modèle VLA de navigation entièrement à bord d'un Jetson { #faire-tourner-un-modele-vla-de-navigation-entierement-a-bord-dun-jetson data-fav="2026/12/2026-12-09/#faire-tourner-un-modele-vla-de-navigation-entierement-a-bord-dun-jetson" }

Ce papier embarque GemNav, un modèle vision-langage-action de navigation basé sur Gemma 4, sur Jetson Thor et Orin via TensorRT : 261 ms par pas de contrôle sur Thor, 398 ms sur Orin, contre 962 ms en décodage autorégressif classique. Deux leçons contre-intuitives : la quantification des poids en 4 bits réduit la mémoire d'environ 30 % mais rallonge la latence de 42 à 138 % et fait perdre une modalité ; et un export peut échouer silencieusement, le moteur produisant des trajectoires plausibles tout en étant « aveugle ». Les auteurs proposent des tests comportementaux qui attrapent ce que les métriques de parité hors ligne ratent.

[arXiv](https://arxiv.org/abs/2612.12066){ .src target="_blank" rel="noopener" } [IA](themes/ia.md){ .tag } [robotique](themes/robotique.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### ESP-IDF v6.2-beta1 { #esp-idf-v62-beta1 data-fav="2026/12/2026-12-09/#esp-idf-v62-beta1" }

Espressif publie la première bêta de la v6.2, compatible pour l'essentiel avec la v6.1. Au menu : NimBLE 1.10, profil Bluetooth classique PAN (réseau IP sur Bluetooth), tampons DMA de l'I2S en PSRAM pour libérer la RAM interne, transferts SPI maître de plus de 32 ko en DMA et mode DDR (échantillonnage sur les deux fronts), et l'ISP de l'ESP32-P4 qui peut traiter une image brute lue en mémoire sans capteur branché. L'installation recommandée passe désormais par l'outil EIM.

[GitHub](https://github.com/espressif/esp-idf/releases/tag/v6.2-beta1){ .src target="_blank" rel="noopener" } [embarqué](themes/embarque.md){ .tag } [matériel](themes/materiel.md){ .tag }
{ .actu-foot }

</section>

<section class="actu actu--concept" markdown>

### 💡 Concept du jour : le SBOM (Software Bill of Materials) { #concept-du-jour-le-sbom-software-bill-of-materials data-fav="2026/12/2026-12-09/#concept-du-jour-le-sbom-software-bill-of-materials" }

Un SBOM est la « nomenclature » d'un logiciel, comme la BOM d'une carte électronique : la liste de tous les composants qu'il embarque (bibliothèques, versions, licences, provenance), dans un format lisible par machine (SPDX ou CycloneDX). Son intérêt apparaît le jour où une faille est publiée dans une bibliothèque : avec les SBOM de ses produits, un fabricant sait en quelques minutes quels robots ou firmwares sont touchés, au lieu de fouiller chaque image. C'est pour cela que le Cyber Resilience Act européen en fait une pièce centrale de la conformité.

[concept](themes/concept.md){ .tag }
{ .actu-foot }

</section>

## Veilles précédentes

<div class="cartes" markdown>

- [**Mardi 8 décembre 2026**](2026/12/2026-12-08.md) <span class="carte-meta">6 actus · 3 min</span>

    - ROS 2 : la journalisation va être refondue
    - AMD rachète Robotec.ai, spécialiste de la simulation robotique
    - Linux : un utilisateur sans privilèges peut détourner un port TCP (CVE-2026-143532)
    - *et 3 autres…*

- [**Dimanche 6 décembre 2026**](2026/12/2026-12-06.md) <span class="carte-meta">7 actus · 3 min</span>

    - L'IA submerge les mainteneurs open source : Raspberry Pi, Home Assistant et Linux…
    - Pixi 0.86 : corriger une dépendance vulnérable sans tout remettre à jour
    - OAK 4 Lite : stéréo neuronale et temps de vol fusionnés dans la caméra
    - *et 4 autres…*

- [**Samedi 5 décembre 2026**](2026/12/2026-12-05.md) <span class="carte-meta">7 actus · 3 min</span>

    - NavRl : qui passe en premier quand plusieurs flottes partagent un couloir
    - ROS 2 : une politique de gestion des exceptions dans l'executor ?
    - Primvaria : des objets « difficiles » pour la simulation, tous différents
    - *et 4 autres…*

- [**Vendredi 4 décembre 2026**](2026/12/2026-12-04.md) <span class="carte-meta">7 actus · 3 min</span>

    - Images et nuages de points en mémoire partagée, sans toucher au DDS
    - REP 159 : des distributions ROS qui en étendent d'autres
    - Robot Monitor : un diagnostic ROS 2 en une commande
    - *et 4 autres…*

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

</div>

[Les 44 veilles dans les archives →](archives.md){ .lien-suite }

<p class="a-propos" markdown>
Télémétrie est une veille automatisée : les résumés sont rédigés par Rosetta, un assistant IA, à partir des sources citées sous chaque actu. [Voir les sources suivies](sources.md).
</p>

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

[Lire la veille du jour](2026/12/2026-12-05.md){ .md-button .md-button--primary } [Archives](archives.md){ .md-button } [Thèmes](tags.md){ .md-button } [Flux RSS](feed.xml){ .md-button }
{ .hero-actions }

</div>

## [Samedi 5 décembre 2026](2026/12/2026-12-05.md) { .jour }

**7 actus** · 3 min de lecture
{ .veille-meta }

<section class="actu" markdown>

### NavRl : qui passe en premier quand plusieurs flottes partagent un couloir { #navrl-qui-passe-en-premier-quand-plusieurs-flottes-partagent-un-couloir data-fav="2026/12/2026-12-05/#navrl-qui-passe-en-premier-quand-plusieurs-flottes-partagent-un-couloir" }

- Une couche apprise s'insère entre Nav2 et la base de chaque robot et décide, pour ce robot seul, d'avancer, céder, reculer ou s'écarter. Nav2 reste inchangé et il n'y a pas de serveur central.
- La différence avec Open-RMF et la plupart des travaux : l'entraînement suppose des robots hétérogènes (tailles, vitesses), 15 % de robots qui ne coopèrent pas du tout et jusqu'à 30 % de messages perdus. Dans Gazebo, 4 robots face à face dans un couloir de 1,1 m : 0 mission sur 10 avec Nav2 seul, 9 sur 10 avec NavRl. Code et politiques pré-entraînées fournis, démo de 3 minutes sur CPU.

[Open Robotics Discourse](https://discourse.openrobotics.org/t/navrl-who-goes-first-when-fleets-share-corridors/60583){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [matériel](themes/materiel.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### ROS 2 : une politique de gestion des exceptions dans l'executor ? { #ros-2-une-politique-de-gestion-des-exceptions-dans-lexecutor data-fav="2026/12/2026-12-05/#ros-2-une-politique-de-gestion-des-exceptions-dans-lexecutor" }

- Point de départ : un ticket de message_filters où un message avec un horodatage invalide lève une exception qui fait tomber tout le pipeline du robot. Aujourd'hui, les options sont de filtrer chaque flux en entrée ou d'entourer `spin()` d'un try/catch.
- La proposition : déclarer, à la création du nœud ou de l'executor, une politique (ignorer, journaliser, relancer, arrêter) qui intercepte les exceptions des callbacks. Bonne discussion de conception, notamment sur le niveau où la placer : un executor fait tourner plusieurs nœuds qui n'ont pas forcément les mêmes besoins.

[Open Robotics Discourse](https://discourse.openrobotics.org/t/why-not-add-some-kind-of-exception-handling-policy-to-rclcpp-and-rclpy-executoris/60530){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### Primvaria : des objets « difficiles » pour la simulation, tous différents { #primvaria-des-objets-difficiles-pour-la-simulation-tous-differents data-fav="2026/12/2026-12-05/#primvaria-des-objets-difficiles-pour-la-simulation-tous-differents" }

- Générateur open source (MIT) de modèles OpenUSD avec physique pour ce que les robots manipulent mal : câbles et leurs connecteurs (USB-C, RJ45, M12…), visserie ISO, tissus, matériaux granulaires. Chaque fichier est une instance unique : dimensions, raideur, frottement et usure sont tirés dans des tolérances publiées, et les valeurs tirées sont livrées avec le fichier.
- Couches pour MuJoCo et Newton, export optionnel vers Isaac Sim ; le site précise ce qui est testé et ce qui ne l'est pas encore. Une bonne application de la « domain randomization » au niveau des objets.

[primvaria.com](https://primvaria.com){ .src target="_blank" rel="noopener" } [Open Robotics Discourse](https://discourse.openrobotics.org/t/primvaria-varied-physics-ready-openusd-assets-for-robot-simulation-cables-fasteners-cloth-grains/60596){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [open source](themes/open-source.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### Cogless : un ESC brushless open source sur un seul MCU RISC-V { #cogless-un-esc-brushless-open-source-sur-un-seul-mcu-risc-v data-fav="2026/12/2026-12-05/#cogless-un-esc-brushless-open-source-sur-un-seul-mcu-risc-v" }

- Carte de 45 × 40 mm (4 couches, 2S à 4S) construite autour du WCH CH32M007, un microcontrôleur de commande moteur qui intègre le pré-driver de grilles triphasé 48 V, l'amplificateur de courant et des comparateurs reliés directement à l'entrée de coupure du timer PWM (voir le concept du jour). Il ne reste à côté que six MOSFET et quelques passifs.
- KiCad sous CERN-OHL-S v2, firmware GPL-3.0. Projet encore en cours : les essais à pleine puissance avec hélice restent à faire et le DShot est prévu.

[CNX Software](https://www.cnx-software.com/2026/12/04/cogless-an-open-source-hardware-brushless-esc-based-on-wch-ch32m007-risc-v-motor-control-mcu/){ .src target="_blank" rel="noopener" } [GitHub](https://github.com/rmingon/Cogless){ .src target="_blank" rel="noopener" } [embarqué](themes/embarque.md){ .tag } [open source](themes/open-source.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### BetterSPICE : simuler le circuit ET le firmware du microcontrôleur { #betterspice-simuler-le-circuit-et-le-firmware-du-microcontroleur data-fav="2026/12/2026-12-05/#betterspice-simuler-le-circuit-et-le-firmware-du-microcontroleur" }

- Simulateur de circuits open source (Windows, Linux, macOS, plus une version navigateur) : on dessine le schéma, on écrit le code du MCU, et le firmware tourne contre les vraies tensions des broches (GPIO, ADC, DAC, PWM, timers, UART, I2C, SPI, CAN). Import de schémas KiCad, EasyEDA, LTspice, Altium.
- La version de bureau ajoute ngspice et une bibliothèque de plus de 160 000 modèles constructeurs ; à l'essai, l'import d'un gros schéma KiCad remplace encore certains composants par des boîtes noires.

[CNX Software](https://www.cnx-software.com/2026/12/04/betterspice-an-open-source-circuit-editor-and-simulator-with-mcu-code-support/){ .src target="_blank" rel="noopener" } [embarqué](themes/embarque.md){ .tag } [logiciel](themes/logiciel.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### TNY-360 V2 : un quadrupède ESP32-S3 avec des servos de loisir rendus asservis { #tny-360-v2-un-quadrupede-esp32-s3-avec-des-servos-de-loisir-rendus-asservis data-fav="2026/12/2026-12-05/#tny-360-v2-un-quadrupede-esp32-s3-avec-des-servos-de-loisir-rendus-asservis" }

- Robot chien open source imprimable en 3D : douze servos MG996R modifiés, chacun avec un tampon à amplificateur opérationnel ajouté pour lire la position réelle de l'axe. Les 16 signaux analogiques passent par un multiplexeur 74HC4067 vers l'ADC de l'ESP32-S3, ce qui permet une boucle de contrôle à 200 Hz qui corrige les retards et les imprécisions des servos.
- Électronique répartie sur plusieurs PCB, avec puissance moteur séparée de la logique (rails dédiés, masse en étoile). Firmware ESP-IDF qui répartit le travail sur les deux cœurs.

[CNX Software](https://www.cnx-software.com/2026/12/02/tny-360-an-esp32-s3-quadruped-robot-with-200hz-closed-loop-control-and-modified-mg996r-servos/){ .src target="_blank" rel="noopener" } [embarqué](themes/embarque.md){ .tag } [robotique](themes/robotique.md){ .tag }
{ .actu-foot }

</section>

<section class="actu actu--concept" markdown>

### Concept du jour : l'entrée de coupure (« break ») d'un timer PWM { #concept-du-jour-lentree-de-coupure-break-dun-timer-pwm data-fav="2026/12/2026-12-05/#concept-du-jour-lentree-de-coupure-break-dun-timer-pwm" }

- Sur les MCU de commande moteur (STM32, CH32M, etc.), le timer qui génère les PWM possède une entrée « break ». Quand elle est activée, par exemple par un comparateur qui détecte un courant excessif, le matériel force immédiatement toutes les sorties PWM dans un état sûr prédéfini (MOSFET bloqués), sans passer par une interruption ni par le logiciel.
- Tout se joue en quelques dizaines de nanosecondes et la protection reste active même si le firmware est planté ou bloqué. Le logiciel ne fait que constater la faute ensuite, puis réarmer. C'est le premier rempart contre un court-circuit sur un pont en H ou triphasé.

[concept](themes/concept.md){ .tag }
{ .actu-foot }

</section>

## Veilles précédentes

<div class="cartes" markdown>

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

</div>

[Les 41 veilles dans les archives →](archives.md){ .lien-suite }

<p class="a-propos" markdown>
Télémétrie est une veille automatisée : les résumés sont rédigés par Rosetta, un assistant IA, à partir des sources citées sous chaque actu. [Voir les sources suivies](sources.md).
</p>

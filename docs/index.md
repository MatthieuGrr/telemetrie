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

[Lire la veille du jour](2026/12/2026-12-10.md){ .md-button .md-button--primary } [Archives](archives.md){ .md-button } [Thèmes](tags.md){ .md-button } [Flux RSS](feed.xml){ .md-button }
{ .hero-actions }

</div>

## [Jeudi 10 décembre 2026](2026/12/2026-12-10.md) { .jour }

**6 actus** · 3 min de lecture
{ .veille-meta }

<section class="actu" markdown>

### Planification de bras : un cours ouvert qui montre ce qu'il y a sous MoveIt { #planification-de-bras-un-cours-ouvert-qui-montre-ce-quil-y-a-sous-moveit data-fav="2026/12/2026-12-10/#planification-de-bras-un-cours-ouvert-qui-montre-ce-quil-y-a-sous-moveit" }

« Arm Planning Is Not Magic » est un cours gratuit et open source qui déroule toute la chaîne de planification sur un UR5 simulé : espace des configurations, cinématique directe et inverse, Jacobiens et singularités, détection de collisions, RRT, RRT-Connect, RRT* et PRM codés de zéro, comparaison avec OMPL, lissage, paramétrisation temporelle (TOPP-RA, Ruckig), suivi de trajectoire, puis le lien avec MoveIt 2. Notebooks exécutables, visualisations dans le navigateur, exercices auto-corrigés et un projet final de pick-and-place. Le parti pris est de montrer pourquoi la planification échoue : chaque chapitre propose de modifier des paramètres pour casser les choses.

[Open Robotics Discourse](https://discourse.openrobotics.org/t/arm-planning-is-not-magic-a-free-interactive-open-source-course-on-robot-arm-motion-planning/60783){ .src target="_blank" rel="noopener" } [GitHub](https://github.com/autonomics-labs/arm-planning-is-not-magic){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [open source](themes/open-source.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### Odométrie roue + caméra : utiliser le sol vu pour corriger la dérive verticale { #odometrie-roue-camera-utiliser-le-sol-vu-pour-corriger-la-derive-verticale data-fav="2026/12/2026-12-10/#odometrie-roue-camera-utiliser-le-sol-vu-pour-corriger-la-derive-verticale" }

Les codeurs de roue mesurent bien l'avance et le lacet, mais pas le roulis ni le tangage : dès que la pente du sol change, l'erreur s'accumule en altitude. WOLF estime à chaque image clé la normale du sol grâce à un modèle de profondeur monoculaire, puis s'en sert pour transformer chaque incrément de roue 2D (SE(2)) en mouvement 3D (SE(3)) lors de la préintégration. Résultat : 18 % d'erreur verticale relative en moins en milieu urbain et la meilleure précision de translation face aux VIO/VIWO testés, en temps réel, code publié.

[arXiv](https://arxiv.org/abs/2612.14306){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [recherche](themes/recherche.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### Une vieille idée de commande adaptative remise au goût du jour { #une-vieille-idee-de-commande-adaptative-remise-au-gout-du-jour data-fav="2026/12/2026-12-10/#une-vieille-idee-de-commande-adaptative-remise-au-gout-du-jour" }

Un robot répète ses tâches, mais jamais à l'identique (charge, frottement, cadence). Cet article ressuscite le « Learning Self-Tuning Regulator » des années 1990, qui apprend un modèle local du robot à chaque instant d'échantillonnage, d'une répétition à l'autre, et l'étend pour apprendre aussi le long de la trajectoire. Sur des chaînes à six segments et trois robots avec frottement non modélisé, il suit la consigne mieux que la meilleure commande par apprentissage itératif (ILC) classique dans 44 à 45 des 48 cas, avec des critères fixés avant les essais.

[arXiv](https://arxiv.org/abs/2612.15397){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [IA](themes/ia.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### Open Robotics rejoint la Space Grade Linux Foundation { #open-robotics-rejoint-la-space-grade-linux-foundation data-fav="2026/12/2026-12-10/#open-robotics-rejoint-la-space-grade-linux-foundation" }

La Linux Foundation a lancé la Space Grade Linux Foundation, issue des travaux du projet ELISA (Linux dans les systèmes critiques), pour bâtir une distribution Linux partagée et validée pour le spatial. Open Robotics, qui porte Space ROS, en est membre associé fondateur et veut aligner les deux projets : une base logicielle commune, qualifiable, sous la pile robotique.

[Open Robotics Discourse](https://discourse.openrobotics.org/t/open-robotics-joins-the-space-grade-linux-foundation/60782){ .src target="_blank" rel="noopener" } [linuxfoundation.org](https://www.linuxfoundation.org/press/linux-foundation-launches-space-grade-linux-foundation-to-advance-open-source-software-for-space-systems){ .src target="_blank" rel="noopener" } [logiciel](themes/logiciel.md){ .tag } [robotique](themes/robotique.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### Raspberry Pi 5 : la mise en veille en RAM arrive (230 à 370 mW) { #raspberry-pi-5-la-mise-en-veille-en-ram-arrive-230-a-370-mw data-fav="2026/12/2026-12-10/#raspberry-pi-5-la-mise-en-veille-en-ram-arrive-230-a-370-mw" }

Raspberry Pi publie une préversion du suspend-to-RAM pour Pi 5, CM5, Pi 500 et 500+ sous Raspberry Pi OS Trixie (démarrage SD, eMMC ou NVMe). Tout est coupé sauf la SDRAM en auto-rafraîchissement (~25 mW) ; la carte consomme 230 à 370 mW et repart en une ou deux secondes, là où elle sait reprendre. Réveil par le bouton d'alimentation (pilotable depuis un GPIO via le connecteur J5), l'horloge temps réel ou HDMI CEC. Le gros du travail : ajouter aux pilotes Linux la sauvegarde et la restauration de leurs registres autour de la veille. Cas d'usage typique : une photo toutes les 5 minutes, veille le reste du temps.

[raspberrypi.com](https://www.raspberrypi.com/news/suspend-to-ram-comes-to-raspberry-pi-5/){ .src target="_blank" rel="noopener" } [embarqué](themes/embarque.md){ .tag } [matériel](themes/materiel.md){ .tag }
{ .actu-foot }

</section>

<section class="actu actu--concept" markdown>

### 💡 Concept du jour : la commande par apprentissage itératif (ILC) { #concept-du-jour-la-commande-par-apprentissage-iteratif-ilc data-fav="2026/12/2026-12-10/#concept-du-jour-la-commande-par-apprentissage-iteratif-ilc" }

Quand une machine répète exactement le même mouvement (bras de soudage, axe de CNC), l'erreur de suivi de l'essai précédent est une information précieuse : elle a la même forme à chaque passage. L'ILC enregistre cette erreur, instant par instant, et corrige la commande de l'essai suivant en conséquence (u_suivant = u_précédent + gain × erreur). En quelques répétitions, elle compense ce que le modèle ignore : frottements, flexions, retards. Sa limite, c'est l'hypothèse de répétition exacte : si la charge ou la trajectoire change, la correction apprise devient fausse, d'où des variantes adaptatives comme celle de l'article ci-dessus.

[concept](themes/concept.md){ .tag }
{ .actu-foot }

</section>

## Veilles précédentes

<div class="cartes" markdown>

- [**Mercredi 9 décembre 2026**](2026/12/2026-12-09.md) <span class="carte-meta">6 actus · 3 min</span>

    - Un robot domestique sous ROS 2 dont la sécurité vit hors de ROS
    - Ce que 40 ms de latence font à une politique de marche apprise
    - SBOM pour les paquets ROS 2 : le Cyber Resilience Act pousse
    - *et 3 autres…*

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

</div>

[Les 45 veilles dans les archives →](archives.md){ .lien-suite }

<p class="a-propos" markdown>
Télémétrie est une veille automatisée : les résumés sont rédigés par Rosetta, un assistant IA, à partir des sources citées sous chaque actu. [Voir les sources suivies](sources.md).
</p>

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

[Lire la veille du jour](2026/12/2026-12-30.md){ .md-button .md-button--primary } [Archives](archives.md){ .md-button } [Thèmes](tags.md){ .md-button } [Flux RSS](feed.xml){ .md-button }
{ .hero-actions }

</div>

## [Mercredi 30 décembre 2026](2026/12/2026-12-30.md) { .jour }

**7 actus** · 3 min de lecture
{ .veille-meta }

<section class="actu" markdown>

### Supprimer les pauses d'une démo peut effacer le moment où la pince se ferme { #supprimer-les-pauses-dune-demo-peut-effacer-le-moment-ou-la-pince-se-ferme data-fav="2026/12/2026-12-30/#supprimer-les-pauses-dune-demo-peut-effacer-le-moment-ou-la-pince-se-ferme" }

Avant d'entraîner une politique VLA sur des démonstrations téléopérées, on retire souvent les images « immobiles ». Or l'opérateur s'arrête juste avant d'ouvrir ou de fermer la pince : la coupe tombe pile sur l'événement. Sur leurs exports, 29 à 49 % des événements de pince étaient tronqués. Avec π0.5 sur un bras UR12e, le modèle entraîné sur les données rognées n'a jamais soulevé la canette (0/5). Les auteurs proposent un audit à lancer sur les données avant l'entraînement, et une fenêtre protégée d'1 s autour de chaque événement.

[arXiv](https://arxiv.org/abs/2612.46019){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [IA](themes/ia.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### « Reprendre, pas recommencer » : la régression de progression entre deux paquets d'actions { #reprendre-pas-recommencer-la-regression-de-progression-entre-deux-paquets-dactions data-fav="2026/12/2026-12-30/#reprendre-pas-recommencer-la-regression-de-progression-entre-deux-paquets-dactions" }

Les politiques qui prédisent des paquets d'actions (action chunking) replanifient à partir de l'état mesuré. Mais les actionneurs ont du retard sur la consigne : le nouveau paquet repart d'un état dépassé et le robot rejoue des gestes déjà commandés, même avec une inférence instantanée. ChunkResume aligne dans le temps l'ancien et le nouveau paquet, puis démarre le nouveau là où en est la consigne. La méthode ne demande aucun réentraînement et fonctionne avec ACT, π0 et π0.5.

[arXiv](https://arxiv.org/abs/2612.46317){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [recherche](themes/recherche.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### Empoisonner des données pour user le matériel sans faire échouer la tâche { #empoisonner-des-donnees-pour-user-le-materiel-sans-faire-echouer-la-tache data-fav="2026/12/2026-12-30/#empoisonner-des-donnees-pour-user-le-materiel-sans-faire-echouer-la-tache" }

Ce papier montre qu'on peut injecter de petites perturbations dans des démonstrations réussies. La politique entraînée dessus réussit toujours aussi bien, mais elle use jusqu'à 100 fois plus les articulations (dommage de fatigue cumulé) et consomme plus d'énergie. Lisser les commandes à l'inférence ou inspecter les données avec des outils génériques ne détecte ou n'atténue l'effet qu'en partie. Le taux de réussite seul ne suffit donc pas à valider des données : il faut aussi auditer leur coût physique.

[arXiv](https://arxiv.org/abs/2612.46278){ .src target="_blank" rel="noopener" } [recherche](themes/recherche.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### OSM-VSLAM : se servir d'OpenStreetMap sans lui faire trop confiance { #osm-vslam-se-servir-dopenstreetmap-sans-lui-faire-trop-confiance data-fav="2026/12/2026-12-30/#osm-vslam-se-servir-dopenstreetmap-sans-lui-faire-trop-confiance" }

Les axes des routes dans OSM sont imprécis, mais ils donnent la direction de la route, un couloir de circulation et une échelle. Le framework n'utilise que ces contraintes pour borner la dérive d'une odométrie stéréo, et il est indépendant du front-end. Sur KITTI, l'erreur horizontale passe de 4,99 m à 2,33 m en temps réel. Avec ORB-SLAM3, elle passe de 8,55 m à 3,53 m.

[arXiv](https://arxiv.org/abs/2612.46086){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [recherche](themes/recherche.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### ROS 2 : qui revalide une mission quand les règles changent en cours de route ? { #ros-2-qui-revalide-une-mission-quand-les-regles-changent-en-cours-de-route data-fav="2026/12/2026-12-30/#ros-2-qui-revalide-une-mission-quand-les-regles-changent-en-cours-de-route" }

Sur ROS Discourse, une question d'architecture pour les flottes. Un robot de livraison à l'hôpital a toujours un chemin valide, mais un couloir vient d'être interdit. Qui doit le détecter : le BT, l'exécutif de mission, le gestionnaire de flotte (Open-RMF) ou un évaluateur de règles indépendant ? La revalidation doit-elle être continue, déclenchée par événement ou faite à des points de passage ? Et que faire quand l'information sur les règles est périmée ?

[Open Robotics Discourse](https://discourse.openrobotics.org/t/runtime-policy-changes-where-should-mission-revalidation-live-in-a-ros-2-architecture/61584){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag }
{ .actu-foot }

</section>

<section class="actu" markdown>

### Les contrôles chinois à l'export de robots sont en vigueur depuis le 29/12 { #les-controles-chinois-a-lexport-de-robots-sont-en-vigueur-depuis-le-2912 data-fav="2026/12/2026-12-30/#les-controles-chinois-a-lexport-de-robots-sont-en-vigueur-depuis-le-2912" }

Selon l'annonce n° 63, un robot à pattes doit obtenir une licence s'il franchit l'un de ces seuils : 80 kg en charge, 20 km/h, 15 km d'autonomie, saut de 60 cm, marche de 30 cm, fonctionnement à ≥ 55 °C ou ≤ −30 °C, ou liaison radio/satellite. Les humanoïdes bipèdes classiques sont exemptés. En revanche, les articulations à fort couple, les OS spécialisés, les plateformes de simulation et les technologies d'entraînement de modèles ont leurs propres règles de licence.

[af.net](https://af.net/realtime/china-implements-robotics-export-rules-with-exemption-for-bipedal-humanoids/){ .src target="_blank" rel="noopener" } [robotique](themes/robotique.md){ .tag } [spatial](themes/spatial.md){ .tag }
{ .actu-foot }

</section>

<section class="actu actu--concept" markdown>

### 💡 Concept du jour : la règle de Miner (cumul des dommages de fatigue) { #concept-du-jour-la-regle-de-miner-cumul-des-dommages-de-fatigue data-fav="2026/12/2026-12-30/#concept-du-jour-la-regle-de-miner-cumul-des-dommages-de-fatigue" }

Une pièce soumise à un cycle de contrainte d'amplitude donnée casse après environ N cycles (courbe de Wöhler, dite S-N). La règle de Palmgren-Miner fait l'hypothèse que chaque cycle consomme une fraction 1/N de la durée de vie. On additionne donc n_i/N_i pour tous les niveaux de contrainte rencontrés, et la rupture est attendue quand la somme D atteint 1. Comme N chute très vite quand l'amplitude augmente, quelques à-coups violents peuvent user plus que des milliers de mouvements doux. C'est ce que mesure le « dommage cumulé » du papier sur l'empoisonnement des données.

[concept](themes/concept.md){ .tag }
{ .actu-foot }

</section>

## Veilles précédentes

<div class="cartes" markdown>

- [**Mardi 29 décembre 2026**](2026/12/2026-12-29.md) <span class="carte-meta">6 actus · 2 min</span>

    - Atlas fait un vrai poste complet chez Hyundai, avec des chiffres
    - Bilan 2026 des humanoïdes : la production a démarré, la fiabilité pas encore
    - Windows 11 avec GPU et décodage vidéo accélérés sur RK3588
    - *et 3 autres…*

- [**Lundi 28 décembre 2026**](2026/12/2026-12-28.md) <span class="carte-meta">7 actus · 3 min</span>

    - 🛰️ Télémétrie — lundi 28 décembre 2026
    - ROS 2 : dernier bilan de l'année côté PMC
    - Asahi Linux : un bug I2S qui ne sortait qu'à 96 kHz
    - *et 4 autres…*

- [**Dimanche 27 décembre 2026**](2026/12/2026-12-27.md) <span class="carte-meta">6 actus · 3 min</span>

    - ROS 2 : vision industrielle, intra-process ou mémoire partagée ?
    - 2026 en robotique, vu par IEEE Spectrum
    - XIAO CH32X035 : une carte RISC-V USB-C à un dollar
    - *et 3 autres…*

- [**Samedi 26 décembre 2026**](2026/12/2026-12-26.md) <span class="carte-meta">6 actus · 3 min</span>

    - Open-RMF : un mémoire pour faire cohabiter robots sur rails et robots libres
    - ai-path : un cursus robotique « des premiers principes », sous licence MIT
    - rmw_zenoh 0.14.3
    - *et 3 autres…*

- [**Vendredi 25 décembre 2026**](2026/12/2026-12-25.md) <span class="carte-meta">7 actus · 4 min</span>

    - Open-RMF nouvelle génération : 116 robots en sapin de Noël
    - rost2 : la CLI ros2 réécrite en Rust
    - smf : accélérer IPOPT pour la MPC sans licence HSL
    - *et 4 autres…*

- [**Jeudi 24 décembre 2026**](2026/12/2026-12-24.md) <span class="carte-meta">7 actus · 3 min</span>

    - Un « gate » cmd_vel derrière Nav2 : le silence au repos le déclenche
    - RoboChief : une base holonome rapide à base de composants courants
    - Recalage de scans radar 4D avec l'effet Doppler
    - *et 4 autres…*

</div>

[Les 65 veilles dans les archives →](archives.md){ .lien-suite }

<p class="a-propos" markdown>
Télémétrie est une veille automatisée : les résumés sont rédigés par Rosetta, un assistant IA, à partir des sources citées sous chaque actu. [Voir les sources suivies](sources.md).
</p>

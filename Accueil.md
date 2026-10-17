🇬🇧 [English version](Home)

<p align="center"><img src="images/icon.png" width="96" alt="SatMe"></p>

# Documentation de SatMe

SatMe est une application Android pour les radioamateurs qui trafiquent par satellite : prédiction des passages, pointage de l'antenne, pilotage du poste avec correction Doppler, enregistrement, SSTV, APRS et carnet de trafic. Tout se calcule sur le téléphone, sans compte et sans publicité. Logiciel libre (GPL), fait par F4IOZ.

<p align="center">
<img src="images/fr-01-passes.webp" width="200" alt="Passages">
<img src="images/fr-02-pass.webp" width="200" alt="Page d'un passage">
<img src="images/fr-17-sstv-auto.webp" width="200" alt="SSTV automatique">
<img src="images/fr-19-aprs-map.webp" width="200" alt="Carte APRS">
</p>

## Une station, trois SatMe

<p align="center"><img src="images/satme-ensemble-fr.svg" width="100%" alt="Les trois SatMe : le téléphone, SatMe-PC et SatMe-Node au pied du mât ; le téléphone rejoint le PC par un QR code ; le même moteur partout"></p>

**SatMe** dans la poche, **[SatMe-PC](SatMe-PC-fr)** pour toute la station dans un navigateur (Linux, Windows, Raspberry Pi), **[SatMe-Node](Installer-SatMe-Node)** sur un Raspberry Pi au pied du mât pour le DATV de QO-100. Le même moteur partout ; le téléphone donne ses passages au PC en scannant un QR code. Nouveau : le **mode automatique** suit et enregistre chaque passage des satellites choisis, poste et rotor compris — sur le PC comme sur le téléphone.

**Nouveau sur SatMe-PC (octobre 2026)** : un **cockpit QO-100** qui nomme chaque signal de la cascade ; la **DATV** reçue avec un MiniTiouner, un ADALM-PLUTO ou un bladeRF 2.0 (le démodulateur DVB-S2 de SatMe), sa qualité en clair, des sous-titres en direct, et **émise** avec le modulateur DVB-S2 de SatMe ; la **SSTV** comme sur le téléphone et à l'émission ; un décodeur **FT8 / FT4** plus fort et PSK Reporter ; **phonie → texte** traduite sans Internet. → [SatMe-PC](SatMe-PC-fr)

<p align="center">
<img src="images/pc-datv.webp" width="49%" alt="SatMe-PC, DATV : un essai en intérieur sur 23 cm, l'ADALM-PLUTO émet et le bladeRF 2.0 reçoit avec le démodulateur DVB-S2 de SatMe">
<img src="images/pc-datv-qualite.webp" width="49%" alt="Qualité de réception DATV : la marge face au MODCOD, paquets, courbes, PID, constellation">
</p>

**Tu découvres ? [Pourquoi SatMe](Pourquoi-SatMe)** — un vrai passage de l'ISS, ses images, son son, et ce que SatMe fait en trafic.

## Pour commencer

1. [Installer SatMe](Installer-SatMe) — Google Play, autorisations, premier lancement
2. [Premiers pas](Premiers-pas) — ta station, les sources orbitales, les satellites suivis

## Utiliser SatMe

| | |
|---|---|
| 🛰 [Passages et suivi](Passages-et-suivi) | Prédictions, page d'un passage, boussole, rotor, carte du monde, timeline, notifications |
| 📡 [Éléments orbitaux](Elements-orbitaux) | AMSAT, CelesTrak, SatNOGS, le serveur GP SatMe, noms et statuts AMSAT |
| 📻 [Pilotage du poste (CAT)](Pilotage-CAT) | IC-9700, TS-2000, TH-D72, FT-817 / IC-705, clé SDR, Doppler, banc d'essai |
| 🎙 [Enregistrement audio](Enregistrement-audio) | Micro, Bluetooth, carte son USB du poste, câblage |
| 🖼 [Images SSTV](Images-SSTV) | Décodage en direct, redécodage, SSTV automatique (ISS ou un favori), la planche — aussi sur le PC |
| 🌦 [Images METEOR](Images-METEOR) | Images météo de METEOR-M2-3 / M2-4 avec une clé RTL-SDR : en direct, en automatique, depuis un enregistrement |
| 🎞 [Journal des passages](Journal-des-passages) | Chaque passage suivi : ciel ou carte, rejeu avec le son, vidéo et GIF — aussi sur le PC |
| 📍 [APRS](Guide-APRS) | ISS et terrestre, postes KISS, FT3D, carte, messages, trophées |
| 📒 [Carnet de trafic](Carnet-de-trafic) | Contacts, ADIF, Wavelog / Cloudlog, le pupitre du PC |
| 🗺 [Carrés et skeds](Carres-et-skeds) | Carte Maidenhead, POTA, hams.at, sked mutuel |
| 🌍 [QO-100](QO-100-fr) | Le transpondeur géostationnaire à bande étroite |
| 💻 [SatMe-PC](SatMe-PC-fr) | Toute la station dans un navigateur : carnet avec la station en direct, skeds, cockpit QO-100, DATV en réception et en émission, SSTV, FT8, phonie → texte, SDR (RTL-SDR, ADALM-PLUTO, bladeRF), METEOR, le téléphone rejoint par QR code — [installer sous Linux](Installer-SatMe-PC), [SatMe-Node sur un Raspberry Pi](Installer-SatMe-Node) |
| 🧩 [Extensions](Extensions-fr) | FT8 / FT4, radiosondes, clé RTL-SDR |

## Référence

- [Nouveautés, version par version](Nouveautes) — version actuelle : **20.82**
- [Serveur GP SatMe](Serveur-GP-SatMe) — le relais d'éléments qu'utilise SatMe, et comment héberger le tien
- [FAQ et dépannage](FAQ-fr)
- [Confidentialité](Confidentialite)

Les fonctions marquées **bêta** marchent mais sont encore jeunes ; certains postes sont signalés *pas encore essayés sur le matériel réel*. Les retours sont les bienvenus dans les [issues](https://github.com/f4ioz/SatMe/issues).

73 de F4IOZ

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

<p align="center"><img src="images/satme-ensemble-fr.svg" width="100%" alt="Les trois SatMe : le téléphone, SatMe-PC et SatMe-Node au pied du pylône ; le téléphone rejoint le PC par un QR code ; le même moteur partout"></p>

**SatMe** dans la poche, **[SatMe-PC](SatMe-PC-fr)** pour toute la station dans un navigateur (Linux, Windows, Raspberry Pi), **[SatMe-Node](Installer-SatMe-Node)** sur un Raspberry Pi au pied du pylône pour le DATV de QO-100. Le même moteur partout ; le téléphone donne ses passages au PC en scannant un QR code. Nouveau : le **mode automatique** suit et enregistre chaque passage des satellites choisis, poste et rotor compris — sur le PC comme sur le téléphone.

**Nouveau sur SatMe-PC (octobre 2026)** : une **nouvelle page** (rail des espaces de travail, bandeau, palette Ctrl+K, manuel intégré sur F1, la puce « Son ») ; le **Montage**, la station dessinée telle qu'elle est câblée et allumée en direct, modifiée par glisser-déposer ; un **récepteur SDR** avec mémoires en dossiers, balayage, nettoyage du son, CTCSS, I/Q « remonter le temps », générateur d'essai et mesures ; l'**IC-9700 par le réseau** (CAT et son reçu, AF ou FI) ; le **cockpit QO-100** avec jusqu'à quatre décodeurs à la fois, PSK31, RTTY et la télémesure de la balise ; la **DATV** en DVB-S2 et DVB-S ; la **télémesure** (paquets 9600 bit/s, SSDV, FUNcube) ; **ADS-B**, **AIS** et **météo spatiale** sur une carte sans Internet ; un **rapport de passage** ; rigctld, la molette USB, des annonces vocales, l'accès à distance derrière un mot de passe. Depuis : les **campagnes SSTV en auto-pilote** (une série ARISS entrée dans l'Agenda, ou lue sur son affiche ; réception seulement), le **plan du rotor** pour tout le passage (retournement à 180°, zones cachées, dessiné sur le ciel), et **QO-100 malgré un LNB qui dérive** (calage qui suit, verrouillage sur la balise, FT8 qui tolère la dérive — un LNB tenu par un GPSDO reste la vraie réponse). Puis : la page **SatMe-Node**, la DATV **Émis | Reçu** et la bande large comparée à sa propre réception, l'**IC-9700 en émission** depuis la page, les **activités à venir** lues en ligne et leurs alertes, la **galerie SSTV par diapo** (notes, horaire de la série, correction, fusion, QSL, pack du diplôme ARISS), la **planche** et son **rapport d'événement** (web ou PDF), **plusieurs plans** dans le Montage, l'**assistant de calibration du rotor**. Ensuite : [Orbites](SatMe-PC-Orbites) et son tableau plein écran (Vitrine pour le stand d'un club), des fiches de satellites avec de vraies photos, le Journal en petit éditeur vidéo (16:9 ou 9:16), les modules, la [polarisation d'antenne](SatMe-PC-Polarisation-fr) par un boîtier ESP32, l'[émission bande étroite sur QO-100](SatMe-PC-QO-100-fr#émettre-sur-qo-100) et une [démonstration](SatMe-PC-Demo-fr) à installer sur une VM ou un Raspberry Pi. Puis **[FT8 / FT4 en émission](SatMe-PC-FT8-FT4-fr)** par l'IC-9700, jamais sans opérateur ; le **Sked sur le globe** et sa vidéo 16:9 ou 9:16 ; la **vue du satellite** et **l'ISS en direct** dans Orbites ; les **[diplômes](SatMe-PC-Diplomes)** à demander ; l'**auto-pilote en un clic** sur une activité SSTV ; un écran de **pointage DATV**, la traduction parlée et les créneaux libres en émission ; l'**échelle des satellites** sur la cascade SDR et la **table des convertisseurs**. Dernièrement : la **[Publication web](SatMe-PC-Publication-web)** vers votre propre site (module facultatif, décoché d'origine) ; le **[SSDV](SatMe-PC-SSDV-fr)** de SO-127 en BLU, d'IO-86 et des Geoscan ; un Journal dont la vidéo suit l'aperçu, avec le **son accéléré** et un **bilan de fin** ; **Autre fréquence…** ; les données de Windows à l'abri ; le **[manuel en PDF](SatMe-PC-fr#le-manuel-en-pdf)** ([Nouveautés](Nouveautes)). → **[Guide de SatMe-PC](SatMe-PC-fr)** : chaque fonction et où cliquer, chapitre par chapitre.

<p align="center">
<img src="images/pc-espaces-palette.png" width="49%" alt="SatMe-PC : le rail des espaces de travail, le bandeau, la barre d'état et la palette Ctrl+K">
<img src="images/pc-montage.png" width="49%" alt="Montage d'une station QO-100, allumé pour une émission simulée, les fonctions de SatMe à droite">
</p>
<p align="center">
<img src="images/pc-sdr.png" width="49%" alt="Onglet SDR avec le générateur d'essai : spectre, loupe et cascade">
<img src="images/pc-datv.webp" width="49%" alt="SatMe-PC, DATV : un essai en intérieur sur 23 cm, l'ADALM-PLUTO émet et le bladeRF 2.0 reçoit avec le démodulateur DVB-S2 de SatMe">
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
| 🗺 [Locators et skeds](Carres-et-skeds) | Carte Maidenhead, POTA, hams.at, sked mutuel |
| 🌍 [QO-100](QO-100-fr) | Le transpondeur géostationnaire à bande étroite |
| 💻 [SatMe-PC](SatMe-PC-fr) | Toute la station dans un navigateur : carnet avec la station en direct, skeds, cockpit QO-100, DATV en réception et en émission, SSTV, FT8 / FT4 (réception et émission), télémesure, phonie → texte, SDR (RTL-SDR, ADALM-PLUTO, bladeRF, FI de l'IC-9700), le Montage de la station, ADS-B, AIS, météo spatiale, METEOR, le téléphone rejoint par QR code — [installer sous Linux](Installer-SatMe-PC), [SatMe-Node sur un Raspberry Pi](Installer-SatMe-Node) |
| 🧩 [Extensions](Extensions-fr) | FT8 / FT4, radiosondes, clé RTL-SDR |

## Référence

- [Nouveautés, version par version](Nouveautes) — version actuelle : **20.82**
- [Serveur GP SatMe](Serveur-GP-SatMe) — le relais d'éléments qu'utilise SatMe, et comment héberger le tien
- [FAQ et dépannage](FAQ-fr)
- [Confidentialité](Confidentialite)

Les fonctions marquées **bêta** marchent mais sont encore jeunes ; certains postes sont signalés *pas encore essayés sur le matériel réel*. Les retours sont les bienvenus dans les [issues](https://github.com/f4ioz/SatMe/issues).

73 de F4IOZ
